# 05 上下文压缩：怎样在窗口缩小后继续原任务

[系列目录](../README.md) · [上一篇：模型适配与流式恢复](./04-model-providers.md) · [下一篇：Memory 与召回](./06-memory-and-retrieval.md)

本文对读 MiniMax Code v0.8.5（`eccd4e0`）与 Codex（`a68d001`）。试想 `clamp` 从三条单元测试发展为一个长任务，中间读了多次日志，尝试过几条失败命令，用户还补充了约束“保留原测试”。上下文压缩需要让下一次请求装得下，也要让模型记住哪些方案已经试过、哪里失败、下一步该验证什么。

## 1. 先分清触发线与输入上限

自动压缩在下一次 LLM 请求前判断完整请求的 footprint。它除了会话消息，还受当前模型、系统提示、工具目录和序列化后的 payload 影响。查看 `prepareAutomaticCompaction` 会看到三类入口：输入 token 严格超过 `automaticTriggerAt`、支持该路径的模型超过序列化字节限制，以及 provider 拒绝后带 recovery 标记的请求。绑定 thinking 前缀的模型有例外，字节估计本身不会触发该路径。 [自动压缩](../minimax-code/packages/harness/src/compaction/automatic-context-compactor.ts)

`resolveCompactionTokenBudget` 给出两个数。输入上限 `providerInputLimit` 综合窗口比例、固定预留、动态输出下限和安全边距。自动触发线先为输出留空间，再取余量的 95%，并受输入上限约束。用户可用 `contextManagement.compactionTriggerAt` 降低触发线，配置可以是窗口比例或绝对 token 数。以窗口 128,000、配置最大输出 32,000 为例，默认自动触发线为 91,200，保守输入上限为 109,568，设置 `0.60` 后触发线变为 76,800。这个例子使用普通会话预算函数，数值不直接套用到 Bunny。 [预算函数](../minimax-code/packages/agent-modules/context-manager/src/provider-budget.ts) · [默认设置](../minimax-code/packages/agent-modules/context-manager/src/settings.ts)

## 2. 跟一次 checkpoint 生成，看看保留了什么

1. **整理摘要输入。** `compactContext` 先校验输入，再调用 `withSettledToolRounds`。正常历史按原样传递。遗留或中断历史里如果有缺少结果的调用或孤立结果，会尝试得到仍可解析的已配对历史，并记录该次修复。 [配对与压缩入口](../minimax-code/packages/harness/src/compaction/algorithm/compact-context.ts)
2. **调用压缩模型。** checkpoint provider 将历史投影成独立的压缩请求。压缩控制消息只要求做摘要，历史作为待处理的材料。压缩请求本身也得符合预算。过大的候选可以按有界的回退路径丢弃工具结果正文、缩减媒体或改用更小的历史表示。 [Checkpoint Provider](../minimax-code/packages/harness/src/compaction/execution/checkpoint-provider.ts) · [候选与回退](../minimax-code/packages/harness/src/compaction/algorithm/compact-context.ts) · [压缩控制](../minimax-code/packages/harness/src/compaction/algorithm/checkpoint-protocol.ts)
3. **重建下一次模型输入。** 普通 `compactContext` 构造 checkpoint 消息，可附加更早的文件引用、子任务状态和运行时提醒，然后测量完整替代请求。若子任务附加状态让请求超限，可尝试省略后再测量。最终仍无法通过预算检查时，返回明确错误，不能发布一个装不进下一次请求的摘要。 [Checkpoint 格式](../minimax-code/packages/harness/src/compaction/algorithm/checkpoint-format.ts) · [替换与测量](../minimax-code/packages/harness/src/compaction/algorithm/compact-context.ts)
4. **在宿主提交。** 压缩算法产出替换计划，宿主依托历史写入路径提交变更。自动和手动入口共享一部分算法与格式，并有各自的触发与安装逻辑。分析故障时分别记录生成、测量和正式提交发生到了哪一步。 [宿主压缩执行器](../minimax-code/packages/harness/src/agent-host/compaction/agent-host-compaction-executor.ts) · [历史写入器](../minimax-code/packages/harness/src/agent-host/history/committed-history-writer.ts)

给 `clamp` 的摘要可以保留目标、用户约束、已定位文件、测试失败的诊断和值得继续验证的命令。原始日志可以通过来源路径按需回查。面试中要说明保留策略与实现位置，普通 checkpoint 的替代列表和 Bunny 的近期轮次保留属于不同路径。 [普通 Checkpoint 格式](../minimax-code/packages/harness/src/compaction/algorithm/checkpoint-format.ts) · [分段保留算法](../minimax-code/packages/local-runtime-v2/src/service/turn-system/compaction/segment/algorithm/retention.ts)

