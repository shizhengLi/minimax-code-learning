# 06 Memory 怎样构建：从会话经历到可召回的知识

[系列目录](../README.md) · [上一篇：上下文压缩](./05-context-compaction.md) · [下一篇：如何少用 token](./07-token-efficiency.md)

本文基于 MiniMax Code v0.8.5（`eccd4e0`）和 Codex（`a68d001`）。在 `clamp` 任务中，测试第一次失败属于历史事实，「接下来重新跑测试」属于当前任务状态，「本项目用 `node --test`，修复时保留原测试」可能成为跨会话知识。是否持久保留，取决于来源、作用域和今后的复用价值。

## 1. 四类状态回答四个问题

| 状态 | 它回答什么 | 例子 |
| --- | --- | --- |
| 会话历史 | 当时实际发生了什么？ | 工具返回的断言与退出状态 |
| 上下文 checkpoint | 当前任务怎样接着做？ | 已修改实现，等待重新运行测试 |
| Memory V2 | 后续任务有哪些知识值得加载？ | 项目的验证命令和稳定约定 |
| Bunny 工作状态账本 | 当前协调工作必须保留哪些约束和待确认事项？ | 用户纠正、显式约束、未决问题 |

这四类状态的保留周期、更新权和读取入口不同。比如压缩之后，当前模型可能只看到日志摘要；要确认原始命令结果，就追资料来源。跨会话记忆被删除后，还要单独理解对话历史的保留策略。 [普通压缩](../minimax-code/packages/harness/src/compaction/algorithm/compact-context.ts) · [Memory V2](../minimax-code/packages/local-runtime-v2/src/service/memory-system) · [工作状态账本](../minimax-code/packages/local-runtime-v2/src/service/working-state)

## 2. 跟一条知识从捕获到发布

1. **唤醒。** `observeTurnStart` 过滤非普通输入，按 Session 和 Turn 去重，核对根会话后唤醒 reconciler。它单独记录用户本人撰写的根输入，源码还区分由 Agent、定时任务或后台任务造成的唤醒。这解释了为什么「出现一个 Turn」和「产生一条值得写入摘要的用户知识」之间还有判断。 [Turn Observer](../minimax-code/packages/local-runtime-v2/src/service/memory-system/adapters/turn-observer.ts)
2. **捕获。** Capture 服务解析可写作用域，准备会话材料和已存在状态，处理脱敏、遗忘规则及输入预算，再生成文档。模型调用结束后才进入作用域写入协调，还会检查提交上下文是否已过期。读测试日志时，保留能支持结论的证据和最少必要内容。 [Capture Service](../minimax-code/packages/local-runtime-v2/src/service/memory-system/orchestration/capture-service.ts) · [脱敏实现](../minimax-code/packages/local-runtime-v2/src/service/memory-system/secret-redactor.ts)
3. **整合与发布。** Consolidation 有候选选择上限和输入预算，使用冻结的一轮输入生成产物，保存 checkpoint 并写入发布状态。DB 中的会话记忆状态、已发布的 `MEMORY.md` 和 `memory_summary.md` 提供不同读取入口。文件发布与数据库元数据之间出现不一致时，读 reconciler 的补物化路径。 [Consolidation Service](../minimax-code/packages/local-runtime-v2/src/service/memory-system/orchestration/consolidation-service.ts) · [Reconciler](../minimax-code/packages/local-runtime-v2/src/service/memory-system/orchestration/reconciler.ts)
4. **注入与回查。** `loadSummaryForNewTurn` 检查 scope、召回开关和已发布摘要版本。按需回查走 `search` 和 `read`。这个版本的文件搜索先规范化查询和文档行，再做不区分大小写的子串匹配，限制命中数与输出大小。用 `clamp` 的具体命令或文件名查找时，这样的实现容易预测。 [Recall Service](../minimax-code/packages/local-runtime-v2/src/service/memory-system/orchestration/recall-service.ts) · [文件搜索](../minimax-code/packages/local-runtime-v2/src/service/memory-system/orchestration/memory-files.ts)

## 3. 遗忘要和异步写入一起设计

假设旧会话记了错误的测试命令。用户删除它时，一个整合任务可能已读取旧文档，尚未发布。MiniMax 的治理服务提供 `forgetContent`、`forgetSession` 和 `resetScope` 等入口。内容遗忘可更新规则、编辑索引和摘要，并进入重建流程。跟源码时同时看作用域写入协调、`resetEpoch` 校验，以及 capture 的过期提交判断。 [治理服务](../minimax-code/packages/local-runtime-v2/src/service/memory-system/orchestration/governance-service.ts) · [作用域写入协调](../minimax-code/packages/local-runtime-v2/src/service/memory-system/policies/scope-mutation.ts) · [状态仓储](../minimax-code/packages/local-runtime-v2/src/service/memory-system/adapters/state-repository.ts)

可以用一个确定性的故障测试检验设计。先记录合成规则 `run legacy-check`，在整合草稿生成后暂停，提交删除请求并推进当前版本，再允许旧任务继续。检查最终摘要、搜索目录和新 Turn 的注入内容。再让两个项目分别保存同名命令，验证搜索只使用请求对应的作用域。指标可用正确命中、陈旧命中、跨作用域误召回和每轮注入 token 数。

## Codex 对读与面试递进

Codex 的 `memories/write` 可以沿 phase 1 读会话信息提炼，再沿 phase 2 读整合，召回侧从 core 的 memory context 查注入位置。MiniMax 的阅读路径是 Capture、Consolidation、Recall 与 Governance。对读两边时找候选输入从哪里来、什么条件使产物可发布、下一轮读取哪些文件。 [Codex Memories](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/memories/README.md) · [Phase 1](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/memories/write/src/phase1.rs) · [Phase 2](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/memories/write/src/phase2.rs) · [Codex 注入](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/core/src/context/memory.rs)

1. **Memory 和记住整段对话有什么关系？** 对话是可核对的证据，Memory 是面向后续任务的提炼。我会把来源、作用域和更新时间保留在文档或元数据里。
2. **为什么先用简单词法搜索？** 文件名、命令和错误码有精确标识，词法匹配容易解释。规模或同义表达成为瓶颈后，可比较 FTS 和向量候选，并用同一批查询测相关性与时延。
3. **怎么防止错误记忆长期传播？** 给特定项目的记忆带作用域，用来源验证冲突，支持纠正和失效。后台任务提交时验证输入版本，避免旧草稿盖过删除。
4. **如何证明 Memory 值得加？** 固定跨会话任务，比较有无召回时的通过率、重复探索次数和额外 token。单独测过时规则与作用域错误，避免只看搜索命中。
