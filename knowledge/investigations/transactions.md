---
topic: Transaction and application boundaries
ids: [T01, T02, T03, T04, T05, T06, T07, T08]
basis: literature-and-inference
local_trials: none
---

# Transaction and application boundaries

[All investigations](../checks.md) · [Source register](../sources.md) · [Test record](../experiments/README.md)

[Statement outcomes](../statistics/statement-counters.md) · [Planning context for T IDs](../../docs/transaction-patterns.md)

Use the cited version for each mechanism. Interpretations are conditional. All comparisons below are proposed lab work or synthetic replay. See [coverage and scope](../statistics/intervals.md) before comparing counters.

## T01

### Requests wait in a connection pool

**Look for** · pool acquisition, PgBouncer SHOW POOLS, queue

Request delay before assignment has no corresponding active PostgreSQL backend. Compare waiting clients, oldest wait, setup and execution within the matching pool.

**Alternative or limit.** The application can queue before PgBouncer. More server connections may increase contention.

**Discriminating test.** Hold pool size constant and shorten non-SQL connection holding time. Compare acquisition delay against throughput and SQL latency.

**Evidence** · [R143 PgBouncer pool statistics](https://www.pgbouncer.org/usage.html#show-pools) · [R085 PG 18 · monitoring stats · pg_stat_activity view](https://www.postgresql.org/docs/18/monitoring-stats.html#MONITORING-PG-STAT-ACTIVITY-VIEW)

**Related** · [G03 Connection headroom](settings.md#g03) · [O01 Connection churn behind a steady count](operations.md#o01)

## T02

### Retries amplify transaction work

**Look for** · 40001, 40P01, retries per success

Use client attempts and successful business operations. Serialization failures and deadlocks may trigger whole-transaction retries. Earlier statements may have completed before rollback.

**Alternative or limit.** Rollbacks can be intentional. Failed executions can be missing from statement counts. SQL calls cannot identify exactly-once side effects.

**Discriminating test.** Force a controlled two-client conflict. Compare retry order and bounded backoff. Check committed operations, external effects and total latency independently.

**Evidence** · [R144 PG 18 · mvcc serialization failure handling](https://www.postgresql.org/docs/18/mvcc-serialization-failure-handling.html) · [R003 PG 18 · pgstatstatements](https://www.postgresql.org/docs/18/pgstatstatements.html)

**Related** · [P07 Conditional UPSERT contention](oltp.md#p07) · [T08 Tiny transactions dominate a batch](transactions.md#t08)

## T03

### Subtransaction cache overflow

**Look for** · pg_stat_get_backend_subxact, SubtransSLRU, SubtransBuffer

While the transaction is open, resolve backend ID to PID and start time. An overflow flag is stronger evidence than instance-wide Subtrans traffic.

**Alternative or limit.** A read-only savepoint may allocate no ID. Overflow beyond the cached subtransaction IDs need not slow a workload.

**Discriminating test.** Compare 32 and 96 nested writing savepoints at fixed writes plus a read-only control. Measure a concurrent reader and waits alongside overflow.

**Evidence** · [R145 PG 18 · subxacts](https://www.postgresql.org/docs/18/subxacts.html) · [R046 PG 18 · monitoring stats](https://www.postgresql.org/docs/18/monitoring-stats.html)

**Related** · [P03 Old snapshots prevent cleanup](oltp.md#p03) · [T02 Retries amplify transaction work](transactions.md#t02)

## T04

### Prepared transaction holds locks

**Look for** · prepared transaction, pg_prepared_xacts, PID 0

A prepared two-phase transaction can hold locks after disconnect. Match a blocker placeholder with null-PID locks, database, age and ownership.

**Alternative or limit.** Several prepared transactions can share the same placeholder. Only the coordinator knows the correct resolution.

**Discriminating test.** Replay two prepared blockers. On a disposable pair of clients verify the wait survives disconnect and ends on coordinator resolution.

**Evidence** · [R105 PG 18 · functions info](https://www.postgresql.org/docs/18/functions-info.html) · [R146 PG 18 · view pg locks](https://www.postgresql.org/docs/18/view-pg-locks.html) · [R147 PG 18 · sql prepare transaction](https://www.postgresql.org/docs/18/sql-prepare-transaction.html)

**Related** · [P01 A waiting migration blocks readers](oltp.md#p01) · [P03 Old snapshots prevent cleanup](oltp.md#p03)

## T05

### Advisory lock survives rollback

**Look for** · advisory lock, idle pooled session

Granted advisory locks may outlive rollback. A reused physical session can retain repeatedly acquired session locks. Inspect grant, wait and transaction state without preserving business keys.

**Alternative or limit.** Leader election may require session lifetime. Pool reset behavior changes the diagnosis.

**Discriminating test.** Compare transaction and session scope with verified physical reuse after rollback. Check release counts and the application's coordination contract.

**Evidence** · [R148 PG 18 · explicit locking · advisory locks](https://www.postgresql.org/docs/18/explicit-locking.html#ADVISORY-LOCKS) · [R146 PG 18 · view pg locks](https://www.postgresql.org/docs/18/view-pg-locks.html)

**Related** · [P01 A waiting migration blocks readers](oltp.md#p01) · [T01 Requests wait in a connection pool](transactions.md#t01)

## T06

### Sequence approaches exhaustion

**Look for** · pg_sequences, sequence gap, nextval exhaustion

Estimate remaining increments from direction, effective column and sequence bounds, last reservation and step. Track allocation rate independently of table growth.

**Alternative or limit.** Cache reservations, cycling, restarts, shared consumers and hidden values weaken forecasts. Conflicts and aborts consume values.

**Discriminating test.** Use a small noncycling fixture sequence. Compare conflicting attempts with accepted rows and reservations. Never call nextval to measure production headroom.

**Evidence** · [R149 PG 18 · view pg sequences](https://www.postgresql.org/docs/18/view-pg-sequences.html) · [R150 PG 18 · functions sequence](https://www.postgresql.org/docs/18/functions-sequence.html)

**Related** · [P07 Conditional UPSERT contention](oltp.md#p07) · [T02 Retries amplify transaction work](transactions.md#t02)

## T07

### Notification backlog

**Look for** · LISTEN, NOTIFY, pg_notification_queue_usage

An instance-wide rising notification queue can accompany a listener holding a transaction. Compare queue movement to acknowledged delivery.

**Alternative or limit.** A producer burst can look similar. Transaction age cannot identify a listener. Channels and payloads may be sensitive.

**Discriminating test.** Hold and release a known fixture listener across a bounded burst. Check drain and delivery time. Replay high occupancy synthetically.

**Evidence** · [R151 PG 18 · sql notify](https://www.postgresql.org/docs/18/sql-notify.html) · [R105 PG 18 · functions info](https://www.postgresql.org/docs/18/functions-info.html)

**Related** · [P03 Old snapshots prevent cleanup](oltp.md#p03) · [T08 Tiny transactions dominate a batch](transactions.md#t08)

## T08

### Tiny transactions dominate a batch

**Look for** · commit overhead, WAL sync, batching

Compare client commit duration, completed rows per transaction and WAL waits under fixed durability. Many tiny transactions multiply round trips.

**Alternative or limit.** Group commit, sync method and concurrent writes break any one-to-one mapping between commits and syncs.

**Discriminating test.** Replay the same input in groups of 1, 10 and 100. Compare throughput, reader impact and failure recovery. Preserve required visibility boundaries.

**Evidence** · [R152 PG 18 · populate · populate rm xact](https://www.postgresql.org/docs/18/populate.html#POPULATE-RM-XACT) · [R107 PG 18 · runtime config wal](https://www.postgresql.org/docs/18/runtime-config-wal.html)

**Related** · [P02 Commits wait for a standby](oltp.md#p02) · [T02 Retries amplify transaction work](transactions.md#t02)