## 3. Bunny 的协调器为什么另有分段压缩

Bunny 的协调器负责多条工作线。技术报告 §3.5 描述了一条较早的软线，协调器越过软线时后台总结已覆盖对话，在后续 Turn 边界更换交接头，工作状态账本可独立保留，详细信息可回查历史。报告评测使用了约 0.60 倍窗口的软线，分析了检索开关、主请求成本和后台摘要成本。该数字用于理解论文实验，阅读本地实现要看 segment 自己的窗口边界、重建预算和预算分摊。 [技术报告 §3.5](https://arxiv.org/html/2612.13801v1#S3.SS5) · [分段预算](../minimax-code/packages/shared/src/segment-context-budget.ts) · [后台协调](../minimax-code/packages/local-runtime-v2/src/service/turn-system/compaction/segment/coordinator/background.ts)

从 [重建管线](../minimax-code/packages/local-runtime-v2/src/service/turn-system/compaction/segment/rebuild-pipeline.ts) 和 [提交协调](../minimax-code/packages/local-runtime-v2/src/service/turn-system/compaction/segment/coordinator/commit.ts) 对照摘要、近期轮次、用户原话和账本怎样进入新的请求。最重要的失败情形是后台摘要生成后，主线又收到更新。面试方案可以让摘要标记覆盖范围和基底版本，安装时校验边界并保留之后的增量。只有覆盖区间明确，才能解释一条新消息为什么在新窗口仍然可见。

## 4. 怎么验证一次压缩有效

- **预算与结构。** 可以直接调用 [预算函数](../minimax-code/packages/agent-modules/context-manager/src/provider-budget.ts) 检查 128K 的三个数。阅读 [自动压缩测试](../minimax-code/packages/harness/src/compaction/automatic-context-compactor.test.ts) 时，找到恰好等于阈值和超过阈值的边界。再读 [算法测试](../minimax-code/packages/harness/src/compaction/algorithm/compact-context.test.ts) 如何验证孤立工具调用、超预算候选和测量后取消。
- **任务质量。** 用长版 `clamp` 任务固定输入和测试环境，在压缩前后验证“保留原测试”、最终测试通过、避免重复尝试已失败的命令。分别记录主请求、摘要请求和历史回查的次数、token 与成功率。
- **可恢复性。** 给后台摘要插入延迟，在完成前提交新的用户纠正。检查恢复后的模型请求是否还包含纠正，是否出现旧摘要覆盖了新状态。用原消息的标识或增量边界定位丢失发生在哪一步。

## Codex 对读与面试递进

Codex 的固定提交同时提供本地压缩与远端压缩入口，还有会话内的后台压缩组织代码。跟本地 `run_compact_task` 看本地历史如何构建，跟远端 V2 的响应收集和安装看哪些由客户端保留，跟 `async_compaction.rs` 看后台产物的领取时机。OpenAI Responses 的服务接口还可以返回不透明的压缩条目。面试时比较 MiniMax 的结构化 checkpoint 与 Codex 的各条路径，要说明产物由谁生成、客户端能检查什么、能否回查原历史，以及失败发生时如何继续。 [Codex 本地压缩](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/core/src/compact.rs) · [Codex 远端压缩](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/core/src/compact_remote_v2.rs) · [Codex 后台压缩](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/core/src/session/async_compaction.rs) · [Responses 压缩文档](https://developers.openai.com/api/docs/guides/compaction)

1. **为什么不等窗口满了再压？** 摘要也需要输入空间和输出余量。先把工具 schema、提示和媒体都算进去，预留正常生成及压缩预算，再定义触发阈值和硬上限。
2. **直接丢最旧的一半可行吗？** 发请求前先检查工具调用和结果的关系，并保留用户约束、进行中的任务和能追溯的事实。摘要是模型生成的，可用原始出处和固定格式提高后续核对能力。
3. **摘要生成成功但替换后还是超限怎么办？** 完整请求必须重新测量，计算系统提示、工具和附加状态。可以用有界回退生成更小的候选，失败时保留可恢复的历史边界和明确失败原因。
4. **更频繁压缩一定更便宜吗？** 我会在同一批任务上同时算主模型成本、摘要成本和检索成本，并看延迟、通过率和用户约束保留率。前缀变化还可能影响缓存，比较要按缓存读取和未缓存输入拆开。
