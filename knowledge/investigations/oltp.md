---
topic: Concurrent OLTP work
ids: [P01, P02, P03, P04, P05, P06, P07, P08, P09]
basis: literature-and-inference
local_trials: none
---

# Concurrent OLTP work

[All investigations](../checks.md) · [Source register](../sources.md) · [Test record](../experiments/README.md)

[Heap-only updates](../internals/heap-only-updates.md) · [Planning context for P IDs](../../docs/patterns.md)

Use the cited version for each mechanism. Interpretations are conditional. All comparisons below are proposed lab work or synthetic replay. See [coverage and scope](../statistics/intervals.md) before comparing counters.

## P01

### A waiting migration blocks readers

**Look for** · pg_blocking_pids, ACCESS EXCLUSIVE, lock queue

A queued DDL request B can block new reader C behind compatible reader A. Capture requested and granted modes plus backend start time. Limit blocker lookups to sampled waiters.

**Alternative or limit.** A waiting backend can itself block others. A PID can be reused. A blocker with PID zero needs a different investigation.

**Discriminating test.** Run three sessions and let the migration request time out while A remains. If C stays blocked, look for another dependency. Compare queue delay to the migration's own runtime.

**Evidence** · [R084 PG 18 · functions info · functions info session](https://www.postgresql.org/docs/18/functions-info.html#FUNCTIONS-INFO-SESSION) · [R106 PG 18 · explicit locking](https://www.postgresql.org/docs/18/explicit-locking.html)

**Related** · [T04 Prepared transaction holds locks](transactions.md#t04) · [T05 Advisory lock survives rollback](transactions.md#t05)

## P02

### Commits wait for a standby

**Look for** · IPC SyncRep, synchronous_commit, pg_stat_replication

On the primary, repeated IPC/SyncRep samples and commit delay motivate checking acknowledgement policy and eligible synchronous standbys. Replay acknowledgement matters for remote_apply.

**Alternative or limit.** LWLock/SyncRep is a different event. An asynchronous standby can lag independently. A session override can make observer settings misleading.

**Discriminating test.** Keep durability constant and vary acknowledgement delay only in a replicated fixture. If commits track local WAL sync instead, examine storage and group commit.

**Evidence** · [R046 PG 18 · monitoring stats](https://www.postgresql.org/docs/18/monitoring-stats.html) · [R107 PG 18 · runtime config wal](https://www.postgresql.org/docs/18/runtime-config-wal.html)

**Related** · [T08 Tiny transactions dominate a batch](transactions.md#t08) · [O04 Standby recovery cancels reads](operations.md#o04) · [G06 WAL and checkpoint headroom](settings.md#g06)

## P03

### Old snapshots prevent cleanup

**Look for** · backend_xmin, backend_xid, xmin, old snapshot

A retained snapshot, slot or prepared transaction can keep row versions potentially visible. Compare transaction ages, relevant horizons and vacuum evidence for nonremovable versions.

**Alternative or limit.** Wall time alone misses transaction rate. Catalog xmin concerns catalog rows. An idle session without a relevant horizon may be incidental.

**Discriminating test.** Hold a repeatable-read snapshot across writes, vacuum, release and repeat. Compare removable versions and reuse. Ordinary vacuum can help without shrinking the file.

**Evidence** · [R102 PG 18 · routine vacuuming](https://www.postgresql.org/docs/18/routine-vacuuming.html) · [R096 PG 18 · view pg replication slots](https://www.postgresql.org/docs/18/view-pg-replication-slots.html) · [R147 PG 18 · sql prepare transaction](https://www.postgresql.org/docs/18/sql-prepare-transaction.html)

**Related** · [O08 Quiet table nears forced vacuum](operations.md#o08) · [O03 Replication slot retains old WAL](operations.md#o03) · [T04 Prepared transaction holds locks](transactions.md#t04)

## P04

### Covering index prevents HOT updates

**Look for** · HOT ratio, n_tup_newpage_upd, INCLUDE

For compatible intervals subtract HOT and new-page updates from all updates to isolate same-page non-HOT work. Frequently changed included payloads are candidates.

**Alternative or limit.** Page movement alone blocks HOT. Other indexes, expressions or fixed update patterns can dominate. A same-page successor need not be HOT.

**Discriminating test.** Change the same payload with and without INCLUDE on matched tables. Confirm physical placement and counter validity, then compare WAL and the read benefit.

**Evidence** · [R068 PG 18 · storage hot](https://www.postgresql.org/docs/18/storage-hot.html) · [R046 PG 18 · monitoring stats](https://www.postgresql.org/docs/18/monitoring-stats.html) · [R173 PG 18 · sql createindex](https://www.postgresql.org/docs/18/sql-createindex.html)

**Related** · [D03 Index maintenance overhead](indexes.md#d03) · [P09 Index-only scan visits the heap](oltp.md#p09)

## P05

### Foreign key lookup scans child table

**Look for** · foreign key, trigger latency, child scans

Parent deletes and key changes can search referencing rows. Inspect leading child equality keys in any order, with compatible operators. Check partitions separately.

**Alternative or limit.** The parent's unique index says little about child access. Cascading changes can dominate even when lookup is cheap.

**Discriminating test.** First delete a parent with zero children from a fixture with many unrelated rows. Compare trigger work with and without a matching child path. Repeat with representative fan-out.

**Evidence** · [R069 PG 18 · ddl constraints · ddl constraints fk](https://www.postgresql.org/docs/18/ddl-constraints.html#DDL-CONSTRAINTS-FK) · [R071 PG 18 · catalog pg constraint](https://www.postgresql.org/docs/18/catalog-pg-constraint.html) · [R095 PG 18 · indexes multicolumn](https://www.postgresql.org/docs/18/indexes-multicolumn.html)

**Related** · [D02 Repeated broad scans](indexes.md#d02) · [D05 Potential duplicate indexes](indexes.md#d05)

## P06

### Checkpoint page-image bursts

**Look for** · wal_fpi, wal_bytes, num_done, full-page images

After a checkpoint the first modification of a page may require an image. Compare images and generated bytes per matched operation with the same scope.

**Alternative or limit.** Checkpoints requested can be skipped. Compression changes bytes per image. Other databases contribute to instance WAL.

**Discriminating test.** Repeat identical updates to the same pages twice following a lab checkpoint. If images fall while bytes and time remain high, check write mix, page splits and other indexes.

**Evidence** · [R108 PG 18 · wal configuration](https://www.postgresql.org/docs/18/wal-configuration.html) · [R107 PG 18 · runtime config wal](https://www.postgresql.org/docs/18/runtime-config-wal.html) · [R046 PG 18 · monitoring stats](https://www.postgresql.org/docs/18/monitoring-stats.html)

**Related** · [B01 Scattered B-tree writes · UUIDs](indexes.md#b01) · [G06 WAL and checkpoint headroom](settings.md#g06) · [T08 Tiny transactions dominate a batch](transactions.md#t08)

## P07

### Conditional UPSERT contention

**Look for** · ON CONFLICT DO UPDATE WHERE, transactionid waits

A false update condition can still lock a conflicting row. Pair application conflict counts and key concentration with few changed rows and transaction waits.

**Alternative or limit.** Low affected rows do not reveal conflict frequency. Foreign keys, triggers or other writes may own the lock.

**Discriminating test.** At equal conflict rate compare many clients targeting one existing key with private keys. Check throughput, wait samples and returned rows. Preserve idempotency semantics.

**Evidence** · [R109 PG 18 · sql insert](https://www.postgresql.org/docs/18/sql-insert.html) · [R106 PG 18 · explicit locking](https://www.postgresql.org/docs/18/explicit-locking.html)

**Related** · [T02 Retries amplify transaction work](transactions.md#t02) · [T06 Sequence approaches exhaustion](transactions.md#t06)

## P08

### Generic plan hurts some tenants

**Look for** · generic_plan_calls, custom_plan_calls, prepared statements

Parameter skew can make one reused plan inappropriate for a subset of tenants. Under automatic selection an initial series of custom plans informs the comparison.

**Alternative or limit.** There is no mandatory switch on execution six. Prepared statement details belong to the owning session. Aggregate plan counts cannot identify a tenant.

**Discriminating test.** Compare forced plans in isolated sessions for small and large tenants. Include planning time and connection reuse. If both are slow, test selectivity estimates and actual volume.

**Evidence** · [R110 PG 19 · sql prepare](https://www.postgresql.org/docs/19/sql-prepare.html) · [R111 PG 18 · view pg prepared statements](https://www.postgresql.org/docs/18/view-pg-prepared-statements.html) · [R049 PG 19 · pgstatstatements](https://www.postgresql.org/docs/19/pgstatstatements.html)

**Related** · [Q01 Correlated filters mislead the planner](plans.md#q01) · [Q07 Planning dominates execution](plans.md#q07)

## P09

### Index-only scan visits the heap

**Look for** · Index Only Scan, Heap Fetches, visibility map

Index coverage can still require heap visibility checks on recently changed pages. Compare heap fetches, buffers and elapsed time on the same hot range.

**Alternative or limit.** A table-wide visibility fraction may hide concentrated changes. A fetch can be a cache hit. More included columns may further harm updates.

**Discriminating test.** Compare a quiet post-vacuum interval with resumed writes on the same keys. Falling heap fetches without faster reads weaken the case for a covering index.

**Evidence** · [R112 PG 18 · indexes index only scans](https://www.postgresql.org/docs/18/indexes-index-only-scans.html) · [R102 PG 18 · routine vacuuming](https://www.postgresql.org/docs/18/routine-vacuuming.html) · [R068 PG 18 · storage hot](https://www.postgresql.org/docs/18/storage-hot.html)

**Related** · [P04 Covering index prevents HOT updates](oltp.md#p04) · [D03 Index maintenance overhead](indexes.md#d03)
