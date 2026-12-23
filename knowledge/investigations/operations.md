---
topic: Operations and maintenance
ids: [O01, O02, O03, O04, O05, O06, O07, O08, O09, O10]
basis: literature-and-inference
local_trials: none
---

# Operations and maintenance

[All investigations](../checks.md) · [Source register](../sources.md) · [Test record](../experiments/README.md)

[Version differences](../statistics/compatibility.md) · [Planning context for O IDs](../../docs/operations-patterns.md)

Use the cited version for each mechanism. Interpretations are conditional. All comparisons below are proposed lab work or synthetic replay. See [coverage and scope](../statistics/intervals.md) before comparing counters.

## O01

### Connection churn behind a steady count

**Look for** · sessions, numbackends, abandoned connections

Session starts per second and per thousand transactions can be high under a stable connection gauge. Separate fatal, abandoned and operator-terminated sessions.

**Alternative or limit.** Pool reuse decouples database sessions from application requests. Deployments or a batch startup can cause a short burst.

**Discriminating test.** Replay the same rate with connection reuse and fresh sessions. Measure acquisition, setup, SQL and request latency separately.

**Evidence** · [R046 PG 18 · monitoring stats](https://www.postgresql.org/docs/18/monitoring-stats.html) · [R143 PgBouncer pool statistics](https://www.pgbouncer.org/usage.html#show-pools)

**Related** · [T01 Requests wait in a connection pool](transactions.md#t01) · [G03 Connection headroom](settings.md#g03)

## O02

### Slow result consumer

**Look for** · ClientWrite, slow consumer, result drain

Repeated active ClientWrite observations suggest difficulty sending data. Correlate with bytes and time from first row to last.

**Alternative or limit.** A legitimate export, slow proxy or network bottleneck can look alike. A sample cannot identify the cause or exact wait duration.

**Discriminating test.** Compare the same bounded result on fast and throttled readers. If only drain time changes, test a narrower projection before tuning the execution plan.

**Evidence** · [R085 PG 18 · monitoring stats · pg_stat_activity view](https://www.postgresql.org/docs/18/monitoring-stats.html#MONITORING-PG-STAT-ACTIVITY-VIEW) · [R120 PG 18 · dml returning](https://www.postgresql.org/docs/18/dml-returning.html)

**Related** · [Q09 Large RETURNING payload](plans.md#q09) · [T01 Requests wait in a connection pool](transactions.md#t01)

## O03

### Replication slot retains old WAL

**Look for** · pg_replication_slots, restart_lsn, safe_wal_size

On the primary, track WAL distance from each valid restart position against actual free space. Compare acknowledgements and retained horizons.

**Alternative or limit.** Active slots can lag. Distances overlap. Their sum overstates retention. A null safe size has multiple meanings.

**Discriminating test.** Replay advancing acknowledgements with a pinned restart point and later catch-up. Separate exposure from measured space growth. Never manipulate a live slot for diagnosis.

**Evidence** · [R096 PG 18 · view pg replication slots](https://www.postgresql.org/docs/18/view-pg-replication-slots.html) · [R107 PG 18 · runtime config wal](https://www.postgresql.org/docs/18/runtime-config-wal.html)

**Related** · [O05 Repeated archive failures](operations.md#o05) · [P03 Old snapshots prevent cleanup](oltp.md#p03) · [G06 WAL and checkpoint headroom](settings.md#g06)

## O04

### Standby recovery cancels reads

**Look for** · pg_stat_database_conflicts, recovery conflict, replay delay

Inspect standby conflict deltas by cause and correlate with client errors. Recovery delay is a shared replay budget. A short query can be cancelled.

**Alternative or limit.** Client timeouts and primary statistics alone cannot prove recovery conflicts. Feedback may shift cleanup costs to the primary.

**Discriminating test.** Hold a standby snapshot during primary churn and vacuum in an isolated pair. Compare shorter transactions, replay progress and primary cleanup at equal load.

**Evidence** · [R097 PG 18 · hot standby](https://www.postgresql.org/docs/18/hot-standby.html) · [R046 PG 18 · monitoring stats](https://www.postgresql.org/docs/18/monitoring-stats.html)

**Related** · [P03 Old snapshots prevent cleanup](oltp.md#p03) · [P02 Commits wait for a standby](oltp.md#p02)

## O05

### Repeated archive failures

**Look for** · pg_stat_archiver, failed_count, archive retries

Compare failed and successful attempts, WAL production, destination evidence and free capacity when archiving is expected.

**Alternative or limit.** Retries can target one segment. Idle traffic can leave an old success time. Some process failures escape the counters. Streaming health is a separate question.

**Discriminating test.** Replay idle time, repeated failure of one file and recovery. Confirm that retry count never becomes a count of lost segments.

**Evidence** · [R098 PG 18 · continuous archiving](https://www.postgresql.org/docs/18/continuous-archiving.html) · [R046 PG 18 · monitoring stats](https://www.postgresql.org/docs/18/monitoring-stats.html)

**Related** · [O03 Replication slot retains old WAL](operations.md#o03) · [G06 WAL and checkpoint headroom](settings.md#g06)

## O06

### GIN pending-list cleanup spikes

**Look for** · GIN fastupdate, pending_pages, pgstatginindex

A pending-list drain near an outlying insert can suggest foreground cleanup. Compare list limits and pending tuples with client tails.

**Alternative or limit.** Background maintenance can drain the list. Polling can miss a whole cycle. Large lists may slow reads.

**Discriminating test.** Compare fixed document batches at two bounded pending-list limits on fresh fixtures. Align sampled drains with foreground timing and search latency.

**Evidence** · [R099 PG 18 · gin](https://www.postgresql.org/docs/18/gin.html) · [R094 PG 18 · pgstattuple](https://www.postgresql.org/docs/18/pgstattuple.html)

**Related** · [O07 Vacuum repeatedly visits indexes](operations.md#o07) · [D03 Index maintenance overhead](indexes.md#d03)

## O07

### Vacuum repeatedly visits indexes

**Look for** · pg_stat_progress_vacuum, index_vacuum_count

More than one completed index cycle in the same vacuum shows repeated passes. Compare dead-item pressure, worker budget and operation duration.

**Alternative or limit.** An unusual purge can dominate. PG16 tuple capacity and newer byte fields cannot be compared numerically.

**Discriminating test.** Vacuum equally churned tables under two small maintenance budgets. Verify cycles from fixture output. If both fit in one pass, the trial cannot establish a memory benefit.

**Evidence** · [R100 PG 18 · progress reporting](https://www.postgresql.org/docs/18/progress-reporting.html) · [R101 PG 16 · progress reporting](https://www.postgresql.org/docs/16/progress-reporting.html)

**Related** · [P03 Old snapshots prevent cleanup](oltp.md#p03) · [G02 Concurrent memory exposure](settings.md#g02)

## O08

### Quiet table nears forced vacuum

**Look for** · relfrozenxid, relminmxid, freeze age, wraparound

Compare XID and multixact age independently against effective limits for heap and TOAST. Account for current maintenance.

**Alternative or limit.** A quiet table may still age. A forced-vacuum trigger is distinct from exhaustion. Wall time alone is insufficient.

**Discriminating test.** Replay rising age with a successful horizon advance and with repeated failures. Verify that only the relevant age decreases. Avoid generating extreme transaction counts.

**Evidence** · [R102 PG 18 · routine vacuuming](https://www.postgresql.org/docs/18/routine-vacuuming.html) · [R035 PG 18 · catalog pg class](https://www.postgresql.org/docs/18/catalog-pg-class.html)

**Related** · [S02 Routine autovacuum disabled](schema.md#s02) · [P03 Old snapshots prevent cleanup](oltp.md#p03)

## O09

### Partition parent statistics lag

**Look for** · ANALYZE, partition parent, stats reset

Recent attachment or heavy child changes can leave parent estimates stale despite fresh leaf statistics. Compare parent manual analysis and cross-partition estimates.

**Alternative or limit.** Autovacuum skips partitioned parents. A reset can erase timestamps. Distribution might remain unchanged.

**Discriminating test.** Attach a skewed child, refresh leaves and compare against a parent refresh. Check estimates and actual cross-partition work, then a leaf-only control.

**Evidence** · [R102 PG 18 · routine vacuuming](https://www.postgresql.org/docs/18/routine-vacuuming.html) · [R103 PG 19 · routine vacuuming](https://www.postgresql.org/docs/19/routine-vacuuming.html)

**Related** · [Q01 Correlated filters mislead the planner](plans.md#q01) · [Q04 Partition pruning misses the target](plans.md#q04)

## O10

### Logical replication apply failure

**Look for** · pg_stat_subscription_stats, apply_error_count, logical conflicts

On the subscriber compare apply errors, sync errors, worker state and a delivery marker. PG19 uses sync_table_error_count for initial table sync.

**Alternative or limit.** One failure may affect several counters. Some missing-row conflicts skip a change. A primary cannot see every subscriber symptom.

**Discriminating test.** Introduce a duplicate key on a disposable subscriber, then a marker transaction. Observe delivery after controlled reconciliation. Never infer a safe skip from an error count.

**Evidence** · [R104 PG 18 · logical replication conflicts](https://www.postgresql.org/docs/18/logical-replication-conflicts.html) · [R046 PG 18 · monitoring stats](https://www.postgresql.org/docs/18/monitoring-stats.html) · [R029 PG 19 · monitoring stats](https://www.postgresql.org/docs/19/monitoring-stats.html)

**Related** · [S03 Published changes lack replica identity](schema.md#s03) · [O03 Replication slot retains old WAL](operations.md#o03)
