# 04 模型适配与流式恢复：一轮里有几次模型请求

[系列目录](../README.md) · [上一篇：工具、MCP 与执行边界](./03-tools-and-permissions.md) · [下一篇：上下文压缩](./05-context-compaction.md)

本文对读 MiniMax Code v0.8.5（`eccd4e0`）与 Codex（`a68d001`）。假设模型读过 `clamp` 的失败日志，准备返回编辑调用，连接却在参数传完前断开。这个问题串起三层代码：选模型、翻译协议、管理同一个逻辑请求的多次尝试。

## 1. 选模型先确定身份、能力和连接信息

`LocalModelResolver.resolveModel` 从模型引用和配置选择路由，解析 managed 或 BYOK，对接凭据、地址、模型能力和执行所需参数。同一个模型名可能出现在不同服务中，解析时要保留 provider 身份。源码中，显式指定的外部 BYOK 模型若被删除、禁用或找不到连接，会报告配置错误。多 key 配置还有自己的选择生命周期。 [模型解析器](../minimax-code/packages/local-runtime-v2/src/service/model-system/resolution/local-model-resolver.ts) · [解析器测试](../minimax-code/packages/local-runtime-v2/src/service/model-system/resolution/local-model-resolver.test.ts)

沿着 resolver 输出往下读，MiniMax Code 的公开入口支持四类协议。Pi 在 provider 层处理线上的数据结构，Agent Loop 消费统一的内容块和流式事件。

| 线协议 | 源码入口 | 对照时看什么 |
| --- | --- | --- |
| OpenAI Responses | [Responses 转换与流解析](../minimax-code/third_party/pi-mono/packages/ai/src/providers/openai-responses-shared.ts) | 请求的 function call 与输出条目怎样保持调用关联 |
| OpenAI Chat Completions | [Completions provider](../minimax-code/third_party/pi-mono/packages/ai/src/providers/openai-completions.ts) | 工具 delta 怎样归并，兼容端点有哪些字段差异 |
| Anthropic Messages | [Anthropic provider](../minimax-code/third_party/pi-mono/packages/ai/src/providers/anthropic.ts) | 消息块、thinking 与工具结果怎样往返转换 |
| Google Gemini 原生协议 | [Google provider](../minimax-code/third_party/pi-mono/packages/ai/src/providers/google.ts) | 把候选内容转换为 Agent 消息时，文本与工具信息怎样区分 |

可以用 Responses 的 `convertResponsesMessages` 做一次对照。Pi 内部工具标识在这个适配器里包含 call ID 和 item ID 的表示，工具结果取对应的 call ID 发回。统一接口之上，循环能照常按工具 ID 配对，协议层仍需保留重放所需的字段。模型与提供商切换时，还要考虑上下文长度、推理设置以及历史中存留的协议专有内容。 [Responses 消息转换](../minimax-code/third_party/pi-mono/packages/ai/src/providers/openai-responses-shared.ts) · [Pi 消息和用量类型](../minimax-code/third_party/pi-mono/packages/ai/src/types.ts)

## 2. 从 429 追到重试预算

一个产品 Turn 可包含多个逻辑模型请求。每个逻辑请求又可能因为短暂故障产生多次实际访问 provider 的尝试。`llm-retry.ts` 给同一逻辑请求共享身份和预算，`llm-retry-support.ts` 处理错误分类、服务端提示、等待与流重置。判断需要等待多久时，可以找 `Retry-After`、响应体附加提示和限流重置头的处理。对外部传入的等待时间仍有上界和总预算，用户取消应能终止等待。 [重试主体](../minimax-code/packages/agent-core/src/pi-turn-runner/llm-retry.ts) · [重试辅助逻辑](../minimax-code/packages/agent-core/src/pi-turn-runner/llm-retry-support.ts)

