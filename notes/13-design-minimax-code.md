# 13 从零设计一个 MiniMax Code：从本地 CLI 到团队版

[系列目录](../README.md) · [上一篇：评测与可观测性](./12-evaluation-and-observability.md) · [下一篇：递进式面试题与答案](./14-interview-drills.md) · [详细设计与源码对照](./13a-design-minimax-code-in-depth.md)

题目是设计一个本地优先的 Coding Agent。它能在授权仓库中读文件、应用补丁和运行测试，可显示进度，遇到长上下文和进程退出时能接着工作。后续接入 IDE、CI 和团队执行环境。本篇提出的是面试方案，源码引用用于对照可借鉴的模块。 [MiniMax 公开架构](../minimax-code/docs/architecture.md) · [Codex App Server 工程文章](https://openai.com/index/unlocking-the-codex-harness/)

## 1. 先把需求说成可验证的约束

第一版支持单仓库，每个 Session 同时最多一个 active Turn。用户可开始、查看、停止和恢复任务。用 `clamp` 定义验收：复现初始失败，只修改实现，最后三条测试通过，原测试文件内容一致。中断后至少能回到最近一次确认的持久边界，并解释哪些操作结果未知。

继续问模型与权限配置、工作区所在位置、需要保留多长历史、是否允许代理发起网络访问，以及是否要求机器重启后自动继续。团队版再问用户数、任务同时执行数、排队时延目标和每任务花费上限。这些约束决定存储、运行时隔离和扩容成本。 [clamp 示例](../minimax-code/examples/clamp) · [执行权限](./03-tools-and-permissions.md)

## 2. 最小系统有哪些模块

| 模块 | 责任 | 首版接口或产物 |
| --- | --- | --- |
| CLI 与事件适配器 | 输入命令、呈现进度并接收审批响应 | 开始、查询、取消、续跑；版本化事件 |
| Session / Turn 服务 | 校验归属，控制一轮的受理、取消与恢复 | `startTurn`、`getTurn`、`cancelTurn` |
| Agent Loop 与上下文构建 | 组装请求、消费流、处理工具结果、决定继续或结束 | 逻辑模型请求、checkpoint 与证据引用 |
| 模型网关 | 协议转换、超时、重试、用量 | 统一输入输出与实际尝试记录 |
| 执行器与权限 | 判定可执行动作并限制真实进程的能力 | 工具调用、审批请求、退出状态、制品 |
| 持久层 | 会话、事件、调用状态与制品索引 | 本地 SQLite 加会话制品目录 |

开始时可以把这些模块放在同一进程。单个 runner 按 Turn 身份工作，Session 服务负责防止两次同时受理。对外稳定的是操作和事件结构，客户端无需要了解模型 provider 的内部流事件。一旦加 IDE 或 CI，命令入口与输出通道分别适配。 [MiniMax CliService](../minimax-code/packages/local-runtime-v2/src/local/cli-service.ts) · [MiniMax Headless 契约](../minimax-code/packages/code-sdk/src/types.ts) · [Codex App Server](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/app-server/src/message_processor.rs)

## 3. 数据模型与提交边界

| 实体 | 建议标识和字段 | 持久化保证 |
| --- | --- | --- |
| Session / Turn | `sessionId`、`turnId`、`clientRequestId`、状态、工作区引用 | 同会话同请求 ID 返回已有 Turn；同 ID 对应不同载荷时拒绝；保存受理及终态 |
| Event | `sessionId`、递增 `seq`、`turnId`、事件类型 | 对状态恢复必要的事件事务性提交，客户端按序号补读和去重 |
| ToolInvocation | `turnId`、`toolCallId`、输入摘要、执行状态、制品引用 | 跟踪已受理、执行中、已确认结果和结果未知 |
| Checkpoint | 覆盖截止序号、基底版本、摘要、来源引用 | 安装前检查边界，保留截止序号之后的新增消息 |
| Artifact | `artifactId`、工作区版本、内容摘要、大小或路径 | 写入并校验后再发布引用，可回查大日志与补丁 |

事件订阅可以定义成 `subscribe(sessionId, afterSeq)`。客户端重连后从自己的最后已消费序号补读。服务要处理「补读结束、订阅还没建立」期间新增的记录，可先注册订阅再按水位补读并去重，或由同一游标消费持久事件。逐 token UI 增量可以短暂保留，恢复时用已提交的消息与终态重建界面。Codex App Server 用客户端协议向上提供 thread 和 turn；MiniMax 则提供进程内适配和 Headless 事件视图。 [MiniMax 历史提交](../minimax-code/packages/harness/src/agent-host/history/committed-history-writer.ts) · [Codex Rollout Recorder](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/rollout/src/recorder.rs)

## 4. 三个必须讲清楚的故障窗口

- **补丁已写，执行记录还没提交。** 本地 SQLite 无法和普通文件写入共享事务。恢复时核对基底版本、补丁前后内容哈希和现有文件状态。若已达到预期结果，继续验证；若结果未知，按工具可重入性处理。外部服务动作使用稳定的幂等键或查询接口核对。
- **取消发生在审批到执行之间。** 将批准绑定到请求身份和待执行参数，执行前再检查 Turn 是否仍有效。取消后持久化已确认的结果和终态。若工作已执行，取消只阻止后续步骤；已有影响交给读回与对账。
- **摘要完成时有新的用户纠正。** 记录摘要覆盖的最大序号与生成基底，安装时校验。未覆盖的用户输入需要保留，并对比实际发出的下一个请求。验证时检查「保留原测试」仍随任务延续。

这些场景可以做成故障注入，观察恢复后产生了哪些文件和记录。MiniMax 的 [Turn 执行服务](../minimax-code/packages/local-runtime-v2/src/service/turn-system/execution/turn-execution.service.ts) 和 Codex 的 [中止与 Turn 处理器](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/app-server/src/request_processors/turn_processor.rs) 可作边界示例。

## 5. 加入 IDE、CI 和团队执行

1. **IDE 与 CI。** 稳定事件版本与终态，定义终端状态码和输出 schema。IDE 可重订阅和回答审批，CI 配置明确的自动化权限和预算。
2. **多 worker。** 团队版可将任务受理与执行分离。数据库事务提交任务与待发送记录，队列异步派发。领取使用租约，租约过期后由新领取者持有单调递增的代次，旧 worker 的晚到状态更新要被拒绝。外部副作用仍需幂等或对账。
3. **隔离与制品。** Worker 在隔离工作区内运行，访问按租户、项目与动作授权。补丁、测试日志用制品存储，执行状态保留在数据库。并行写同一文件时可以由单个合并者做基线与冲突检查。
4. **容量与背压。** 示例假设高峰每秒到达 2 个任务，平均占用 worker 90 秒，稳定运行时平均需要约 180 个执行槽。再按延迟目标和任务时长分布留余量。同步看模型请求并发与 token 限额；需要隔离后台压缩、交互请求和批量任务时，为它们设预算与排队上限。
5. **质量与运营。** 把测试通过率、成功任务成本、P95、断点恢复率、排队拒绝率和人工干预纳入看板。对审批 ID、工作区版本、制品引用记录可核对的审计事实，避免默认收集完整 prompt 和私有文件。 [评测与可观测性](./12-evaluation-and-observability.md) · [多 Agent 交付](./10-bunny-and-multi-agent.md)

## 面试中的三分钟口述

我会先限定本地单仓库、单活跃 Turn，定义可验证产物。CLI 接 Session 服务，Agent Loop 使用模型网关与权限受控的执行器，持久层记录 Turn、调用和制品。实时输出由接入层投影，崩溃恢复从持久边界重建，文件动作遇到未知结果先核对工作区。随着 IDE、CI 和多人并发加入，再逐步引入可恢复订阅、队列、租约、隔离工作区和独立预算。最后用任务通过率、成本、尾延迟和恢复演练验证设计。
