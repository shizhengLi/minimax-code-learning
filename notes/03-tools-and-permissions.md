# 03 工具、MCP 与执行边界：模型提出调用后，谁决定执行

[系列目录](../README.md) · [上一篇：一次 Turn 怎样跑完](./02-agent-loop.md) · [下一篇：模型适配与流式恢复](./04-model-providers.md)

本文对读 MiniMax Code v0.8.5（`eccd4e0`）与 Codex（`a68d001`）。继续用修复 `clamp` 的任务。从模型提出「读取实现」「修改文件」「运行测试」出发，分别追踪工具定义来自哪里、参数如何进入执行器、谁批准执行，以及批准后谁限制命令的能力。

## 1. 工具目录决定模型看到什么

工具定义至少要告诉模型调用名、用途和参数形状。运行时组装目录时还要考虑工作区配置、调用模式、插件和 MCP 可用性。MCP 的 `tools/list` 和 `tools/call` 定义了客户端如何发现与调用服务端工具。MiniMax Code 的 `tool_search` 则是 harness 给模型的搜索工具，用来在较大的目录中按需披露工具。对读时顺着 `createToolSearchTool` 看目录如何搜索，再从 `mcp_invoke` 看引用怎样解析到目标工具。 [MCP Tools 规范](https://modelcontextprotocol.io/specification/2026-07-28/server/tools) · [搜索工具](../minimax-code/packages/agent-tools/src/mcp-disclosure/tool-search.ts) · [调用入口](../minimax-code/packages/agent-tools/src/mcp-disclosure/mcp-invoke.ts)

搜索结果能让模型知道「有什么工具」，执行时仍要做参数处理、权限判断和宿主调用。比如某个 MCP 服务能读数据也能提交变更，模型找到后者的定义只获得了发起请求的信息。执行层还应判断用户是否授权了这一资源和动作，远端 MCP 服务也在自己的认证与授权边界内执行。 [MCP 运行时](../minimax-code/packages/agent-modules/mcp/src/runtime) · [Tool Call 权限门](../minimax-code/packages/harness/src/agent-host/runner/policy/local-turn-permission-gate.ts)

## 2. 从完整参数读到批准、拒绝和取消

上一章看到 Pi 在获得完整的助手消息后提取 tool call。在执行前，工具钩子能处理参数和权限。跟 MiniMax Code 的 `LocalTurnPermissionGate.beforeToolCall`，会看到它构造权限请求，调用注入的决策源，并处理审批。如果 PreToolUse Hook 改写了输入，门里有重新评估策略的路径。这样一份批准对应的是即将执行的参数和信任配置。 [Pi 工具批次](../minimax-code/third_party/pi-mono/packages/agent/src/agent-loop.ts) · [权限门与 Hook 重检](../minimax-code/packages/harness/src/agent-host/runner/policy/local-turn-permission-gate.ts) · [权限规则](../minimax-code/packages/local-runtime/src/permissions/rules.ts)

若策略要求询问，`LocalPermissionApprovalService.begin` 建立带 `requestId` 的 pending 记录。可合并的同类请求能够共享一条审批记录，各自挂等待者。`reply` 用 `claim` 将记录从 pending 切换到 settling，迟到或重复回复进入 `skipped`。如果一个等待者已取消，审批服务还需要移除等待者，并按记录状态处理后续回复。这和「用户点了允许，前端按钮变灰」是两个层次。 [审批服务](../minimax-code/packages/local-runtime-v2/src/service/permission/approval.service.ts)

Headless 的参数解析会拒绝交互式 `--permission ask`。终端 UI 和 ACP 可以把请求显示给用户。面试时遇到「无人值守 CI 能不能直接批准」的问题，先说如何按入口表达权限配置，再说运行时如何执行同一套约束。 [Headless 参数校验](../minimax-code/packages/tui/src/headless/invocation.ts) · [ACP Agent](../minimax-code/packages/tui/src/acp/agent.ts)

## 3. 应用审批、文件约束和 OS 沙箱分别管什么

| 层 | 负责的问题 | `clamp` 场景 |
| --- | --- | --- |
| 工具 schema 与参数处理 | 请求能否解释为一个确定的工具动作 | 编辑目标文件、命令和工作目录必须能被执行器解释 |
| 应用权限和审批 | 这个用户在这个会话中是否允许该工具动作 | 允许读和运行测试，写入时根据配置判断或询问 |
| 工具自身约束与 OS 沙箱 | 实际执行进程可以影响哪些路径、网络和子进程 | 授权运行 `node --test` 后，由执行环境约束其可访问范围 |
| MCP 服务端授权 | 外部服务接受哪些身份和操作 | MCP 读取或更新远端数据时，服务端仍需校验对应权限 |

用 shell 工具跑测试会执行项目中的测试代码，所以检查命令字符串只覆盖一部分风险，产物与进程的能力还要由执行环境限制。MiniMax Code 仓库包含实际使用的 sandbox fork 与平台辅助程序，具体策略以启动配置和操作系统为准。 [Sandbox Runtime](../minimax-code/third_party/sandbox-runtime/README.md) · [运行时权限 checker](../minimax-code/packages/local-runtime/src/permissions/checkers.ts)

PTC 把多个子调用放进一个模型生成的程序。读 `createPtcToolBridge` 时，把 QuickJS 的执行环境和子工具的宿主能力分开跟。JS 程序经 bridge 调工具，权限门还保留 PTC 子调用的审批标识和结果统计。由此可以问一个比「PTC 能省多少 token」更基础的问题：当程序包住多次读写时，执行策略在什么边界对每个动作生效？ [PTC 子调用桥](../minimax-code/packages/harness/src/agent-host/execution/ptc/child/tool-bridge.ts) · [权限门](../minimax-code/packages/harness/src/agent-host/runner/policy/local-turn-permission-gate.ts)

## 4. 用测试定位执行边界

读 [本地权限回归测试](../minimax-code/packages/local-runtime/test/unit/local-permission-facade.test.ts) 的权限存储损坏用例，可以看到坏配置不会被静默解释成允许。读 [ACP 测试](../minimax-code/packages/tui/test/unit/acp-agent.test.ts) 中切换运行时时的审批转发用例，关注待决请求属于哪一个 runtime。读 [Pi 循环测试](../minimax-code/third_party/pi-mono/packages/agent/test/agent-loop.test.ts) 中 before-tool admission 的用例，定位执行开始事件在决策通过之后才出现的断言。

面试里可以补一个确定性的测试设计：在临时目录用假的执行器计数，提交编辑 `clamp.mjs` 的请求，分别给它拒绝、允许和批准前取消三种结果。断言第一次和第三次没有写入，第二次只执行一次。再为同一审批发送迟到回复，核对它不会让已撤销的工作重新开始。测试点是权限和副作用的边界。

## Codex 对读与面试递进

| 要追的责任 | MiniMax Code | Codex |
| --- | --- | --- |
| 给模型发现工具 | `tool_search` 和 MCP 目录投影。 [MCP Disclosure](../minimax-code/packages/agent-tools/src/mcp-disclosure) | 从 Rust 的搜索 handler 跟进 tool registry、搜索结果和 Code Mode 分支。 [Tool Search](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/core/src/tools/handlers/tool_search.rs) |
| 运行命令时限制实际能力 | 本地权限门、审批服务和宿主沙箱共同负责。 [权限门](../minimax-code/packages/harness/src/agent-host/runner/policy/local-turn-permission-gate.ts) | `unified_exec` 有沙箱偏好、权限和可信工作目录的接入点。 [Unified Exec](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/core/src/tools/runtimes/unified_exec.rs) |

1. **模型已经发出工具调用，下一步是什么？** 我会先确认收齐参数，再做参数语义校验和策略判断。需要用户批准时等待审批结果，执行器拿到的仍是带工作区和能力限制的请求。
2. **如果 Hook 改了工作目录，之前的批准还适用吗？** 要以实际执行参数重新评估，支持审批的系统还要绑定目标和权限范围。测试覆盖输入改写后的二次判断。
3. **允许执行测试就足够安全吗？** 应用批准描述意图。测试代码实际运行后，可以进一步调用库、写文件或启动子进程，因此还要说明沙箱实施的限制，以及失败如何显示。
4. **审批和取消并发，如何保证结果一致？** 用稳定的请求 ID 和一次状态转换决定谁结算。执行前仍检查 Turn 是否有效；如果执行已经开始，取消只能尽力停止后续工作，已有副作用要读回核对。
