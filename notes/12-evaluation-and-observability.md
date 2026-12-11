# 12 评测与可观测性：如何证明省下来的成本能交付任务

[系列目录](../README.md) · [上一篇：四种 Coding Agent 对读](./11-codex-claude-mimo.md) · [下一篇：从零设计 MiniMax Code](./13-design-minimax-code.md)

本文从 MiniMax Code v0.8.5（`eccd4e0`）与 Codex（`a68d001`）找埋点和回归入口，并以 MiniMax 技术报告为阅读对象。对 `clamp` 任务，先约定验证器检查三条测试、原测试文件和允许修改的路径。模型的最终总结可以帮助解释结果，验收以实际文件和命令状态为准。 [官方示例](../minimax-code/examples/clamp) · [技术报告 §2](https://arxiv.org/html/2612.13801v1#S2)

## 1. 把单位和分母写清楚

| 维度 | 采集什么 | 怎样解释 |
| --- | --- | --- |
| Token | 未缓存输入、缓存读取和写入、输出；记录辅助调用和失败尝试 | 用模型费率分别计算金额，原始 token 另报。记录用量完整率。 |
| Attention | 人工确认次数、读写量、切换工作线、实际等待时间 | 真实人类计时和用文字量换算的注意力值应标明各自口径。 |
| Leverage | 技能构建与维护成本、每次复用节省、安装后的上下文开销 | 按实际复用次数和长期成本评价，区分真实使用量和假设的复用率。 |
| 质量与延迟 | 验证通过率、失败原因、P50/P95、超时率 | 在计划阶段明确验收和统计窗口；完成者延迟需和超时率一起读。 |

总成本除以验证成功数，分子包含已知的失败尝试和辅助调用，并报告缺失比例。成功数为零时把每成功任务成本标为不可计算，再单独看资源消耗。技术报告对注意力使用换算估计，复用层还包含目录持有成本分析。 [技术报告 §2](https://arxiv.org/html/2612.13801v1#S2) · [报告局限](https://arxiv.org/html/2612.13801v1#S8.SS2)

这个离线例子能检查计算口径。标价和数值都是合成数据，三个任务均有完整用量。

```python
baseline = [(True, 4.0), (True, 5.0), (False, 1.0)]
candidate = [(True, 3.0), (False, 2.0), (False, 1.0)]

for label, runs in [("baseline", baseline), ("candidate", candidate)]:
    accepted = sum(success for success, _ in runs)
    total_cost = sum(cost for _, cost in runs)
    print(label, accepted / len(runs), total_cost / accepted if accepted else None)
```

基线通过率为 2/3，每成功任务成本为 5。候选总成本从 10 降至 6，通过率降至 1/3，每成功任务成本反而为 6。这个差别容易在只看单次请求 token 或排除失败后被漏掉。

## 2. 怎样读 MiniMax 报告的 57.1%

报告 §6.5 同一 M4 checkpoint 覆盖八个 harness 与 230 个任务。与 Claude Code 的该次对照中，MiniMax Code 的原始候选 token 少 57.1%，按报告权重换算少 55.1%。原始口径来自 M4 网关并计入缓存读取，报告的权重和实际采购价格应分别记录。判断实验覆盖范围时，检查附录 D.2 的模型与计量边界，并看超时、未完成或辅助模型如何进入统计。该对照给出了分数与区间，论文 §8.2 说明其未预先登记正式非劣效界值。 [对照实验 §6.5](https://arxiv.org/html/2612.13801v1#S6.SS5) · [附录 D.2](https://arxiv.org/html/2612.13801v1#Sx1.SS4.SSS2) · [报告局限](https://arxiv.org/html/2612.13801v1#S8.SS2)

如果要验证自己的压缩策略，先确定允许损失上限，如通过率最多下降 2 个百分点，再固定同一任务集合与验证器做成对消融。重复运行时用任务作为分组单位，保留两组同一任务的结果，按任务重采样构造质量差与成本差区间。质量差的下界达到预先约定的要求后，再核对成本与延迟。任务量小的离线样例适合检查计算和埋点。

## 3. 从日志还原一轮执行

- **关联键。** 设计 trace 的任务层、Turn 层、逻辑请求和实际尝试。工具调用另带自己的调用标识。请求、审批、执行、模型重试、压缩都能通过这些标识回连。聚合指标使用有界的标签，比如入口、provider 和结果类别，会话与调用 ID 更适合日志或 trace。 [LLM 重试与请求身份](../minimax-code/packages/agent-core/src/pi-turn-runner/llm-retry.ts) · [OpenTelemetry Signals](https://opentelemetry.io/docs/concepts/signals/)
- **压缩观测。** `CompactionMetrics` 记录 outcome、duration、节省比例、provider token 和使用量不完整次数。把压缩生成、安装完成、下一个请求通过与任务验收分别记录，才能定位是摘要失败、替换失败还是后续回答质量下降。 [MiniMax 压缩指标](../minimax-code/packages/harness/src/engine/kernel/compaction-metrics.ts)
- **输出边界。** Headless 可输出版本化事件，但实时事件与最后补读的历史各有用途。原始 prompt、凭据和文件正文在默认观测中应做最少采集。读取安全运行指标先核对字段、脱敏和样本访问控制。 [Headless 事件测试](../minimax-code/packages/tui/test/unit/headless-runner.test.ts) · [诊断脱敏](../minimax-code/packages/local-runtime/src/observability/redaction.ts)

Codex 可从开源的 `otel` 目录读指标客户端，也能从 App Server 的 Turn cost worker 看应用边界如何发布成本。比较两个项目时检查费用来自 provider usage 还是本地估算，并确认一次逻辑请求的失败尝试是否出现。 [Codex OTEL](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/otel/README.md) · [Codex Turn Cost Worker](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/app-server/src/turn_cost_worker.rs)

## 4. 先做离线回归，再做真实模型对照

| 注入情形 | 要验证的状态 | 阅读现有用例 |
| --- | --- | --- |
| 工具参数尚未收齐时断流 | partial 撤回、合法重试次数、写入动作次数 | [MiniMax LLM 重试测试](../minimax-code/packages/agent-core/test/unit/pi-turn-runner/llm-retry.test.ts) |
| 摘要生成成功，但替代请求超限 | 有界回退或失败，历史保留在可恢复边界 | [MiniMax 压缩算法测试](../minimax-code/packages/harness/src/compaction/algorithm/compact-context.test.ts) |
| 压缩后重新打开会话 | 检查重建上下文与关键状态，再执行验收命令 | [Codex 压缩与恢复测试](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/core/tests/suite/compact_resume_fork.rs) |

mock provider 用固定事件序列隔离时钟和网络；轨迹回放检查事件投影与状态收敛；真实模型对照考察能力、成本和延迟。三类证据可以逐层回答故障是否可重复、执行是否正确、策略是否有收益。

## 面试递进

1. **怎么证明 Agent 完成了？** 用验收器检查结果。对 `clamp` 固定测试和允许修改路径，报告通过、失败、超时以及是否有人介入。
2. **方案省了 20% token，要看什么再决定上线？** 检查质量差区间、预设阈值、每成功任务成本和 P95。把缓存读写、重试和后台模型花费计入。
3. **为什么 P95 好看，用户还是觉得卡？** 先核对只统计完成者导致的偏差，再拆排队、首 token、审批、工具与后续重试，找实际等待发生在哪个边界。
