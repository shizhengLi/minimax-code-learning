# 01 从入口看架构：一次 mcode 请求由谁负责

[系列目录](../README.md) · [下一篇：一次 Turn 怎样跑完](./02-agent-loop.md)

本文基于 MiniMax Code v0.8.5（`eccd4e0`）和 Codex（`a68d001`）。贯穿案例是修复仓库自带的 `clamp` 函数。先弄清输入如何进入运行时，以及为什么终端、CI 和 IDE 可以共用同一套执行逻辑。下一篇沿着已经受理的 Turn 追到模型与工具。

## 从一个可以复现的任务开始

在学习仓库根目录执行以下命令。先复制示例，后续修改只发生在临时目录。

```sh
clamp_demo="$(mktemp -d)"
cp minimax-code/examples/clamp/*.mjs "$clamp_demo/"
(cd "$clamp_demo" && node --test)
```

本地 Node.js 24.16.0 验证结果为 1 个通过、2 个失败。范围内输入 `5` 和超出上界的 `14` 都返回 `0`。上游录制的 TUI 演示使用 MiniMax-M3，完成了读取、复现、修复和再次运行测试。装好并配置 `mcode` 后，可以在临时目录里用 Headless 入口观察同一任务。下面的 Headless 命令用于阅读时复现，本文实测的是本地测试夹具。 [示例文件](../minimax-code/examples/clamp) · [官方演示记录](../minimax-code/docs/demo.md)

```sh
(
  cd "$clamp_demo" &&
  mcode exec --output-format stream-json \
    '阅读 clamp.mjs 和测试，先运行 node --test 复现失败，只修改 clamp.mjs，然后重新运行测试。'
)
```

读输出时先找会话标识、工具条目和终态。模型最后说“测试通过”属于对执行结果的总结。验证修复要看测试退出状态以及实际修改的文件。 [Headless 公开事件类型](../minimax-code/packages/code-sdk/src/types.ts)

## 第一层：三个入口怎样接入同一个运行时

`runTuiCli` 按命令进入对应的启动函数。三个入口分别组织交互，运行时接线集中在 `createTuiRuntime`。看源码时，找到 `lifecycle.ts` 创建 `TuiRuntimeAdapter(host.cliService, ...)` 的位置，再往里追 `CliService`。 [CLI 入口](../minimax-code/packages/tui/src/cli/main.ts) · [运行时接线](../minimax-code/packages/tui/src/runtime/lifecycle.ts)

| 入口 | 入口负责的事 | 读源码时找什么 |
| --- | --- | --- |
| `mcode` | 终端交互、会话选择、进度展示 | 启动器何时创建 runtime，终端怎样拿到适配器。 [TUI Launcher](../minimax-code/packages/tui/src/tui/launcher.ts) |
| `mcode exec` | 解析单次执行参数，输出文本或结构化事件，处理退出 | `runTuiExecCommand` 创建运行时后怎样进入 runner，runner 怎样选择或恢复 Session。 [Exec 命令](../minimax-code/packages/tui/src/cli/run-exec-command.ts) · [Headless Runner](../minimax-code/packages/tui/src/headless/runner.ts) |
| `mcode acp` | 把 IDE 客户端的会话和交互映射到本地 runtime | 追踪 ACP 会话如何物化为 runtime Session，以及 runtime 进度怎样变成 IDE 更新。 [ACP 命令](../minimax-code/packages/tui/src/cli/run-acp-command.ts) · [ACP Agent](../minimax-code/packages/tui/src/acp/agent.ts) |

共享的是运行时实现、契约和会话存储。三种命令各自启动时遵循各自的进程生命周期。比如 Headless 参数解析会拒绝交互式的 `--permission ask`，而 TUI 和 ACP 有界面承接审批。这个差异应在入口被表达，执行能力和审批仍由运行时管理。 [官方 README](../minimax-code/README_ZH.md) · [Headless 参数校验](../minimax-code/packages/tui/src/headless/invocation.ts)

## 第二层：找到业务入口与状态所有者

从 `TuiRuntimeAdapter.sendMessage` 沿着 `conversationAccess` 读到 `CliService.sendMessage`。这里将本地客户端请求交给 conversation 应用层。应用层做发送前校验与准备，在队列、即时提交和 steering 等入口之间选择。以即时提交为例，`DirectSendDelivery` 调用 Turn 服务，并协调会话激活和输出流。 [适配器](../minimax-code/packages/tui/src/runtime/adapter.ts) · [Conversation Access](../minimax-code/packages/tui/src/runtime/adapters/conversation-access.ts) · [CliService](../minimax-code/packages/local-runtime-v2/src/local/cli-service.ts) · [Conversation Application](../minimax-code/packages/local-runtime-v2/src/application/conversation/conversation-application.ts) · [即时发送](../minimax-code/packages/local-runtime-v2/src/application/conversation/direct-send-delivery.ts)

理解入口之外，还要分清三种状态。

