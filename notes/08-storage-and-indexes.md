# 08 从 Bunny 的 SQLite 账本讲到索引、事务与 MVCC

[系列目录](../README.md) · [上一篇：如何少用 token](./07-token-efficiency.md) · [下一篇：缓存穿透、击穿与一致性](./09-caching.md)

本文基于 MiniMax Code v0.8.5（`eccd4e0`）和 Codex（`a68d001`）。假设 Bunny 在修复 `clamp` 时记录了一条约束「保持测试文件原样」。工作状态账本既要查到它，也要处理用户后来撤销或更正约束的情况。读这个小模块可以把联合索引、事务、隔离和重放去重串起来。

## 1. 从数据和查询入手

Bunny 的迁移建了 entries 和 events。条目有状态、作用域、来源会话和消息等字段。事件记录变更动作，并有按 `(entry_id, seq)` 查事件的索引。非空 `operation_id` 有部分唯一索引，服务用它辨认重复的 compactor 写入。服务代码将条目和事件变更放进同一事务，使用 `immediate` 写事务取得写入资格。 [Bunny DDL](../minimax-code/packages/local-runtime-v2/src/infra/db/bunny-store-migrations.ts) · [WorkingStateService](../minimax-code/packages/local-runtime-v2/src/service/working-state/working-state.service.ts)

索引要从实际查询形状推。源码的 `list()` 在 SQL 中过滤可见、类型和作用域，按 `created_at_ms, id` 排序，再过滤计算后的状态。下面练习是依据现有 `(status, updated_at_ms)` 联合索引设计的查询，用来练习「查最近更新的活跃条目」。如果要优化源码的实际列表，应该先取真实 SQL 和执行计划。 [工作状态列表实现](../minimax-code/packages/local-runtime-v2/src/service/working-state/working-state.service.ts) · [SQLite 查询规划](https://sqlite.org/queryplanner.html)

## 2. 用 EXPLAIN QUERY PLAN 验证联合索引

以下用简化 schema 在内存中复现，避免接触个人会话数据库。命令需要 SQLite CLI。

```sh
sqlite3 :memory: <<'SQL'
CREATE TABLE entries (
  id TEXT PRIMARY KEY NOT NULL,
  status TEXT NOT NULL,
  updated_at_ms INTEGER NOT NULL,
  text TEXT NOT NULL
);
CREATE INDEX idx_status_updated ON entries(status, updated_at_ms);
EXPLAIN QUERY PLAN
SELECT status, updated_at_ms FROM entries
WHERE status = 'active' ORDER BY updated_at_ms DESC LIMIT 20;
EXPLAIN QUERY PLAN
SELECT text FROM entries ORDER BY updated_at_ms DESC LIMIT 20;
SQL
```

第一条查询可以先定位到 `active` 的索引范围，再倒序读取时间列；查询字段都在索引内时，计划可以显示 `COVERING INDEX`。第二条要跨所有状态按时间排序，状态优先的索引天然按状态分组，示例计划会显示 `USE TEMP B-TREE FOR ORDER BY`。真实数据分布、分析统计和列投影都会影响选计划。稳定分页可改为 `ORDER BY updated_at_ms DESC, id DESC`，游标保存二者，用 `(updated_at_ms, id) < (?, ?)` 定位下一页，并据此评估三列联合索引及写入成本。并发更新仍可能导致跨页跳动，严格一致的导出需要同一快照或明确的时间边界。 [SQLite 查询规划](https://sqlite.org/queryplanner.html)

## 3. WAL、事务和 PostgreSQL MVCC

MiniMax 的 runtime SQLite 客户端配置了 WAL、busy timeout 和外键检查。WAL 模式可以让读事务继续读它启动时取得的快照，同时有一个写者提交新数据。读事务持有较老快照时，checkpoint 可能无法推进到 WAL 尾部。busy timeout 可以等待短暂锁竞争；应用仍需缩短写事务，并为写入失败设计有界重试。 [客户端配置](../minimax-code/packages/local-runtime-v2/src/infra/db/client.ts) · [写事务辅助](../minimax-code/packages/local-runtime-v2/src/infra/db/write-transaction.ts) · [SQLite WAL](https://sqlite.org/wal.html) · [SQLite 隔离](https://sqlite.org/isolation.html)

| 面试点 | SQLite WAL | PostgreSQL |
| --- | --- | --- |
| 读者看到哪个版本 | 读事务按 WAL 快照读取，结束后重开才看到后续提交 | Read Committed 通常每条语句取得快照，Repeatable Read 在一个事务内保持快照 |
| 两个写者会怎样 | 实际写入串行竞争，可能遇到 `SQLITE_BUSY` | 不同数据可并行写，同一行更新会竞争，隔离级别也会影响回滚与重试 |
| 老读者为什么有成本 | 长事务可能阻碍 WAL checkpoint 推进 | 老快照可能延迟 VACUUM 清理旧行版本 |

可以用两个到同一临时数据库的连接验证 SQLite。连接 A 开启事务并执行首次查询，连接 B 写入新条目并提交，再从 A 查询同一谓词。A 结束旧事务后重新查，应该看到 B 的更新。还可让 B 持有写事务，再由另一连接尝试写，观察超时时间和失败结果。本文使用 Bunny 的实际迁移 DDL 在临时数据库验证了上述读快照行为，也确认重复的非空操作 ID 会触发唯一约束。这里的检查点是数据库 WAL checkpoint，与 Agent 的上下文 checkpoint 有各自的职责。 [SQLite 隔离](https://sqlite.org/isolation.html) · [PostgreSQL MVCC](https://www.postgresql.org/docs/current/mvcc-intro.html) · [PostgreSQL 隔离级别](https://www.postgresql.org/docs/current/transaction-iso.html) · [PostgreSQL VACUUM](https://www.postgresql.org/docs/current/routine-vacuuming.html)

## Codex 对读与面试递进

Codex 把 rollout 历史写入和 SQLite 状态接口放在可分别追踪的模块。对比 MiniMax 的工作状态账本时，先对齐数据用途，再谈数据库。用状态层检索会话和用持久记录回放执行是不同的读取路径，它们的备份与重建要求也不同。 [Codex Rollout 记录器](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/rollout/src/recorder.rs) · [Codex Rollout 状态库](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/rollout/src/state_db.rs) · [Codex SQLite](https://github.com/openai/codex/blob/a68d0012f437afaee6e69b76f502a746cb943a36/codex-rs/state/src/sqlite.rs)

1. **怎么选联合索引的列顺序？** 写出过滤、排序、投影和分页条件。以状态等值加时间降序为例，先按状态定位范围，再按时间排序，最后用执行计划和真实分布确认。
2. **一条数据库事件为什么还需要唯一操作 ID？** 事务解决一次写入的原子性。操作 ID 用来识别超时后重试的同一个业务动作，并发时用唯一约束兜住重复落盘。
3. **SQLite 开 WAL 就解决并发了吗？** 读写可并行，写入仍有竞争。要控制写事务和长读事务，观察锁错误、WAL 大小与 checkpoint。
4. **什么时候迁移到 PostgreSQL？** 当多进程或多主机的写入、运营与恢复要求超出单机约束时，我会比较读写并发、备份和迁移成本。先确认事实数据、可重建索引和切换期间的写入一致性。
