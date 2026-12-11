# MiniMax Code 源码阅读与系统设计面试

用一个贯穿全系列的任务读源码：「在陌生仓库定位一个失败的测试，修复它，运行验证，并在中断后继续。」先读懂 `mcode` 怎样完成一次模型调用和工具执行，再追问任务跑到几百步时，系统怎样控制上下文、保存工作状态、减少 token 开销，以及怎样用测试证明这些设计有效。

本页是 `notes/` 系列的阅读目录。MiniMax Code 以本地 [v0.8.5 源码](./minimax-code/README_ZH.md) 的 [`eccd4e0` 快照](https://github.com/MiniMax-AI/minimax-code/tree/eccd4e06eef3dac11878fecdc33c034ef215b9f3) 为基准。Codex 以开源 Rust 运行时的 [`a68d001` 快照](https://github.com/openai/codex/tree/a68d0012f437afaee6e69b76f502a746cb943a36) 为对读基准。MiMo Code 参考官方长任务设计文章与 [`044040f` 快照](https://github.com/XiaomiMiMo/MiMo-Code/tree/044040f973cdcfbc0dc56ca89e68e1930e305ddc)，Claude Code 参考 Anthropic 的公开文档与工程博客。后续文章会标明结论依据的提交、配置与运行条件，论文实验和设计题中的扩展方案会注明适用范围。

## 先理解 MiniMax Code 在做什么

- **运行时。** TUI、`mcode exec` 和 ACP 通过 `CliService` 接入进程内的本地应用层，由 Session、Turn 和 Agent 服务管理生命周期，再由 harness 调用模型与工具。阅读时先跟一次请求，找到用户输入、模型流、工具结果和历史提交的边界。 [官方架构](./minimax-code/docs/architecture.md) · [本地入口](./minimax-code/packages/local-runtime-v2/src/local/cli-service.ts)
- **上下文与 token。** 普通会话有阈值驱动的 checkpoint 压缩。工具层用 `tool_search` 按需披露 MCP 工具 schema，用 QuickJS 中的 `run_code` 批量调用工具、在本地过滤结果。技术报告还讨论了在一个压缩窗口内冻结技能与工具目录、把变化放到后部的做法，以维持模型请求前缀的稳定。 [官方 README](./minimax-code/README_ZH.md) · [技术报告 §3](https://arxiv.org/html/2612.13801v1#S3)
- **长任务状态。** Bunny 预览版管理 Spaces、Assignments 和交付物，在 SQLite 工作状态账本里保存约束、纠正等条目。报告中的协调器分段压缩用后台摘要更新上下文，细节可按需查回历史。跨会话记忆还有独立的捕获、整合和召回服务。三个机制分别解决当轮窗口、任务连续性和复用知识的问题。 [Bunny 源码](./minimax-code/packages/local-runtime-v2/src/service/bunny) · [记忆服务](./minimax-code/packages/local-runtime-v2/src/service/memory-system) · [技术报告 §3.5](https://arxiv.org/html/2612.13801v1#S3.SS5)
- **如何看评测。** 报告同时考察 token、人类注意力和能力复用，给质量收益设门槛。作者报告在同一 M4 checkpoint、八个 harness、230 个任务的对照中，MiniMax Code 达到与 Claude Code 接近的得分，每任务原始 token 少 57.1%，按论文权重折算后少 55.1%。原始统计包含 M4 网关的未缓存输入、缓存读取和输出。系列会追读失败与超时、辅助模型和后台工作如何计入各项实验，区分论文的统计口径与实际账单。 [技术报告 §2](https://arxiv.org/html/2612.13801v1#S2) · [技术报告 §6.5](https://arxiv.org/html/2612.13801v1#S6.SS5)

## 博客目录

| 篇目 | 源码阅读与原理 | 面试怎样往深处问 |
| --- | --- | --- |
| [01 · 从入口看架构](./notes/01-runtime-overview.md) | 跟踪 TUI、Headless 和 ACP 怎样复用本地运行时，标出应用层、服务层与 harness 的职责 | 一次输入经过哪些组件？为什么要把客户端事件与内部执行状态解耦？ |
| [02 · 一次 Turn 怎样跑完](./notes/02-agent-loop.md) | 阅读请求组装、流式输出、工具调用、终止、取消和用户追加指令 | tool call 与 tool result 怎样配对？连接断开时，哪一步可以重试，哪一步要先确认副作用？ |
| [03 · 工具、MCP 与执行边界](./notes/03-tools-and-permissions.md) | 读工具注册、参数校验、审批、宿主工具与 OS 沙箱，讨论读写能力和工作目录的约束 | 模型给出运行命令后谁有权执行？用户取消审批后，排队的调用怎样结束？ |
| [04 · 模型适配与流式恢复](./notes/04-model-providers.md) | 对照 BYOK 的多个协议，追踪消息转换、usage 归一化、429、超时及流中断 | 统一模型接口要保留哪些协议差异？拿到半截工具参数后怎样恢复？ |
| [05 · 上下文压缩](./notes/05-context-compaction.md) | 从 token 估算、输出预留和触发阈值读到 checkpoint、最近消息、工具配对与历史恢复，再与 Bunny 分段压缩对照 | 为什么不能等窗口填满再压？摘要失败、过期或丢了约束怎么办？怎样测试压缩后仍能完成任务？ |
| [06 · Memory 怎样构建](./notes/06-memory-and-retrieval.md) | 从 turn observer 跟到捕获、整合、文件发布、召回与治理，区分历史、摘要、项目记忆和工作账本 | 什么值得跨会话保留？如何做来源追溯、作用域隔离、过期、纠错与删除？词法检索和向量检索怎样选？ |
| [07 · 如何少用 token](./notes/07-token-efficiency.md) | 对照输出裁剪、PTC、工具按需披露、固定请求前缀和用量统计，阅读 `store` / `load` 的作用域 | 哪些改动减少输入规模，哪些提高缓存命中？批量工具调用何时反而增加模型往返？ |
| [08 · 从 SQLite 延伸到数据库](./notes/08-storage-and-indexes.md) | 用 Bunny 账本、会话索引和 schema migration 练习联合索引、覆盖索引、事务、WAL 与快照隔离，再对照 PostgreSQL MVCC | 给活跃约束列表建什么索引？怎么读 `EXPLAIN QUERY PLAN`？网络服务多写者时如何选型和迁移？ |
| [09 · 缓存穿透、击穿与一致性](./notes/09-caching.md) | 从模型前缀缓存延伸到设计题里的会话详情缓存，比较 cache-aside、负缓存、Bloom filter、请求合并与 TTL 抖动 | 查不存在的 ID、热点过期、大批 key 同时失效分别是什么问题？各自如何验证缓解效果？ |
| [10 · Bunny 与多 Agent](./notes/10-bunny-and-multi-agent.md) | 读 Spaces、Assignments、工作账本、交接摘要和交付物，比较协调器与 worker 的模型预算与工作区隔离 | 为什么只回传结构化报告？worker 失联、重复交付或同时修改同一文件时，谁负责验收和恢复？ |
| [11 · 四种 Coding Agent 对读](./notes/11-codex-claude-mimo.md) | 用同一个长任务对照入口、工具、压缩、恢复、记忆和费用，记录实现与公开行为的证据 | 给定模型、预算和任务类型，哪种设计值得借鉴？什么证据能支撑判断？ |
| [12 · 评测与可观测性](./notes/12-evaluation-and-observability.md) | 复盘报告的 Token、Attention、Leverage 指标，设计 mock provider、轨迹回放、成对消融与故障注入 | 压缩省钱但完成率变差怎么办？如何同时量化通过率、每成功任务成本、人类干预和 P95 延迟？ |
| [13 · 从零设计一个 MiniMax Code](./notes/13-design-minimax-code.md) · [详细设计与源码对照](./notes/13a-design-minimax-code-in-depth.md) | 从单机可恢复 CLI 扩展到 IDE、CI 和团队版，逐步引入队列、状态存储、隔离执行、制品与配额 | 先画哪些模块？哪些状态必须可靠落盘？在哪里加幂等、背压和审计，为什么？ |
| [14 · 递进式面试题与答案](./notes/14-interview-drills.md) | 汇总源码定位题、基础题、故障分析题和开放设计题，附口述答案及追问 | 能否用一次具体运行解释证据、取舍和失败恢复？ |

每篇按「复现一个现象 → 跟一段源码 → 用测试或日志验证 → 对读 Codex → 回答递进追问」展开。面试题从概念和源码定位开始，再加入并发、失败和规模变化。架构部分可用原理图，图片统一放在根目录的 `assets/`，由 README 或 `notes/` 使用相对路径引用。

## MiniMax Code 与 Codex 源码对照

| 要对比的问题 | MiniMax Code 本地入口 | Codex 固定提交入口 | 面试作答抓手 |
| --- | --- | --- | --- |
| 前端怎么接入运行时？ | [CLI 启动](./minimax-code/packages/tui/src/cli/main.ts) · [CliService](./minimax-code/packages/local-runtime-v2/src/local/cli-service.ts) | [App Server 消息处理](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/app-server/src/message_processor.rs) · [ThreadManager](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/core/src/thread_manager.rs) | 从进程内服务与 App Server 客户端协议讲起，说明谁拥有会话、谁负责推送事件 |
| 主循环和取消在哪里？ | [Turn 执行服务](./minimax-code/packages/local-runtime-v2/src/service/turn-system/execution/turn-execution.service.ts) · [harness 执行入口](./minimax-code/packages/harness/src/engine/kernel/turn-executor.ts) | [`run_turn`](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/core/src/session/turn.rs) | 选一个工具调用，讲清何时再次请求模型、何时结束、取消如何传递 |
| 模型协议差异在哪层处理？ | [模型解析](./minimax-code/packages/local-runtime-v2/src/service/model-system/resolution/local-model-resolver.ts) | [Provider 请求准备](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/model-provider/src/request_preparation.rs) · [API 适配](https://github.com/openai/codex/tree/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/codex-api) | 用一个流式工具响应举例，说明统一事件与协议原生字段的边界 |
| 谁决定工具能否执行？ | [审批服务](./minimax-code/packages/local-runtime-v2/src/service/permission/approval.service.ts) · [沙箱实现](./minimax-code/third_party/sandbox-runtime) | [命令工具执行器](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/core/src/tools/runtimes/unified_exec.rs) · [沙箱](https://github.com/openai/codex/tree/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/sandboxing) | 分开说明应用审批与操作系统限制怎样作用于同一次调用 |
| 工具发现与程序化调用有什么区别？ | [Tool Search](./minimax-code/packages/agent-tools/src/mcp-disclosure/tool-search.ts) · [`run_code`](./minimax-code/packages/harness/src/agent-host/runner/ptc/run-code-tool.ts) | [Tool Search](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/core/src/tools/handlers/tool_search.rs) · [Code Mode](https://github.com/openai/codex/tree/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/code-mode) | 分别追踪工具何时对模型可见、由谁执行、哪些中间结果进入上下文，并核对能力开关 |
| 如何保持模型请求前缀稳定？ | [前缀冻结](./minimax-code/packages/harness/src/agent-host/execution/turn-state-layer/prefix-freeze.ts) · [会话缓存统计](./minimax-code/packages/tui/src/application/session-cache-metrics.ts) | [Turn 的请求组装入口](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/core/src/session/turn.rs) · [OpenAI 缓存文档](https://developers.openai.com/api/docs/guides/prompt-caching) | 逐项核对工具目录、系统提示和动态信息的摆放，观察变更前后的缓存读取量 |
| 怎么判断该压缩了？压缩结果如何生效？ | [压缩算法](./minimax-code/packages/harness/src/compaction/algorithm/compact-context.ts) · [checkpoint 请求](./minimax-code/packages/harness/src/compaction/execution/checkpoint-provider.ts) | [`compact.rs`](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/core/src/compact.rs) · [远端压缩](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/core/src/compact_remote_v2.rs) · [后台压缩](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/core/src/session/async_compaction.rs) | 对照触发条件、执行位置、保留内容、替换时刻和失败回退 |
| 压缩后怎样恢复，下一次会话怎样记得？ | [会话历史](./minimax-code/packages/local-runtime-v2/src/service/session-system/messages/history) · [跨会话记忆](./minimax-code/packages/local-runtime-v2/src/service/memory-system/orchestration) | [Rollout 记录器](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/rollout/src/recorder.rs) · [Memories](https://github.com/openai/codex/tree/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/memories) | 分别回答事件回放、上下文重建、跨会话知识注入三个问题 |
| SQLite 保存了什么？ | [SQLite 客户端](./minimax-code/packages/local-runtime-v2/src/infra/db/client.ts) · [Bunny schema 迁移](./minimax-code/packages/local-runtime-v2/src/infra/db/bunny-store-migrations.ts) | [Rollout 状态库](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/rollout/src/state_db.rs) · [状态 SQLite 层](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/state/src/sqlite.rs) | 先确认哪些记录是事实来源，再谈索引、重建、迁移和备份 |
| 多 Agent 怎样交接？ | [Bunny 编排](./minimax-code/packages/local-runtime-v2/src/service/bunny/orchestration) · [分段交接文本](./minimax-code/packages/local-runtime-v2/src/service/coordinator-text/segment-compaction.ts) | [Agent 控制层](https://github.com/openai/codex/tree/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/core/src/agent/control) | 对照任务派发、上下文继承、结果回传、取消和并行预算 |

## Claude Code 与 MiMo Code 比较什么

- **Claude Code** 公开说明了自动压缩、`/compact` 的保留重点、会话 JSONL、项目指令和 auto memory。对读时用同一任务做两次恢复，一次跨压缩边界，一次开启新会话，观察哪些信息来自摘要、指令或记忆。以文档和可复现实验描述其公开行为。 [运行机制](https://code.claude.com/docs/en/how-claude-code-works) · [项目指令与记忆](https://code.claude.com/docs/en/memory)
- **MiMo Code** 官方文章介绍独立 writer、提前生成结构化 checkpoint，以及近上限时以持久化信息重建窗口。固定快照还提供 checkpoint、记忆和历史的 FTS 入口，可追踪分词、索引内容和回查路径。文章介绍的历史存储与当前快照中的搜索实现按各自出处核对。 [长任务工程文章](https://mimo.xiaomi.com/blog/mimo-code-long-horizon) · [Checkpoint](https://github.com/XiaomiMiMo/MiMo-Code/blob/044040f973cdcfbc0dc56ca89e68e1930e305ddc/packages/cli/src/session/checkpoint.ts) · [记忆索引](https://github.com/XiaomiMiMo/MiMo-Code/blob/044040f973cdcfbc0dc56ca89e68e1930e305ddc/packages/cli/src/memory/fts.sql.ts) · [历史索引](https://github.com/XiaomiMiMo/MiMo-Code/blob/044040f973cdcfbc0dc56ca89e68e1930e305ddc/packages/cli/src/history/fts.sql.ts)

## 面试怎样层层追问

### 1. 从「为什么要压缩」问到「压完还能继续吗」

1. **问**　上下文有什么？为什么连续读日志会让后续请求越来越贵？
2. **追问**　什么时候压缩？应该保留哪些内容？工具结果能否只截掉前半段？
3. **再追问**　后台摘要完成时原会话又多了两轮，怎样避免覆盖？如何证明压缩仍保留用户纠正？
4. **口述答法**　我先按模型窗口估算输入并预留输出空间。压缩把历史整理为带来源的 checkpoint，保留最近消息、原始约束、待办、改动文件和关键工具结果的定位信息。异步任务记录自己覆盖的历史边界，安装时校验版本并保留边界后的新增消息。用固定长任务比较压缩前后任务通过率、约束保留率、耗时和总成本，把后台摘要调用也计入。 [MiniMax 报告 §3.5](https://arxiv.org/html/2612.13801v1#S3.SS5) · [Codex 循环](https://openai.com/index/unrolling-the-codex-agent-loop/)

### 2. 从「记住什么」问到「写入、召回、纠错」

1. **问**　历史、checkpoint、长期 memory 各回答什么问题？
2. **追问**　如何从一次会话提取稳定知识？两个项目对同一个命令有不同约定，该信哪条？
3. **再追问**　用户删除一条过时记忆后，怎样防止整合任务再次把它写回来？
4. **口述答法**　回放用原始历史，继续当前任务用 checkpoint，后续任务按预算召回有来源的长期记忆。给记忆记录来源、作用域、版本和更新时间，按项目与用户约束过滤。删除时更新索引与记忆版本，异步整合提交前检查删除记录，召回质量用正确命中、陈旧命中和跨作用域误召回来衡量。 [MiniMax 记忆服务](./minimax-code/packages/local-runtime-v2/src/service/memory-system) · [Claude Code 记忆文档](https://code.claude.com/docs/en/memory)

### 3. 从一条 SQLite 查询问到索引、WAL 和 MVCC

1. **问**　从工作账本按 `status = 'active'` 过滤、按 `updated_at_ms` 取最近记录，现有 `(status, updated_at_ms)` 索引能帮什么忙？只按更新时间查询时呢？
2. **追问**　怎样验证是否使用了索引，是否额外排序？改成游标分页、要求稳定顺序时，查询和索引怎么调整？
3. **再追问**　后台整合写入期间，读事务看见什么？SQLite WAL 的快照和单写者约束，与 PostgreSQL MVCC 的行版本可见性有什么关系？长读事务会给 checkpoint 或 VACUUM 带来什么影响？
4. **口述答法**　先从实际查询形状推索引，把等值条件放在排序列前，并用执行计划核查。需要稳定分页时用时间与唯一 ID 共同排序和定位。然后讲各自的并发机制，SQLite WAL 下读者读快照、写入仍串行，PostgreSQL 则要结合隔离级别和行版本来说明可见性。 [Bunny 索引 DDL](./minimax-code/packages/local-runtime-v2/src/infra/db/bunny-store-migrations.ts) · [SQLite 查询规划](https://sqlite.org/queryplanner.html) · [SQLite 隔离](https://sqlite.org/isolation.html) · [SQLite WAL](https://sqlite.org/wal.html) · [PostgreSQL MVCC](https://www.postgresql.org/docs/current/mvcc-intro.html)

### 4. 从「省 token」问到「缓存失效和穿透」

1. **问**　同样读十个文件，程序化工具调用、结果裁剪和 prompt caching 各节省了什么？
2. **追问**　为什么在系统提示词前半段修改一条工具定义，可能让大段历史失去缓存复用？压缩频率和缓存命中之间怎么权衡？
3. **再追问**　团队版为会话详情加 cache-aside 后，无效 ID、单个热点 key 过期、许多 key 同时过期分别怎样影响数据库？
4. **口述答法**　分开统计模型请求次数、缓存和未缓存输入、输出、后台调用及每成功任务花费。应用缓存穿透可用短 TTL 负缓存，若使用 Bloom filter 要说明更新和误判成本。热点击穿可合并同 key 的回源请求，雪崩可用过期抖动和限流缓解。写入后还要用失效策略或版本校验约束陈旧读。 [MiniMax 报告 §3.2–3.4](https://arxiv.org/html/2612.13801v1#S3) · [OpenAI Prompt Caching](https://developers.openai.com/api/docs/guides/prompt-caching) · [AWS 缓存实践](https://aws.amazon.com/builders-library/caching-challenges-and-strategies/) · [System Design Primer](https://github.com/donnemartin/system-design-primer)

## 综合设计题：设计一个 MiniMax Code

**题目**　设计一个本地优先的 Coding Agent。它能在用户授权的仓库里读文件、提交补丁、运行测试、展示进度，支持长任务压缩和意外退出后恢复。下一阶段支持 IDE、CI 和多人团队。以下是面试方案，使用上述项目验证关键设计。

1. **收敛需求。** 先约定单仓库、单活跃 Turn、多入口共享会话。询问任务长度、并发量、读写能力、恢复目标和 token 预算，再确定取舍。
2. **搭最小闭环。** CLI 接 Session/Turn 服务，Agent Loop 调用模型网关和执行器，执行器统一处理审批、工作目录和资源限制。流式事件供界面渲染，关键提交有可恢复的持久化边界。
3. **设计数据。** 写出 `Session`、`Turn`、`ToolInvocation`、`Checkpoint` 和 `Artifact` 的标识与关系。以会话标识和事件序号读取历史，用调用 ID 跟踪副作用。进程崩溃后先核对工具执行记录或工作区状态，再决定是否重试。
4. **控制长任务成本。** 在请求组装处核算上下文，先裁剪或外置大型输出、按需加载工具，再考虑摘要、检索和独立 worker。用同一组任务对比端到端通过率、总 token、每成功任务成本、人工干预次数及 P95 延迟。
5. **按瓶颈扩展。** 接入 IDE 和 CI 时稳定事件协议、支持订阅重连。团队版再讨论租户隔离、任务队列、worker 租约、制品存储、限流和审计。最后回答 worker 执行成功但 ACK 丢失、压缩产物过期、缓存故障时怎样恢复。

可继续追问：「CLI 已显示测试通过，进程随后崩溃，恢复时怎样判断补丁是否还在？」「100 个并发长任务开始压缩，怎样避免模型网关被后台任务耗尽？」口述时按**约束 → 组件 → 数据与提交边界 → 故障恢复 → 度量**回答。入口与事件层可参考 [Codex App Server 工程文章](https://openai.com/index/unlocking-the-codex-harness/)，评测设计可参考 [MiniMax 技术报告](https://arxiv.org/abs/2612.13801)。
