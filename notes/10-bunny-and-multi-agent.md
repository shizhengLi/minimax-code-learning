# 10 Bunny 与多 Agent：怎样把委派、验收和恢复放在一条主线上

[系列目录](../README.md) · [上一篇：缓存穿透、击穿与一致性](./09-caching.md) · [下一篇：四种 Coding Agent 对读](./11-codex-claude-mimo.md)

本文基于 MiniMax Code v0.8.5（`eccd4e0`）和 Codex（`a68d001`）。单个 `clamp` 修复在一个 Turn 做完就够了。如果任务变成修复实现、检查上下游影响、独立复核测试，再加上一条并行的项目工作线，就能看出协调器的价值。用户把目标和更正告诉一个长期主会话，协调器把局部工作交给独立任务会话，并负责汇总与验收。

## 1. 主会话、Space、Assignment 各持有什么

| 对象 | 负责保存什么 | 阅读入口 |
| --- | --- | --- |
| Bunny 主会话 | 用户交互、工作线选择、协调和最终汇报 | [Bunny Service](../minimax-code/packages/local-runtime-v2/src/service/bunny/orchestration/bunny.service.ts) |
| Space | 事项目标、项目范围、阶段上下文与相关会话 | [Workline Service](../minimax-code/packages/local-runtime-v2/src/service/bunny/orchestration/workline.service.ts) |
| Assignment | 某次委派的任务会话、归属、状态、回报和完成处理 | [Assignment Service](../minimax-code/packages/local-runtime-v2/src/service/assignment/orchestration/assignment.service.ts) |
| 工作状态账本 | 可以独立查询和更新的纠正、约束、未决事项 | [Working State Service](../minimax-code/packages/local-runtime-v2/src/service/working-state/working-state.service.ts) |
| 交付库 | 可浏览的交付文件，以及它们关联的任务和事项 | [Library Service](../minimax-code/packages/local-runtime-v2/src/service/session-system/files/library/service.ts) |

`/space`、`/tasks`、`/library` 对应不同的用户问题：现在关注哪个事项、哪些任务还在跑、交付物在哪里。Bunny 主会话的 segment 压缩可以整理很早的上下文，账本和任务状态仍有各自的持久化接口。预览体验受版本和配置限制，按上游说明启用。 [Bunny 预览说明](../minimax-code/README_ZH.md#bunny-协调器预览) · [分段压缩](./05-context-compaction.md)

## 2. 用一个委派说明交接和验收

给 worker 的输入可以是「只修改 `clamp.mjs`，以三条现有测试全部通过为验收；保留 `clamp.test.mjs`；交付补丁和实际测试结果」。另一个只读 verifier 可独立检查差异和测试证据。先写清任务范围与验收标准，再决定哪些约束来自用户原话、哪些是项目约定。源代码可以从 `AssignmentService.create` 找到任务创建路径，继续追任务状态及回报。 [Assignment 创建](../minimax-code/packages/local-runtime-v2/src/service/assignment/orchestration/assignment.service.ts) · [状态归约](../minimax-code/packages/local-runtime-v2/src/service/assignment/orchestration/status.service.ts)

报告里的协调器和 worker 各自持有上下文。下行给目标、标准和必要约束，上行给结构化报告与证据线索。协调器有需要时再读取原始详情。源码的报告服务负责观察、聚合和发送，还能在协调器忙时延后交付。打开 `setCompletion` 对照最后一轮 worker 停止、报告送达、协调器验收这三个状态，便于回答「最后一条工具成功就算任务完成吗」。 [Assignment Report Service](../minimax-code/packages/local-runtime-v2/src/service/assignment/orchestration/report.service.ts) · [技术报告 §3.5 与 §4](https://arxiv.org/html/2612.13801v1#S4)

## 3. 报告重复、进程重启和共享工作区怎么办

`AssignmentReportService.ready` 会在启动时检查可恢复的任务。源码里有用 Session ID 和 Turn ID 组合的轮次去重键，以及根据 `lastReportedKey` 判断最近报告是否已交付的路径。状态判断还考虑待答问题、后台工作和排队输入。面试时可从「worker 已提交结果，协调器在确认前退出」切入，说明恢复应读取哪些持久事实、如何识别同一轮报告以及何时推进下一状态。 [报告恢复与去重](../minimax-code/packages/local-runtime-v2/src/service/assignment/orchestration/report.service.ts) · [任务状态](../minimax-code/packages/local-runtime-v2/src/service/assignment/orchestration/status.service.ts)

共享仓库时要单独考虑写入冲突。团队版可以限制并行 worker 只读或各自修改不同文件，确实需要重叠写入时，可用独立 worktree 产生补丁，由单个合并者检查基线和冲突。即使两个任务各自测试通过，也要在合并后的实际工作区再次验收。这是架构设计题中的一种方案，工作线和任务会话本身提供了组织和状态边界。

复现实验建议设两个合成任务，固定父任务和验收条件。先观察一份报告在协调器忙时怎样等待，再在 worker 完成与协调器接收之间停止运行时，核对重启后报告是否可见及是否重复。还可阅读本地 TUI 测试如何验证 Space 和 Library 的展示接线。 [Space 测试](../minimax-code/packages/tui/test/unit/tui-bunny-space.test.ts) · [Library 测试](../minimax-code/packages/tui/test/unit/tui-bunny-library.test.ts)

## 4. 为什么给协调器与 worker 配不同模型

论文中的 111 任务试验里，worker 用了约 90% 的委派 token。作者比较的部分「M4 协调器 + Flash worker」组合，在其 API 标价场景下，成本约为 M4 High + M4 Medium 基线的 0.23 到 0.45 倍。不同组合有各自的质量结果。例如 M4 High 协调器的两种便宜 worker 组合得分为 0.688 到 0.689，基线为 0.700。这些点估计适合说明为何要分角色测量，实际选型仍需验证当前任务的通过率、交接开销和协调质量。 [技术报告 §4.4 与表 10](https://arxiv.org/html/2612.13801v1#S4.SS4)

拆任务也会增加成本，包括 worker 的独立前缀、协调器的拆解与验收、报告回传，以及冲突时的返工。面对紧耦合的单项修改，应先评估能分出多少互相独立的工作，再决定使用单 Agent、并行只读探索或多 worker 实现。

## Codex 对读与面试递进

Codex 可从 Rust core 的 agent control 追 worker 启动、上下文与结果交付。从 Bunny 的 Space 和 Assignment 开始对读时，分别比较长驻工作线、任务状态、消息交付和最终完成判定。对两个项目都用相同问题追源码：谁可以派发，子任务拿到什么，谁消费报告，取消如何传播。 [Codex Agent Spawn](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/core/src/agent/control/spawn.rs) · [Codex Agent Delivery](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/core/src/agent/control/delivery.rs)

1. **为什么要分 coordinator 和 worker？** 将局部执行放进独立上下文，协调器保留用户意图、跨任务约束和验收权。要算清拆解、复核、交接与独立上下文的成本。
2. **worker 报告完成，主会话凭什么验收？** 交接前定义可验证标准。报告给版本、修改范围、测试结果和证据入口，协调器或 verifier 对实际制品做核查。
3. **worker 已经交付，ACK 丢失怎么办？** 用 Assignment 与轮次标识去重，区分结果已持久化、已发送和已验收。重试发送可恢复报告，避免重复执行已完成的写操作。
4. **怎么限制并行和花费？** 给项目、各 worker 和协调器设置并发上限、截止时间与费用预算。按通过率、每成功任务成本、P95 延迟和人工干预量衡量配置效果。
