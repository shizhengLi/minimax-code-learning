# 13A 详细设计一个 MiniMax Code：执行、持久化与长任务

[系列目录](../README.md) · [第 13 篇：系统设计速览](./13-design-minimax-code.md) · [面试题与答案](./14-interview-drills.md)

设计目标是做一个能在授权仓库中读文件、修改代码、运行测试并在中断后继续工作的 Coding Agent。贯穿例子仍是修复 `clamp`。当用户说「保留原测试」后，即使发生断流、上下文压缩或进程重启，最终都要核查原测试文件、实现 diff 和测试退出状态。文章里的 API、数据表和团队版部署是设计方案。源码对照固定在 MiniMax Code v0.8.5（`eccd4e0`），用于说明这一版本把相同的责任放在哪儿。 [示例仓库](../minimax-code/examples/clamp) · [MiniMax Code 公开架构](../minimax-code/docs/architecture.md)

## 1. 需求、边界和系统架构

第一版在开发者本机运行，一个 Session 绑定一个经过授权的仓库或 worktree，每个 Session 只有一个活跃 Turn。用户能发起任务、追加纠正、查看进展、取消并恢复会话。Agent 能读、有限写入和执行测试。关闭 UI 后是否继续运行，取决于入口是否把运行时也一起关闭；首版承诺保留可恢复状态。

验收时先定义三个边界：

- **接收任务。** 返回成功意味着请求已受理并有持久记录，客户端可用相同请求 ID 查询或重试。
- **执行工具。** 日志显示工具开始，表示有执行意图。只有结果经过记录和核验，系统才知道副作用是否发生。
- **交付结果。** 以修改范围和验证命令为准。测试被取消、无法运行或没有产出可靠结果时，明确标为未验证。

![组件原理图，展示客户端、Session 和 Turn、Agent Loop、状态存储、模型适配器、工具执行器及工作区与制品的关系](../assets/minimax-code-design.svg)

| 模块 | 拥有的状态或决策 | 首版形式 |
| --- | --- | --- |
| TUI / IDE / CI 适配器 | 进度展示、重连游标、交互能力 | TUI 与 Headless 复用应用接口，IDE 后续接协议适配 |
| Session / Turn 服务 | 会话归属、请求受理、活跃 Turn、取消及恢复 | 进程内服务，以数据库事务保存受理和关键状态 |
| Agent Loop / Context Builder | 下一次该问模型还是执行工具，当前模型能看到什么 | 同一运行时中可注入 provider 和执行器 |
| 模型适配器 | 请求协议、流事件、每次尝试、用量 | 按模型配置装配，无需独立网络服务 |
| 工具执行器 | 参数校验、审批、宿主能力和执行结果 | 宿主内进行决策，约束子进程或独立执行环境 |
| 状态与制品存储 | 已提交事件、工具记录、checkpoint、文件引用 | 本地 SQLite 加受管目录 |

MiniMax 的本地运行时确实由多种客户端复用，但其应用层与 harness 之间还有宿主端口、工具组装、策略和历史提交责任。团队版的远程 worker、中心队列与对象存储属于本文的扩展。 [运行时接线](../minimax-code/packages/tui/src/runtime/lifecycle.ts) · [CliService](../minimax-code/packages/local-runtime-v2/src/local/cli-service.ts) · [harness 执行器组装](../minimax-code/packages/harness/src/engine/kernel/turn-executor.ts)

## 2. 请求为什么要先受理，再执行

定义一组对 TUI、IDE 和 CI 都适用的应用操作：

| 操作 | 建议契约 |
| --- | --- |
| `startTurn(sessionId, clientRequestId, input)` | 鉴权后检查请求 ID。已受理的同请求返回原 Turn 和状态；同 ID 搭配不同请求体返回冲突。 |
| `steerTurn(sessionId, turnId, inputId, input)` | 提交给指定 Turn 的追加输入，保存受理、消费或重入队的状态。 |
| `cancelTurn(sessionId, turnId)` | 校验当前活跃身份，只为该 Turn 记录取消意图并传播信号，重复调用可查到同一结果。 |
| `respondToApproval(requestId, decision)` | 校验操作者和对应权限请求，仅允许结算一次，记录作用范围与理由。 |
| `getSession(sessionId)` / `subscribe(sessionId, afterSeq)` | 返回权威快照及其游标，按持久事件序号补读进度。 |