| 问题 | 状态属于哪里 |
| --- | --- |
| 退出过后还能打开刚才的对话吗？ | Session 是可查询的会话身份及其关联历史，客户端可按 ID 查找会话。 |
| Ctrl+C 应该停止哪次工作？ | 产品 Turn 有自己的运行身份，由执行服务受理并注册给控制器。指定旧 Turn 的停止请求需要经过身份检查。 |
| 模型下一次请求怎样知道测试失败了？ | harness 把工具结果放进当前运行上下文，并通过历史写入路径维护已提交记录。 |

读代码时找三个断点位置，即客户端送入请求的 `CliService.sendMessage`、运行时受理的 `submitTurn`、历史写入的 `AgentHostCommittedHistoryWriter`。在第一个位置观察 Session 标识，在第二个位置观察 Turn 身份和受理结果，在第三个位置观察已提交修订与消息。这样能区分「请求送达」「已经开始」「有可恢复结果」三个状态。 [Turn 执行服务](../minimax-code/packages/local-runtime-v2/src/service/turn-system/execution/turn-execution.service.ts) · [历史写入器](../minimax-code/packages/harness/src/agent-host/history/committed-history-writer.ts)

## 第三层：客户端为什么需要事件投影

同一次模型输出，在 TUI 可以是逐步刷新的文本，在 ACP 可以是 IDE 的会话更新，在 Headless 则可以是逐行 JSON。以 CI 为例，脚本能消费版本化的 `item.updated` 和终态事件，运行时内部可以调整工具分块或处理顺序。订阅流的消费者与执行状态各有生命周期，Headless Runner 甚至会从保存的历史补齐实时流未涵盖的回复。 [Exec 事件类型](../minimax-code/packages/code-sdk/src/types.ts) · [Headless Runner 测试](../minimax-code/packages/tui/test/unit/headless-runner.test.ts)

可以用两处测试验证架构边界。Headless Runner 测试覆盖版本化事件以及单一终态结果，也覆盖补读多页历史。ACP Agent 测试覆盖新建 ACP 会话后延迟到首个 prompt 才创建 runtime Session。前者验证输出契约，后者验证客户端身份与持久会话的生命周期。 [Headless 测试](../minimax-code/packages/tui/test/unit/headless-runner.test.ts) · [ACP 测试](../minimax-code/packages/tui/test/unit/acp-agent.test.ts)

## Codex 对读：从进程内入口到 App Server

| 同一个问题 | MiniMax Code | Codex 开源运行时 |
| --- | --- | --- |
| 客户端命令在哪翻译成运行时操作？ | TUI 系列适配器通过进程内 `CliService` 进入本地应用层。 [CliService](../minimax-code/packages/local-runtime-v2/src/local/cli-service.ts) | IDE 等 App Server 客户端使用双向 JSON-RPC，消息处理器将协议请求交给相应处理器。 [消息处理器](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/app-server/src/message_processor.rs) |
| 会话和执行属于谁？ | Session 和 Turn 服务管理应用状态，harness 获得已受理的执行输入。 [Turn 执行服务](../minimax-code/packages/local-runtime-v2/src/service/turn-system/execution/turn-execution.service.ts) | `ThreadManager` 管理 core thread，core 承担 Agent 循环和会话状态。 [ThreadManager](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/core/src/thread_manager.rs) |
| 界面怎样接收进展和处理审批？ | Headless、TUI、ACP 各按适配层契约处理，ACP 可以转发需要用户交互的请求。 [ACP Agent](../minimax-code/packages/tui/src/acp/agent.ts) | App Server 发通知同步进度，也可向客户端发起请求并等待审批回复。 [App Server 工程文章](https://openai.com/index/unlocking-the-codex-harness/) |

面试里可以说，进程内调用有较短的集成路径，适合先做本地 CLI。独立客户端协议适合 IDE 重连、异步审批和多客户端演进，同时引入协议兼容、订阅生命周期与连接管理。先确认题目要求支持哪些入口，再选边界。

## 面试递进：从入口定位到断线恢复

1. **一次 `mcode exec` 输入经过哪些模块？** 我会从 CLI 命令分流讲起，Headless 准备会话并经 runtime adapter 调用 `CliService`，应用层准备请求，Turn 服务受理，harness 执行，Headless 再把输出投影成 JSON 或文本。
2. **为什么不能让 TUI 拿模型原始事件直接记录会话？** 同一次执行的界面展示、内部进度和持久历史有各自的消费场景。工具结果能乱序完成，运行时仍需保持身份配对；界面刷新也无需等到全部历史提交。应该明确内部事件怎样投影，以及失败和终态如何呈现。
3. **如果做团队版，IDE 断开时正在写文件，重连该怎么恢复？** 我会用 Session 与 Turn ID 查询当前状态，以已提交事件的游标补历史，再订阅增量。涉及副作用的调用保留独立身份。重连由查询和重订阅完成，如果必须重试动作，先核对执行记录或文件状态。这个方案需要为持久事件定义顺序和去重边界。
4. **第一版一定要用队列和长驻服务吗？** 对一个本地仓库、一个活跃 Turn，我会先交付进程内接口、可恢复历史和确定的取消语义。需要跨进程复用、客户端重连或同时承载更多任务时，再设计长期运行的服务和任务队列。
