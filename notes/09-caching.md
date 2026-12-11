# 09 缓存穿透、击穿与一致性：从前缀复用到团队版读缓存

[系列目录](../README.md) · [上一篇：SQLite 与索引](./08-storage-and-indexes.md) · [下一篇：Bunny 与多 Agent](./10-bunny-and-multi-agent.md)

本文从 MiniMax Code v0.8.5（`eccd4e0`）和 Codex（`a68d001`）能核对的模型前缀复用出发，再用一个团队版会话详情 API 做系统设计练习。Redis、负缓存、请求合并和失效策略属于该练习的设计选择。

## 1. 两种缓存分别省了什么

| 问题 | 模型前缀缓存 | 会话详情缓存 |
| --- | --- | --- |
| 复用的是什么 | provider 对重复前缀的处理 | 数据库查询得到的业务视图 |
| 由谁管理 | provider，harness 可以组织请求形状 | 团队版服务决定 key、TTL 和失效 |
| miss 后做什么 | provider 处理未命中的输入前缀 | 服务回源读数据库或其他存储 |
| 怎样算命中 | 观察缓存读 token 占比及费用 | 观察请求命中率、回源率、P95 与数据新鲜度 |

MiniMax 的 `FrozenTurnPrefixes` 展示了 Bunny 怎样复用提示和工具目录，TUI 有会话级缓存用量统计。Codex 可从固定提交的 Responses 请求模型和 Turn 组装路径，找到与请求前缀组织有关的边界，再核对服务端缓存规则。一处很早的前缀变化可能让后续部分无法复用。应用缓存的 TTL、负缓存和单飞回源则由服务自己定义。 [MiniMax 前缀冻结](../minimax-code/packages/harness/src/agent-host/execution/turn-state-layer/prefix-freeze.ts) · [MiniMax 缓存统计](../minimax-code/packages/tui/src/application/session-cache-metrics.ts) · [Codex Responses](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/codex-api/src/endpoint/responses.rs) · [OpenAI 缓存规则](https://developers.openai.com/api/docs/guides/prompt-caching)

## 2. 给会话详情加 cache-aside

假设团队版有读取会话详情的接口。定义 key 时要包括租户和会话 ID，若响应与用户权限有关，还要按授权视图区分或在每次命中后做独立权限校验。请求先查缓存，未命中则查询数据库，把可信结果写回有 TTL 的缓存。数据库仍是状态的提交边界。存在、不存在、无权限和后端失败要以能区分的内部状态处理，防止把一次超时变成“此会话不存在”的缓存结论。 [AWS 缓存实践](https://aws.amazon.com/builders-library/caching-challenges-and-strategies/)

| 面试题 | 怎么回源 | 首选措施与代价 |
| --- | --- | --- |
| 穿透 | 请求不存在的 ID，缓存和数据库都找不到 | 做格式和权限检查，对确认的不存在结果用短 TTL 负缓存；随机 ID 很多时注意负缓存污染和限流 |
| 击穿 | 单个热点 key 到期，同一时刻有大量请求重建它 | 对同 key 合并回源，给等待者超时和失败出口；若允许稍旧数据，可后台刷新 |
| 雪崩 | 多个 key 同批到期，或整个缓存不可用 | 过期抖动适用于集中到期，缓存故障还需要回源限流、隔离与降级 |

Bloom filter 适合成员集合较大且可维护的场景。它会把一部分不存在的 ID 判成「可能存在」，这类请求仍需查库。正常维护的过滤器对已加入条目不会给出假阴性；如果数据库刚创建会话，过滤器还没更新，系统却可能错误地提前拒绝，所以要说明写入与传播策略。它也不提供授权判断。 [Redis Bloom filter](https://redis.io/docs/latest/develop/data-types/probabilistic/bloom-filter/) · [AWS 缓存实践](https://aws.amazon.com/builders-library/caching-challenges-and-strategies/)

## 3. 写入后清缓存，还有哪一个竞争窗口

假设一个读请求已经从数据库取到版本 7，随后写请求更新到版本 8 并删除缓存。如果旧读现在才把版本 7 放回缓存，下一位读者仍可能得到旧数据。写完删缓存的顺序能避免部分常见问题，仍要处理这种旧值回填。对会话详情可以设置短 TTL 并允许有界陈旧，对敏感状态可以引入可比较的版本、水位或条件回填。若版本 8 已删除 key，条件回填需要可读的版本水位或 tombstone 才能发现竞争；只有旧 value 上的版本字段无法检验一个空 key。涉及跨系统可靠失效时，再讨论事务 outbox、重试和一定时间内的对账。

一个可复现的面试实验是构造 100 个同时读取一个空热点 key 的请求。在简单实现里，若它们都在第一次回源完成前看到空 key，预期是 100 次读库；单进程内按 key 合并后，预期是一次读库加多个等待者。再让数据库延时、首个请求者离开、多进程各自并发以及缓存不可用，观察回源次数、等待耗时、在途请求与错误率。本文在本地用同一屏障释放 100 个读取请求，模拟得到 100 次和 1 次回源。该结果验证了进程内的合并逻辑，多进程方案需要单独测试。

## 面试递进

1. **什么时候值得加缓存？** 先量化热点、读写比和回源成本，确定可接受的陈旧时间。对低频读或必须强一致的路径，缓存可能增加操作成本。
2. **穿透、击穿、雪崩分别怎么判断？** 看回源 key 的分布和查询结果。不存在的 ID 占比高、一个 key 突然流量激增、多个 key 或整层失效，需要不同处置。
3. **缓存挂了就直接查数据库吗？** 如果所有请求同时回源，故障会放大。给数据库并发和请求速率设上限，按业务重要性降级，并在缓存恢复时控制预热速度。
4. **ACL 刚撤销时还读到缓存怎么办？** 权限校验必须以有效授权为准。缓存键可以纳入权限版本，撤销时推进写入水位。测试覆盖撤销与旧值回填并发，核对实际返回内容。