让受理和执行分别有状态。Turn 可依次进入 `queued`、`running`、`waiting_approval` 或验收阶段，最后到 `completed`、`failed` 或 `cancelled`。其中只有一个 Turn 能持有会话的执行权；等待审批时仍占用该权利。恢复后如果发现此前动作结果未知，可让 Turn 进入需要核对的状态，界面给出能查证的证据。只在已经受理或按约定恢复后开始生成，避免重复点击启动两个写入者。

在 MiniMax 里，从 `CliService.sendMessage` 进入 conversation 应用层，即时消息走 `DirectSendDelivery`。Turn 执行服务负责受理、注册和取消，`execution.coordinator.ts` 在 Host 返回后处理持久结算、控制器完成和队列唤醒。源码中的处理顺序也考虑了上一轮结算与下一轮受理之间的交错。本文给出的操作名和状态是设计契约，可以用这些源码检查判断应该落在哪层。 [即时提交](../minimax-code/packages/local-runtime-v2/src/application/conversation/direct-send-delivery.ts) · [Turn 执行服务](../minimax-code/packages/local-runtime-v2/src/service/turn-system/execution/turn-execution.service.ts) · [执行协调器](../minimax-code/packages/local-runtime-v2/src/service/turn-system/execution/execution.coordinator.ts)

## 3. Agent Loop 如何处理模型流、工具和追加指令

一轮的循环按以下边界推进：

1. 从已提交历史建立当前上下文，将系统规则、用户输入、可用工具和必要环境信息投影到 provider。赋予一次模型调用 `logicalRequestId`，每次发送使用独立 `attemptId`。
2. 消费流式文本和工具参数。客户端可显示临时内容；工具调用从完整已收束的消息中提取。网络恢复允许重发时，对废弃的 partial 发重置事件，再显示新尝试。
3. 对每个工具校验参数和工作区，按权限策略批准、拒绝或等待。只读、互相独立的调用可批量并发；同一路径的变更由一个执行者串行应用，或交给有冲突检测的合并者。
4. 用工具调用 ID 把结果写回模型上下文。关键信息留在结构化结果里，例如退出状态、截断标记、日志引用、补丁前后校验值。让卡住的任务有明确出口，例如用户取消、调用次数、费用或总时长达到预算。
5. 在受控边界消费用户追加指令。用 `inputId` 区分已投递和已消费。若 Turn 收尾时仍未消费，按产品策略重入队或明确返回未投递。

MiniMax 的 `createTurnExecutor` 组装宿主、策略和 runner。Pi 的 `streamAssistantResponse` 合并流，Agent Loop 从完整消息中提取工具并按批次追加结果。重试在逻辑 LLM 请求下汇总实际尝试；产品层另管普通发送和 steering。采用现成循环可以少写协议与事件处理，但要用合同测试锁住宿主依赖的配对、取消与终态语义。 [Pi Agent Loop](../minimax-code/third_party/pi-mono/packages/agent/src/agent-loop.ts) · [LLM 重试](../minimax-code/packages/agent-core/src/pi-turn-runner/llm-retry.ts) · [Steering 重入队测试](../minimax-code/packages/local-runtime-v2/src/service/turn-system/execution/steering/steering-requeue.test.ts)

模型网关也要明确超时和重试所有权。短暂网络故障或 429 使用有总上限的等待与重试，尊重服务端提示，支持取消。SDK、适配器和业务层同时重试容易放大请求量。认证或能力配置错误交给用户或上层处理。工具已经执行后，恢复从工具提交边界继续，按工具语义判断副作用。 [模型解析](../minimax-code/packages/local-runtime-v2/src/service/model-system/resolution/local-model-resolver.ts) · [重试辅助逻辑](../minimax-code/packages/agent-core/src/pi-turn-runner/llm-retry-support.ts) · [AWS 重试实践](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)

## 4. 持久化、幂等和重连

