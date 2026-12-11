# 02 一次 Turn 怎样跑完：从模型流到工具结果

[系列目录](../README.md) · [上一篇：从入口看架构](./01-runtime-overview.md) · [下一篇：工具、MCP 与执行边界](./03-tools-and-permissions.md)

本文基于 MiniMax Code v0.8.5（`eccd4e0`）和 Codex（`a68d001`）。继续用修复 `clamp` 的任务追一轮。第一遍只跟普通本地会话，注意 MiniMax 产品层的 Turn 可以包含 Pi 循环的多次 `turn_start` / `turn_end`。两者的计数单位不同。

## 先读懂一次修复有哪些观察结果

用 [上一篇的临时目录](./01-runtime-overview.md#从一个可以复现的任务开始) 运行失败用例。一个可能的执行轨迹是读实现和测试，运行第一次 `node --test`，修改实现，运行第二次测试，然后输出总结。这样可以看出，模型拿到失败日志之后才有机会解释失败并尝试修复。具体工具组合与往返次数取决于模型、工具目录和 PTC 配置。 [官方示例与演示](../minimax-code/docs/demo.md) · [PTC 说明](../minimax-code/README_ZH.md)

给自己三个检查点。第一次测试应得到 2 个失败，修复后应得到 3 个通过，测试文件应保持相同内容。这比数界面出现了几个气泡更适合验证整轮任务。本文用临时副本手动应用 `Math.min(max, Math.max(min, value))` 验证了回归结果。具体的模型事件可用 [Exec 公开契约](../minimax-code/packages/code-sdk/src/types.ts) 和下文的测试代码对照。

## 1. 从产品 Turn 到 Pi 循环

应用层把即时发送交给 Turn 服务。`submitTurn` 处理输入准备和受理，`startAcceptedTurn` 处理已受理 Turn 的启动。进入 harness 后，`createTurnExecutor` 接上宿主端口、历史结果处理、输入准备和 `LocalAgentTurnRunner`。后者通过 `PiTurnRunner` 组装 Pi Agent。这样读下来，可以区分「谁允许这轮开始」「谁组装执行条件」「谁不断调用模型」。 [Turn 执行服务](../minimax-code/packages/local-runtime-v2/src/service/turn-system/execution/turn-execution.service.ts) · [harness 执行入口](../minimax-code/packages/harness/src/engine/kernel/turn-executor.ts) · [LocalAgentTurnRunner](../minimax-code/packages/harness/src/agent-host/runner/local-agent-turn-runner.ts) · [Pi Agent 装配](../minimax-code/packages/agent-core/src/pi-turn-runner/agent.ts)

要看下一次模型调用究竟带了什么，从 vendored Pi 的 `streamAssistantResponse` 入手。它先应用可选的 `transformContext`，再经 `convertToLlm` 生成模型消息，并把系统提示、消息和当前工具目录交给流式调用函数。调用参数含 `AbortSignal`，并可在调用前通过 `getApiKey` 解析凭据。剪裁历史、注入提醒或更换模型时，重点看这些转换发生在请求前还是工具批次收尾后。 [Pi Agent Loop](../minimax-code/third_party/pi-mono/packages/agent/src/agent-loop.ts)

## 2. 半个 tool call 怎样变成可执行调用

流里同时可能有文字、推理和工具参数增量。`streamAssistantResponse` 在增量到达时更新内存中的 partial message 并发出 `message_update`。收到流的最终结果后，它用完整消息替换 partial。循环在拿到这条完成的助手消息后，才从 `content` 取 `toolCall` 并开始工具执行。对 `error` 或 `aborted` 的处理在执行工具之前。因此可以先显示进度，同时避免拿半截 JSON 启动工具。 [流式归并与结束分支](../minimax-code/third_party/pi-mono/packages/agent/src/agent-loop.ts)

比如模型同一批提出两个读取请求，B 可能比 A 先结束。工具结果通过 `toolCallId` 关联原调用，事件桥也按这个 ID 组成映射。Pi 的测试还覆盖了并行完成事件可以按完成次序发出，而工具结果消息按源调用顺序保存的情形。下一次模型请求看到的是已追加到上下文的结果。配对依赖 ID，存放顺序依赖批次规则，展示次序可以反映实际进展。 [事件桥](../minimax-code/packages/agent-core/src/event-bridge/bridge.ts) · [Pi 循环测试](../minimax-code/third_party/pi-mono/packages/agent/test/agent-loop.test.ts)

## 3. 为什么有的工具结束后还要问模型一次

Pi 循环根据助手消息中的工具调用决定是否执行一个批次。执行结束后把结果追加到当前上下文，再检查下一轮准备、停止钩子和待处理输入。若该批次允许继续，通常会将已有结果发送给模型，让它选择下一步。写入工具成功返回只说明这一动作成功。修复任务还需要运行测试，再由模型归纳验证结果。显式终止的工具批次、错误、取消和停止钩子都可让循环提前退出。普通收尾还会检查 follow-up 消息。 [循环与批次终止分支](../minimax-code/third_party/pi-mono/packages/agent/src/agent-loop.ts)

运行时层还有用户追加输入的问题。比如执行测试时用户补充“保留原有测试”，应用层可通过 steering 意图尝试把消息送入当前 Turn。Pi 会在下一次模型响应前注入待处理消息。产品层还要处理 Turn 刚结束的竞争条件，针对符合条件且未消费的用户 steering 走重入队路径。源码中的 `idempotencyKey` 和来源字段适合用来追踪一次输入的身份，是否已消费还要看送达与提交边界。 [即时发送与 steering](../minimax-code/packages/local-runtime-v2/src/application/conversation/direct-send-delivery.ts) · [Steering 重入队测试](../minimax-code/packages/local-runtime-v2/src/service/turn-system/execution/steering/steering-requeue.test.ts)

## 4. 取消、重试和提交要分哪个边界

以下用失败点来组织面试答案。恢复方案里的读回核对和跨系统对账属于系统设计思路，MiniMax Code 的可观察行为按源码和测试定位。

| 失败点 | 已知事实 | 恢复时先确认什么 |
| --- | --- | --- |
| 模型流在参数只收到一半时中断 | partial 可以已经出现在界面，普通路径还没有进入该批工具执行 | 确认失败终态和工具是否已获准执行，再决定能否按请求重试预算重试。 |
| 写文件工具已返回，随后模型连接断开 | 文件副作用可能已生效，模型总结还没生成 | 先核对已提交工具记录与工作区内容，保留已完成的写入，再从验证或总结继续。 |
| 用户点停止时前一个 Turn 刚释放 | 旧 Turn 的请求可能晚到 | 用请求中的 Turn ID 校验运行所有权，避免停掉后续任务。 |
| UI 已经显示文字，进程退出 | 实时展示和历史提交的位置不同 | 恢复时查已提交历史和终态，允许只恢复到最近可确认的边界。 |

`TurnExecutionService.abort` 检查停止请求的目标，测试覆盖了对较旧 Turn 的停止和新旧 Turn 竞争。Pi 的 `AbortSignal` 传入模型调用与工具执行。历史侧的 `AgentHostCommittedHistoryWriter` 处理 canonical history 的提交，返回提交后的修订和消息。看源码时，把「接受停止」「传递取消」「历史已提交」分别定位，讨论时就能说明哪些信息在崩溃后可验证。 [取消受理与测试](../minimax-code/packages/local-runtime-v2/src/service/turn-system/execution/turn-execution.service.test.ts) · [Pi 循环](../minimax-code/third_party/pi-mono/packages/agent/src/agent-loop.ts) · [历史提交](../minimax-code/packages/harness/src/agent-host/history/committed-history-writer.ts)

## Codex 对读：相同的循环放在哪一层

| 对读点 | MiniMax Code | Codex 固定提交 |
| --- | --- | --- |
| 从哪里读一个产品 Turn？ | Turn 服务负责受理和控制，harness 配合 Pi Agent 运行循环。 [Turn 执行服务](../minimax-code/packages/local-runtime-v2/src/service/turn-system/execution/turn-execution.service.ts) · [Pi 循环](../minimax-code/third_party/pi-mono/packages/agent/src/agent-loop.ts) | Rust core 的 `run_turn` 是读采样、推进 Turn 与停止条件的入口。 [`session/turn.rs`](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/core/src/session/turn.rs) |
| 工具执行怎么往下追？ | 循环通过工具批次调度和执行钩子拿到结果，事件桥用 ID 关联已有调用。 [Pi 循环](../minimax-code/third_party/pi-mono/packages/agent/src/agent-loop.ts) · [事件桥](../minimax-code/packages/agent-core/src/event-bridge/bridge.ts) | 从 Turn 的模型响应处理追到具体工具 handler，例如补丁处理器。 [`apply_patch.rs`](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/core/src/tools/handlers/apply_patch.rs) |
| 出现连接问题时，看哪一层的记录？ | 对照运行上下文、事件和历史提交修订。 [历史写入器](../minimax-code/packages/harness/src/agent-host/history/committed-history-writer.ts) | 对照 core 的流式 Turn 与 rollout 写入，顺着记录器定位会话回放边界。 [Rollout Recorder](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/rollout/src/recorder.rs) |

共同点是运行时持有工具执行权，把工具结果送回模型，再按状态决定继续还是结束。实现上，MiniMax 的阅读路径跨越本地应用层、TypeScript harness 与 Pi，Codex 可从 Rust core 的 `run_turn` 和工具处理器直接追入。 [OpenAI Agent Loop 工程文章](https://openai.com/index/unrolling-the-codex-agent-loop/)

## 面试递进：从调用配对问到防止重复执行

1. **什么是一轮？** 我会先约定术语。用户提交一次任务进入一个产品 Turn，期间可以发生多次模型推理和工具批次。以 `clamp` 为例，首次失败、修复和再次验证可以都发生在一个产品 Turn 内。
2. **并行工具结果按什么配对？** 用原调用的稳定 `toolCallId`。如果 A、B 先后发起而 B 先完成，UI 可以先显示 B 完成，批次写回仍按源调用规则整理。测试要同时断言调用身份、完成事件和追加的结果消息。
3. **收到不完整的写文件参数，能不能提前执行？** 先在流层组装完整响应，工具层再做参数校验与审批。增量可供展示，完整且通过校验的调用才进入执行。测试可让模拟 provider 在参数中途失败，然后断言工具执行次数为零。
4. **工具已经写成功但结果丢了，怎样做到可恢复？** 为调用保留稳定 ID 和执行状态，恢复前读回文件或核对目标系统的幂等记录。如果外部副作用和本地记录无法原子提交，要明确存在结果未知的窗口，由对账解决。测试注入故障的地方选在写成功与记录完成之间，并用文件内容或动作次数证明没有重复执行。
5. **用户补充指令时，工具正在跑怎么办？** 我会先区分追加意图和停止请求。追加输入在可控的模型调用边界消费，停止按指定 Turn 传播取消。为追加输入记录受理与消费状态，测试 Turn 恰好在注入前关闭时，用户消息能否恢复投递。
