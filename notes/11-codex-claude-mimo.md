# 11 四种 Coding Agent 对读：同一个长任务，怎样保存进度

[系列目录](../README.md) · [上一篇：Bunny 与多 Agent](./10-bunny-and-multi-agent.md) · [下一篇：评测与可观测性](./12-evaluation-and-observability.md)

源码基线沿用系列目录：MiniMax Code v0.8.5（`eccd4e0`）、Codex（`a68d001`）、MiMo Code（`044040f`）。Claude Code 的行为依据 Anthropic 的公开文档。这里把短版 `clamp` 任务拉长：先读实现和测试，中间处理大量失败日志，随后收到「保留原测试」的用户追加指令，再经历一次上下文重建和一次进程重启。验收固定为实现修复、三条测试通过、原测试文件内容一致。 [clamp 示例](../minimax-code/examples/clamp) · [Claude Code 运行机制](https://code.claude.com/docs/en/how-claude-code-works)

## 1. 入口与执行权

| 产品 | 怎样读入口和运行时 | 源码或文档 |
| --- | --- | --- |
| MiniMax Code | TUI、Headless 和 ACP 经适配层进入 `CliService`，Turn 服务受理后由 harness 和 Pi 驱动模型与工具。 | [进程内入口](../minimax-code/packages/local-runtime-v2/src/local/cli-service.ts) · [执行器组装](../minimax-code/packages/harness/src/engine/kernel/turn-executor.ts) |
| Codex | IDE 等客户端可通过 App Server 的双向 JSON-RPC 操作 thread 与 turn，Rust core 的 `run_turn` 驱动执行。 | [App Server](https://openai.com/index/unlocking-the-codex-harness/) · [`run_turn`](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/core/src/session/turn.rs) |
| Claude Code | 官方公开行为包括终端与扩展入口、工具调用、权限提示和会话管理。定位行为时记下所用版本和权限模式。 | [运行机制](https://code.claude.com/docs/en/how-claude-code-works) · [权限](https://code.claude.com/docs/en/permissions) |
| MiMo Code | 官方介绍它基于 OpenCode。固定源码可从 prompt 和 session processor 追收到输入、消费模型流和处理工具事件的位置。 | [工程文章](https://mimo.xiaomi.com/blog/mimo-code-long-horizon) · [Prompt](https://github.com/XiaomiMiMo/MiMo-Code/blob/044040f973cdcfbc0dc56ca89e68e1930e305ddc/packages/cli/src/session/prompt.ts) · [Processor](https://github.com/XiaomiMiMo/MiMo-Code/blob/044040f973cdcfbc0dc56ca89e68e1930e305ddc/packages/cli/src/session/processor.ts) |

工具侧可以用「读三个文件、找两条断言」检验边界。在 MiniMax Code 看 `tool_search` 如何披露 MCP schema，再看 `run_code` 的外层结果如何进入主上下文。Codex 这个快照也有 Tool Search 与 Code Mode，读配置及 registry 再比较启用条件。MiMo 从 tool registry 和程序化工具入口阅读有哪些工具可用。Claude Code 可根据文档观察 MCP、子 Agent、工具权限与输出在窗口里的表现。统一记录的是用途、输出、工作区影响和审批等待，名字相同的工具仍可能有不同参数。 [MiniMax MCP Disclosure](../minimax-code/packages/agent-tools/src/mcp-disclosure) · [Codex Tool Search](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/core/src/tools/handlers/tool_search.rs) · [MiMo Tool Registry](https://github.com/XiaomiMiMo/MiMo-Code/blob/044040f973cdcfbc0dc56ca89e68e1930e305ddc/packages/cli/src/tool/registry.ts) · [Claude Code 扩展方式](https://code.claude.com/docs/en/features-overview)

## 2. 压缩、重启与新会话是三道题

| 产品 | 窗口接近上限时 | 重启或另开会话时 |
| --- | --- | --- |
| MiniMax Code | 普通会话生成 checkpoint 并测量替代请求。Bunny 长期主会话另走分段重建，可按需查历史。 | 恢复从已提交历史与任务状态查起。跨会话知识走独立捕获、整合、召回路径。 [压缩](./05-context-compaction.md) · [Memory](./06-memory-and-retrieval.md) |
| Codex | 固定快照有本地压缩、远端 V2 和会话后台执行路径。比较时记下实际使用的分支。 | 从 rollout 与 thread 恢复路径检查可回放历史；memories 有独立的写入阶段。 [远端安装](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/core/src/compact_remote_v2_installation.rs) · [恢复与 fork 测试](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/core/tests/suite/compact_resume_fork.rs) · [Memories](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/memories/README.md) |
| Claude Code | 官方说明会自动压缩，可用 `/compact` 指定保留重点。 | 官方描述本地会话 JSONL 支持恢复，以及跨会话使用项目指令和 auto memory。 [运行机制](https://code.claude.com/docs/en/how-claude-code-works) · [指令与记忆](https://code.claude.com/docs/en/memory) |
| MiMo Code | 工程文章介绍 writer 并发生成结构化 checkpoint，在接近上限时重建窗口。 | 文章区分 checkpoint、项目和全局记忆、历史回查。固定快照可追 `checkpoint-context.ts` 与记忆、历史的全文索引入口。 [Long-Horizon](https://mimo.xiaomi.com/blog/mimo-code-long-horizon) · [Checkpoint Context](https://github.com/XiaomiMiMo/MiMo-Code/blob/044040f973cdcfbc0dc56ca89e68e1930e305ddc/packages/cli/src/session/checkpoint-context.ts) · [历史 FTS](https://github.com/XiaomiMiMo/MiMo-Code/blob/044040f973cdcfbc0dc56ca89e68e1930e305ddc/packages/cli/src/history/fts.sql.ts) |

具体比较可以拿这三句话定位信息来源：「第一次失败值为 0」来自过去测试结果，「下一步跑回归」属于当前任务状态，「保留原有测试」来自用户指令，可进一步成为项目约定。恢复旧会话和新开会话要分开实验。如果新会话仍知道旧任务的命令，先检查项目文件、记忆注入和可用历史，避免仅凭最终回答推断来源。

## 3. 怎么做一轮可解释的横评

1. 用同样的 Git 基线、工作区镜像、测试命令、超时和权限模式。记录客户端版本、provider、模型、推理档位、缓存是否预热，以及工具或记忆开关。
2. 在固定编号的步骤注入同样的用户纠正，记录压缩位置、重启边界、恢复后第一次触发的工具，以及最终 diff 和测试。
3. 收集验证通过率、未缓存和缓存输入、输出、辅助调用、工具往返、人工干预和墙钟时间。按成功任务成本比较，并列出各产品缺失的统计字段。
4. 同模型、同任务的对照更能说明 harness 差异。若各自使用原生模型，把结果解释为产品组合在该条件下的表现。MiniMax 报告 §6.5 提供了同一 M4 checkpoint 的八 harness 对照阅读样例，具体见下一篇。 [技术报告 §6.5](https://arxiv.org/html/2612.13801v1#S6.SS5)

## 面试递进

1. **四家都能调用工具，架构差异从哪里讲？** 我会用入口、执行所有权、上下文保留和持久化四个维度回答，给每项找一个源码入口或公开行为。
2. **异步 writer 和临界点直接摘要怎么取舍？** 提前写 checkpoint 可以摊薄临界路径压力，代价是额外请求和安装一致性。临界点摘要逻辑更集中，临界时要保证有足够输入与输出预算。
3. **哪种设计最适合 CI 或 IDE？** CI 优先可验证产物、退出状态和稳定事件；IDE 优先双向交互、审批与断线恢复。先按使用场景选一个要改善的指标，再选择对应的接口和实验。