| 观察到的情况 | 可以如何理解重试 |
| --- | --- |
| 第一次收到 429，且还没有对外交付内容 | 可以在策略和预算内丢弃该次尝试、等待后请求，保持同一逻辑调用。 |
| 用户已经看到半段文字，遇到可识别的瞬态中断 | 支持 `recoverPartialStream` 的路径先通知消费者清除该次 partial，再重发请求。新回复可能和旧回复不同。 |
| 已经有工具结果入历史，下一次模型请求失败 | 重试目标是后续模型请求。若要继续一个失败的业务步骤，先用工具记录和实际文件状态判断副作用。 |
| 用户停止或凭据、请求配置有问题 | 停止应传播到等待和流，配置类错误由错误分类反馈给调用方。 |

最容易混淆的是「流重连」与「重新采样」。源码里的 partial 恢复是受限条件下的 resend，发给界面的 reset 用来撤掉前一次尝试的展示。把旧半句和新全文直接拼接，会在用户视图和日志里制造没有实际发送过的完整答复。 [流重置实现](../minimax-code/packages/agent-core/src/pi-turn-runner/llm-retry-support.ts) · [重试策略选项](../minimax-code/packages/agent-core/src/pi-turn-runner/llm-retry.ts)

## 3. 用量怎么记，如何做故障实验

Pi 的 Usage 包含 `input`、`output`、`cacheRead`、`cacheWrite` 等字段。读具体 provider 的用量转换再解释这些桶。例如 Responses 能从输入明细拿到缓存读取量。重试层会保留各实际尝试已知的用量，失败流可能只报告部分使用量。计算任务成本需要考虑多次尝试、缓存费率与数据是否完整。 [Usage 定义](../minimax-code/third_party/pi-mono/packages/ai/src/types.ts) · [Responses 用量转换](../minimax-code/third_party/pi-mono/packages/ai/src/providers/openai-responses-shared.ts) · [部分流用量处理](../minimax-code/packages/agent-core/src/pi-turn-runner/llm-retry-support.ts)

读现有 [模型重试测试](../minimax-code/packages/agent-core/test/unit/pi-turn-runner/llm-retry.test.ts) 时，可以把每个用例画成状态表，用例已覆盖首次 429、等待上限、用户中断以及部分用量。为了验证 `clamp` 场景，还可以设计一个 mock provider，让第一段流在编辑参数未齐时断开，第二次返回完整动作，记录函数执行次数。将测试断言分为事件投影、工具副作用、实际尝试数三个维度。这样能识别 UI 看起来恢复了、工具却被重复运行的问题。

## Codex 对读与面试递进

对 Codex，从 [`prepare_provider_request`](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/model-provider/src/request_preparation.rs) 找 provider 请求准备，再读 [codex-api](https://github.com/openai/codex/tree/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/codex-api) 的端点与流适配。OpenAI 的工程文章以 Responses 模型请求举例。MiniMax Code 这条阅读路径有独立的多协议 resolver 和 Pi provider。比较时建议用相同的工具调用与限流场景，逐一核对输入投影、流错误、恢复和记账。 [Codex Agent Loop 工程文章](https://openai.com/index/unrolling-the-codex-agent-loop/)

1. **统一模型接口至少要有哪些东西？** 我会抽象模型身份和能力、输入内容块、流式事件、工具调用关联、停止原因和用量。协议专有的 ID 或元数据由适配层维护，重放时得拿得到。
2. **429 怎么重试？网络超时呢？** 先分类，读服务端等待提示，设每次尝试和整次调用的预算，带取消地等待。重试要能区分逻辑调用和实际尝试，用延迟与尝试数一起观察。
3. **半截工具 JSON 断流，能续写它吗？** 我会让过期尝试退出展示和执行边界。若允许恢复，用独立尝试重发并给 UI reset，收到新的完整调用且通过校验以后再执行一次。
4. **为什么压测记录的 token 比最终回复多？** 统计口径可能只展示了最后一次成功尝试，账务还包含失败尝试、不完整用量和缓存桶。需要用逻辑请求 ID 串起各尝试并标记已知范围。