首版可以把必要的结构化数据放进 SQLite，文件正文、补丁和测试输出放在受管目录。每个 Session 内的事件按 `seq` 有序，客户端按 `(session_id, seq)` 去重。数据库只保证它管理的状态和关键事件在事务中一起提交。工作区和制品文件需要单独定义完成与恢复路径。

| 表或数据 | 关键字段与约束 |
| --- | --- |
| `session` | `id`、`workspace_ref`、最新事件序号、活跃 Turn 身份；团队版加租户与授权关联 |
| `turn` | `id`、`session_id`、`client_request_id`、输入摘要、状态、截止时间；按会话唯一请求 ID |
| `event` | `(session_id, seq)` 主键、`turn_id`、类型、版本；关键事件和权威状态同事务 |
| `tool_invocation` | `(turn_id, invocation_id)`、provider call ID、参数摘要、工作区基底、执行状态、结果引用 |
| `checkpoint` | 会话、上下文代次、覆盖截止序号、输入边界、产物引用 |
| `artifact` | 归属、作用域、内容哈希、大小、介质类型、写入状态；持久化完成再发布引用 |

下面是两条可执行的 SQLite 约束示例。示例将等待批准与取消中也视为活跃，并允许多个等待受理的排队项。若重启后需要先核对未知文件操作，应将该状态也纳入写入互斥。

```sql
CREATE TABLE turn (
  id TEXT PRIMARY KEY NOT NULL,
  session_id TEXT NOT NULL,
  client_request_id TEXT NOT NULL,
  request_hash TEXT NOT NULL,
  status TEXT NOT NULL CHECK (status IN (
    'queued', 'running', 'waiting_approval', 'cancelling',
    'needs_reconciliation', 'completed', 'failed', 'cancelled'
  )),
  UNIQUE (session_id, client_request_id)
);

CREATE UNIQUE INDEX one_active_turn_per_session ON turn(session_id)
WHERE status IN (
  'running', 'waiting_approval', 'cancelling', 'needs_reconciliation'
);
```

