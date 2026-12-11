# 07 如何少用 token：减少请求、缩短输入、复用前缀

[系列目录](../README.md) · [上一篇：Memory 与召回](./06-memory-and-retrieval.md) · [下一篇：SQLite 与索引](./08-storage-and-indexes.md)

本文基于 MiniMax Code v0.8.5（`eccd4e0`）和 Codex（`a68d001`）。把 `clamp` 的两个小文件换成十个实现文件、几份日志和一批 MCP 工具。每次模型请求都可能携带系统提示、工具定义和历史，所以一次工具读取除了自己的结果，还会影响后续请求成本。

## 1. 先算清 token 从哪里来

举一个简化的离线账本。假设初始输入为 2,000 token，每次调用为下一次增加 1,000 token，连续请求 5 次，则累计输入是 2,000 + 3,000 + 4,000 + 5,000 + 6,000 = 20,000。如果每次只增加 250 token，则降到 12,500。模型请求仍为 5 次，减少的是历史增长及后续重读。前缀缓存影响这些输入的计价和推理前处理，另外还要统计输出和辅助调用。 [技术报告 §3](https://arxiv.org/html/2612.13801v1#S3) · [OpenAI Prompt Caching](https://developers.openai.com/api/docs/guides/prompt-caching)

| 优化点 | 直接作用 | 需要测的代价 |
| --- | --- | --- |
| Tool Search | 减少冷门工具的内联 schema | 搜索与 schema 加载的额外往返、找错工具 |
| PTC | 将可组合工具操作放进一次程序调用，并控制返回结果 | 脚本生成开销、复杂分支失败和重试 |
| 外置工具输出与压缩 | 限制历史规模，保留可按需读取的线索 | 额外回查或摘要请求、关键证据遗漏 |
| 冻结前缀 | 帮助支持的 provider 复用相同前缀 | 新工具或记忆何时更新、命中率与账单变化 |

## 2. Tool Search 解决目录成本，PTC 解决编排成本

Tool Search 给模型一个按需查目录的入口。沿 `createToolSearchTool` 看过滤条件、结果上限，再到 MCP disclosure 的请求上下文、窗口和加载逻辑，观察工具何时才进入模型的可见集合。报告 §3.2 里可以找到大目录和按需披露的对照。对一个每轮只用一两个工具、又有庞大工具目录的 Agent，重点测第一轮 schema 的占用、找到目标工具所需的步数以及后续缓存效果。 [Tool Search](../minimax-code/packages/agent-tools/src/mcp-disclosure/tool-search.ts) · [窗口实现](../minimax-code/packages/agent-tools/src/mcp-disclosure/window.ts) · [技术报告 §3.2](https://arxiv.org/html/2612.13801v1#S3.SS2)

PTC 的 `run_code` 让模型描述一段程序，经 QuickJS 调用多个适用的子工具。用 `clamp` 举例，可以批量读取实现和测试，再只返回相关函数、断言与文件位置。子调用的宿主权限仍通过工具桥执行。外层结果过大时，`return-spill.ts` 有截短和写出完整制品的路径。可选的会话 `store` / `load` 把某些中间值放在会话存储里，后续按需引用。 [`run_code` 入口](../minimax-code/packages/harness/src/agent-host/runner/ptc/run-code-tool.ts) · [子工具桥](../minimax-code/packages/harness/src/agent-host/execution/ptc/child/tool-bridge.ts) · [结果外置](../minimax-code/packages/harness/src/agent-host/execution/ptc/return-spill.ts) · [会话 Store](../minimax-code/packages/harness/src/agent-host/execution/ptc/session-store)

批处理最适合已知的一组独立读取和本地过滤。如果下一步依赖中间结果的语义，模型可能还得多次思考和调用。实验要把重试的脚本、输出和失败任务全计入。用户在 UI 上看到的子调用条数，也可以和进入模型上下文的外层结果数量不同。

## 3. 什么情况下前缀会重新生成

读 `FrozenTurnPrefixes` 可以看到 Bunny 主会话的进程内冻结。一次 segment 内复用系统提示和工具定义。重建 segment、缓存到期、模型切换以及特定的设置变更可刷新相应部分。源码还区分用户在设置中改记忆与 Bunny 在工作段内记下一条新信息。本文用合成会话直接调用源码，验证了同一 segment 内复用提示与工具定义、设置中修改记忆只刷新系统提示、重建 segment 则刷新两者。此检查覆盖本地请求准备，实际 provider 命中要读取账单和 usage。 [Bunny 前缀冻结](../minimax-code/packages/harness/src/agent-host/execution/turn-state-layer/prefix-freeze.ts)

TUI 的会话统计把新鲜输入、缓存读取和缓存写入合成 prompt token，使用缓存读取量除以该总和得到读取比例。排查「看起来命中率很高，账单却没降」时，应同时看输入总规模、输出、缓存写入、模型费率和失败尝试。一处成本变化也可能来自压缩频率或工具调用轮数。 [TUI 缓存指标](../minimax-code/packages/tui/src/application/session-cache-metrics.ts) · [模型用量与重试](./04-model-providers.md)

## 4. 怎样做可比的实验

给同一模型同一仓库准备三个变量：工具目录规模、工具输出体积、是否允许 PTC。固定任务、测试和预算，分别记录模型请求数、原始输入输出、缓存读取与写入、失败重试、耗时和验证结果。MiniMax 的上游 README 说明了用于关闭 PTC 的选项，具体命令位置看当前版本帮助。提供方缓存对照需区分冷请求和热请求；可以先在离线环境用账本计算验证统计口径。 [MiniMax README](../minimax-code/README_ZH.md) · [技术报告 §3.3–3.4](https://arxiv.org/html/2612.13801v1#S3.SS3)

## Codex 对读与面试递进

Codex 的 tool_search handler 与 code-mode 目录是可对读的工具发现和程序化工具入口。再从 `session/turn.rs` 追每次发送给模型的 input 与工具目录，结合 provider 公开的前缀缓存语义对比。MiniMax 的 Bunny 前缀冻结和普通 MCP 披露各有独立实现，比较时明确启用了哪一条路径。 [Codex Tool Search](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/core/src/tools/handlers/tool_search.rs) · [Codex Code Mode](https://github.com/openai/codex/tree/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/code-mode) · [Codex Turn](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/core/src/session/turn.rs)

1. **省 token 从哪里着手？** 先查模型往返次数、每次请求固定开销和历史增长量，找成本的主因，再选择工具披露、结果裁剪、PTC 或压缩。
2. **缓存命中后窗口变大了吗？** 缓存复用预处理，逻辑输入依旧包括命中的前缀。窗口压力仍要通过减少输入、历史替换或按需加载控制。
3. **前缀里一项工具变了怎么办？** 先说明更新契约，再决定立即刷新或在受控边界更新目录。比较变更点、缓存重用率与正确工具是否可见。
4. **A 方案省 30% token，如何证明值得上线？** 固定任务与验收条件，算每个成功任务成本，计入所有后台及失败尝试，同时检查延迟和任务质量。