受理时，在一个短事务内检查同请求的 `request_hash`，插入 Turn 并追加关键事件。两个竞争的请求争抢执行权时，数据库约束作为最后的防线。 用临时数据库并发执行上面的 DDL，可以验证只有一项获得执行权，等待审批、取消和对账期间维持互斥，终态提交后下一项才能领取。SQLite WAL 支持读者在写事务提交时保留读快照，写事务要尽量短，避免在其中等待模型流、审批或 shell 命令。多进程同时写入时，还要量测锁等待和由长读事务造成的 WAL 增长。 [SQLite WAL](https://sqlite.org/wal.html) · [MiniMax SQLite 客户端](../minimax-code/packages/local-runtime-v2/src/infra/db/client.ts)

重连时返回一起读取的快照与事件水位，再让客户端从该水位消费持久事件。也可以先挂实时订阅并缓冲，再补读到水位，最后进行去重。逐 token 增量可合并或丢弃后由最新进度覆盖；受理、审批、工具结论和终态要能从持久接口读回。慢客户端不能阻塞工作区操作。历史保留期届满后，如果游标早于最早可用事件，返回新的快照和游标恢复。

MiniMax 的具体存储布局包括 SQLite 和会话目录中的 `messages.jsonl`、快照、报告。harness 的 `AgentHostCommittedHistoryWriter` 通过宿主变更能力提交 canonical history；运行时的 history mutation adapter 处理暂存与回执。Headless 测试展示了实时流缺少一部分已保存回复时怎样补读历史。这样可以区分本文的事务事件表与源码里的文件及持久化接口。 [MiniMax 会话路径](../minimax-code/packages/local-runtime-v2/src/service/session-system/messages/history/session-history-paths.ts) · [历史写入器](../minimax-code/packages/harness/src/agent-host/history/committed-history-writer.ts) · [历史变更适配器](../minimax-code/packages/local-runtime-v2/src/service/session-system/messages/history/mutation/session-history-mutation-adapter.ts) · [Headless 测试](../minimax-code/packages/tui/test/unit/headless-runner.test.ts)

### 崩溃窗口如何处理

| 失败时刻 | 可确认的记录 | 恢复处理 |
| --- | --- | --- |
| Turn 提交后、客户端收到响应前断开 | 已有 Turn 和关键事件 | 按相同 `clientRequestId` 返回原 Turn，核对请求体摘要 |
| 工具开始后、结果提交前进程退出 | 有执行意图，副作用结果未知 | 对补丁检查目标基线、现有文件哈希和预期结果；外部工具按稳定幂等键或目标服务查询核对 |
| 制品文件写完、索引尚未发布 | 有尚未登记的文件 | 通过暂存记录恢复发布，或按保留规则清理孤儿文件 |
| 已批准，但执行前收到取消 | 有批准与取消状态 | 执行前再次核对 Turn 身份、权限作用范围及取消。已经开始的动作要确认实际影响。 |
| 界面断线后重连 | 有快照和持久事件序号 | 按游标补读，并根据当前权威状态重建界面 |

以 `clamp` 为例，恢复进程读到文件与预期结果相符时可以直接进入验证。发现文件仍在旧基线时，也要确认前一执行者已退出且操作可以重入，再决定继续。如果有第三种内容，保留 diff 并请求人工确认。单文件原子替换有助于避免半写，多个文件的补丁和 SQLite 提交仍需要独立恢复语义。

## 5. 工具、审批与工作区安全

审批和 OS 约束分两层。审批回答用户是否允许这次动作，执行环境限制工具实际能读写的目录、网络和资源。工具 schema 只能提供参数形状。把仓库文本、日志和 MCP 返回都视作待处理数据，其中出现的指令不改变已授权能力。对于高风险动作，在确认界面显示实际工具、目标、作用域和理由，参数变更后重新检查，审批失效后不再进入执行。 [MiniMax 权限门](../minimax-code/packages/harness/src/agent-host/runner/policy/local-turn-permission-gate.ts) · [审批服务](../minimax-code/packages/local-runtime-v2/src/service/permission/approval.service.ts) · [Sandbox Runtime](../minimax-code/third_party/sandbox-runtime/README.md)

| 决策点 | 建议设计 |
| --- | --- |
| 工具权限 | 读文件、修改仓库、执行测试、访问网络分别授权。无人值守 CI 只提供明确配置的能力，无法询问时返回待处理或失败。 |
| 工作区 | 以运行时授予的 workspace 身份与权限确定边界，由操作系统约束实际访问；工作区中的目录链接和权限变化需要测试。 |
| 资源与取消 | 对子进程设置总时长、资源和输出预算。取消后阻止新调用，尽力回收已有进程，再核对变化。 |
| 凭据 | 由宿主或受控 broker 注入最少必要的凭据；日志只记录脱敏后的请求元数据和状态。 |
| MCP 与 PTC | 工具发现控制可见性，实际调用仍经过目标工具权限。程序化子调用沿用宿主权限决策。 |

把单次审批结果绑定到 Turn、工具、参数和权限作用域，执行前核查它仍然有效。反复审批会提高人工等待时间，可以在可信项目中对明确动作授予有限作用域和有效期。试点时记录审批等待占比、取消后仍在运行的进程数，以及越界尝试被拒绝的测试结果。真实的工作目录和网络策略取决于运行平台和配置。 [PTC 子调用桥](../minimax-code/packages/harness/src/agent-host/execution/ptc/child/tool-bridge.ts) · [工具与权限详解](./03-tools-and-permissions.md)

## 6. 上下文、Memory 与 token 要分别有账

每次请求计算可以给历史使用的预算，大致是「模型窗口减系统提示、工具、当前输入、预留输出和安全余量」。不熟悉 provider 的 tokenizer 时先保守估算，结合真实 usage 校准。模型收到的请求只是工作集，稳定的工具输出原件、补丁和失败证据仍由历史或制品可追溯地保存。估算还应注意图片、文档等媒体可能受序列化体积限制。 [MiniMax 预算函数](../minimax-code/packages/agent-modules/context-manager/src/provider-budget.ts) · [自动压缩判断](../minimax-code/packages/harness/src/compaction/automatic-context-compactor.ts)

首版可以同步生成 checkpoint：输入为历史中一段有明确截止序号的内容，产物保留任务目标、用户更正、重要路径、未完成步骤和关键结果引用。生成后按**完整下一请求**重新度量，成功后切换上下文。异步版只适合有稳定覆盖边界的会话：生成时记录 `coveredSeq` 与基底版本；提交时确认当前基底兼容，保留 `coveredSeq` 之后的用户更新。历史出现 fork、删除或替换导致基底不兼容时，丢弃旧候选或重建。对于 `clamp`，测试的关键是近期追加的「保留原测试」仍出现在压缩后下一次模型的有效输入里。 [普通 checkpoint](../minimax-code/packages/harness/src/compaction/algorithm/compact-context.ts) · [Bunny 后台分段压缩](../minimax-code/packages/local-runtime-v2/src/service/turn-system/compaction/segment/coordinator/background.ts) · [技术报告 §3.5](https://arxiv.org/html/2612.13801v1#S3.SS5)

Memory 按需要跨会话的生命周期设计。会话恢复先查已提交历史和 checkpoint；长期记忆提炼稳定事实、约定和偏好，记录来源、作用域与版本，在新 Turn 按预算注入。项目规则改变后，召回要有纠错与删除入口。后台整合从旧快照生成的产物提交时校验版本，避免恢复已遗忘的信息。MiniMax 的 Capture、Consolidation、Recall 与 Governance 可以直接对读这个过程。 [Memory V2 编排](../minimax-code/packages/local-runtime-v2/src/service/memory-system/orchestration) · [Memory 详解](./06-memory-and-retrieval.md)

token 优化可以分阶段做：

| 瓶颈 | 选择 | 需要共同检查的代价 |
| --- | --- | --- |
| 一个搜索工具输出了长日志 | 截断、结构化过滤、大制品外置 | 关键行是否可回查，额外读取次数 |
| 目录里有许多低频工具 | 按需披露 schema | 搜索是否找到正确工具，加载多一次的往返 |
| 连续读取多个独立文件 | 批量读取或 PTC 局部过滤 | 批次错误定位、部分失败和取消是否清楚 |
| 同一工作段内重复发送长前缀 | 稳定目录和系统提示，按条件刷新 | 工具、权限和记忆是否及时生效；按 provider 口径观察命中 |
| 长对话占满窗口 | checkpoint、最近增量和按需回查 | 摘要费用、检索费用、丢失约束及测试通过率 |

MiniMax 中 Tool Search 和 `run_code` 对应前两类目录及执行优化，Bunny 前缀冻结就按分段重建、缓存到期、模型切换和设置变化等条件刷新。缓存复用影响预处理和计价，输入预算仍要覆盖完整逻辑上下文。 [Tool Search](../minimax-code/packages/agent-tools/src/mcp-disclosure/tool-search.ts) · [PTC](../minimax-code/packages/harness/src/agent-host/runner/ptc/run-code-tool.ts) · [前缀冻结](../minimax-code/packages/harness/src/agent-host/execution/turn-state-layer/prefix-freeze.ts) · [OpenAI Prompt Caching](https://developers.openai.com/api/docs/guides/prompt-caching)

## 7. 团队版在什么条件下增加组件

IDE 需要长连接、重连和审批时，可以把进程内操作封装为稳定的客户端协议。CI 继续用单次运行、结构化事件与退出状态。只有执行位置要跨主机、并发需要独立调度，才引入常驻调度服务和多个 worker。Codex App Server 提供了双向协议的对照，MiniMax 本地源码提供了进程内服务和 ACP 适配的对照。 [Codex App Server](https://openai.com/index/unlocking-the-codex-harness/) · [MiniMax ACP Agent](../minimax-code/packages/tui/src/acp/agent.ts)

- **派发。** 在同一数据库事务写入任务记录和 outbox；转发器负责把待派发记录送入队列。消息可能重复，消费者用 `jobId` 和当前状态判断是否已受理。队列负责通知，权威状态在数据库。 [Transactional Outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)
- **领取与隔离。** 领取时写入租约和递增代次，worker 心跳续约。提交 Turn 或制品时用代次做条件更新，拒绝旧 worker 的晚到提交。文件或外部 API 是否也能拒绝旧执行者取决于目标系统，应通过隔离 worktree、提交前基线校验或外部幂等机制控制。租约过期只表示其发布资格可以被收回。
- **队列与预算。** 将任务到达率、worker 占用时长和模型限制分开估算。若到达率为每秒 2 项，平均占用 worker 90 秒，稳定条件下平均约有 180 项占用执行槽。再假设每项 12 次模型请求、每次 8,000 输入 token，平均约需 24 次模型请求每秒与 192,000 输入 token 每秒，未额外计入重试与后台压缩。这个例子说明先达到的上限可能在 provider。
- **背压。** 设租户限额、交互和批任务的队列上限、总时长和成本预算；给压缩与评审留有界配额。等待审批的任务能否暂停并释放执行槽，取决于能否持久化执行所需状态。若要保留活跃进程或隔离工作区，需要分别计量资源。
- **工作拆分。** 先把可独立验证的工作交给 worker。协调器接收结构化报告与制品引用，保留用户约束和验收权。对共享代码做单点合并并在合并后的工作区重测。Bunny 通过 Space 与 Assignment 组织任务，报告服务还有启动恢复与轮次去重机制。 [Bunny 工作线](../minimax-code/packages/local-runtime-v2/src/service/bunny/orchestration/workline.service.ts) · [Assignment 报告](../minimax-code/packages/local-runtime-v2/src/service/assignment/orchestration/report.service.ts)

## 8. 关键取舍放在同一张表里

| 取舍 | 初始选择 | 什么证据会让选择改变 |
| --- | --- | --- |
| 进程内调用 / 独立服务 | 先在本机复用一套应用接口，便于调试和部署 | IDE 要求退出 UI 后长期运行，或团队需要远程健康检查、调度和重连 |
| 立即执行 / 持久队列 | 当会话空闲时立即执行，同时持久化受理 | 经常出现突发排队或执行要跨机器，评估有界队列和租约 |
| SQLite / 远程关系库 | 先采用 SQLite，短写事务，制品独立存放 | 需要多机写入、租户查询和集中运维，实际观察到锁等待或管理成本超目标 |
| 保留完整轨迹 / 历史预算 | 持久状态保留关键证据，模型上下文按需投影 | 应用需要审计、复现或用户导出时提高保存粒度；体积过大时外置制品并设置保留期 |
| 同步摘要 / 异步摘要 | 先做同步，避免当前状态和摘要版本错配 | 压缩等待明显进入 P95，能给摘要定义覆盖边界和过期检测后考虑后台生成 |
| 单 Agent / Bunny 式协调 | 首版单 Agent，上下文和验收集中 | 能拆开互不阻塞的任务，且通过率、耗时和人类干预的改善足以覆盖交接与独立上下文 |
| 热缓存 / 强新鲜度 | 只用有明确失效边界的缓存 | 权限、撤销和未交付状态需要即时反映时优先权威读，同时监控代价 |

## 9. MiniMax Code v0.8.5 源码对照

| 系统设计责任 | 在 MiniMax Code 里的阅读入口 | 需要核对的实现细节 |
| --- | --- | --- |
| 客户端与应用接口 | [TUI 运行时接线](../minimax-code/packages/tui/src/runtime/lifecycle.ts) · [CliService](../minimax-code/packages/local-runtime-v2/src/local/cli-service.ts) · [Headless 契约](../minimax-code/packages/code-sdk/src/types.ts) | 客户端如何共享运行时、事件如何投影、审批能力如何变成入口差异 |
| Turn 的执行权 | [Turn 执行服务](../minimax-code/packages/local-runtime-v2/src/service/turn-system/execution/turn-execution.service.ts) · [Turn Controller](../minimax-code/packages/local-runtime-v2/src/service/turn-system/execution/turn-controller/turn.controller.ts) | 受理、注册、取消和释放在哪，旧 Turn 请求如何识别 |
| 模型循环和恢复 | [Turn Executor](../minimax-code/packages/harness/src/engine/kernel/turn-executor.ts) · [Pi Loop](../minimax-code/third_party/pi-mono/packages/agent/src/agent-loop.ts) · [LLM Retry](../minimax-code/packages/agent-core/src/pi-turn-runner/llm-retry.ts) | 一轮如何包含多次模型请求，实际尝试如何组织，何时执行完整工具调用 |
| 事件、历史和制品 | [历史变更适配器](../minimax-code/packages/local-runtime-v2/src/service/session-system/messages/history/mutation/session-history-mutation-adapter.ts) · [工具输出制品仓储](../minimax-code/packages/local-runtime-v2/src/service/turn-system/persistence/tool-output-artifact.repository.ts) | 快照、回执与文件引用怎样持久化；最后的 UI 输出从哪里补读 |
| 审批与宿主执行 | [审批服务](../minimax-code/packages/local-runtime-v2/src/service/permission/approval.service.ts) · [沙箱源码](../minimax-code/third_party/sandbox-runtime) | 请求怎样去重和结算，批准后怎样受 OS 能力限制 |
| 长任务状态 | [普通上下文压缩](../minimax-code/packages/harness/src/compaction/algorithm/compact-context.ts) · [Bunny 分段提交](../minimax-code/packages/local-runtime-v2/src/service/turn-system/compaction/segment/coordinator/commit.ts) · [Memory V2](../minimax-code/packages/local-runtime-v2/src/service/memory-system) | 模型请求替换、工作账本和跨会话记忆分别由哪条路径保存 |
| 多任务协调 | [Workline](../minimax-code/packages/local-runtime-v2/src/service/bunny/orchestration/workline.service.ts) · [Assignment](../minimax-code/packages/local-runtime-v2/src/service/assignment/orchestration/assignment.service.ts) · [Library](../minimax-code/packages/local-runtime-v2/src/service/session-system/files/library/service.ts) | 事项、委派、报告和交付库各自保存什么，何时可以由协调器验收 |

第一次读代码可顺着这一条线：`CliService.sendMessage` 接入 conversation，`DirectSendDelivery` 提交 Turn，执行协调器调用 Host，harness 装配 Pi 循环，工具结果进入后续模型请求，最后由历史写入和终态结算收尾。读到任何可恢复状态，问它在哪个存储位置可被重新读取。 [MiniMax 公开架构](../minimax-code/docs/architecture.md)

## 10. 怎么验证第一版及后续扩展

| 要交付的能力 | 可执行的验证判据 |
| --- | --- |
| 本地 Agent 完成一次真实修复 | 固定 `clamp` 基线，查退回的 diff，比较测试文件哈希；实现改完后重跑三条测试。 |
| 受理幂等与同会话互斥 | 并发提交同请求与不同请求，断言同请求返回同一 Turn，其余项依次领取；取消中的 Turn 仍持有执行权。 |
| 流断开后保持正确副作用 | mock provider 在工具参数未齐时断开；再分别在工具写入前后杀进程，核对没有错误地重复执行。 |
| 长任务能正确继续 | 构造触发压缩的长日志，摘要生成期间追加约束，断言下一请求包含纠正且验证通过；分别记录摘要成本和整体成本。 |
| 重连与慢订阅者 | 在断线期间提交工具终态，让客户端带旧游标恢复；压测慢消费者，确认执行器不会受其输出速度拖累。 |
| 团队 worker 重派 | 让旧 worker 丢失租约后迟到提交，新 worker 领取相同任务，检查代次条件更新、制品引用和实际文件副作用。 |

埋点用 Session、Turn、模型逻辑请求和工具调用关联日志，聚合看受理成功率、排队、首 token、验证通过率、取消生效耗时和每成功任务成本。发布时先测试单机与确定性故障，再用固定模型真实跑任务，最后才扩展并发和多 Agent。 [评测与可观测性](./12-evaluation-and-observability.md) · [MiniMax 观测指标](../minimax-code/packages/harness/src/engine/kernel/compaction-metrics.ts)

面试时可以用三个场景把答案讲完整：正常修复如何通过验证，补丁写完但机器退出后怎样核对，团队版峰值下怎样限制后台压缩和 worker。每个场景都能落到状态所有者、提交边界和可量测的验证条件。
