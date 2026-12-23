---
topic: Query plans and application requests
ids: [Q01, Q02, Q03, Q04, Q05, Q06, Q07, Q08, Q09, Q10]
basis: literature-and-inference
local_trials: none
---

# Query plans and application requests

[All investigations](../checks.md) · [Source register](../sources.md) · [Test record](../experiments/README.md)

[Plan interpretation](../statistics/plan-evidence.md) · [Planning context for Q IDs](../../docs/query-patterns.md)

Use the cited version for each mechanism. Interpretations are conditional. All comparisons below are proposed lab work or synthetic replay. See [coverage and scope](../statistics/intervals.md) before comparing counters.

## Q01

### Correlated filters mislead the planner

**Look for** · row estimates, extended statistics, dependencies, MCV

Find the first fully consumed plan node where actual rows per loop diverge from estimates. Compare filters individually and jointly on one table.

**Alternative or limit.** An atypical parameter, stale analysis or early termination can mimic correlation. Statistics on one table cannot generally explain cross-table dependence.

**Discriminating test.** Refresh statistics, then trial dependencies or common-value statistics appropriate to the predicates. Test frequent and rare combinations. Compare loops and latency as well as estimates.

**Evidence** · [R113 PG 18 · multivariate statistics examples](https://www.postgresql.org/docs/18/multivariate-statistics-examples.html) · [R091 PG 18 · using explain](https://www.postgresql.org/docs/18/using-explain.html)

**Related** · [O09 Partition parent statistics lag](operations.md#o09) · [P08 Generic plan hurts some tenants](oltp.md#p08) · [D02 Repeated broad scans](indexes.md#d02)

## Q02

### Ordered search rejects many rows

**Look for** · Rows Removed by Filter, ORDER BY LIMIT, top N

At offset zero, an ordered path may examine many entries before finding a few matching rows. Compare rejected rows and buffers for common and rare statuses.

**Alternative or limit.** A deep offset produces similar amplification. A fast plan for a common status may remain desirable.

**Discriminating test.** Compare a filter-leading index followed by time and a unique tie breaker with the current path. Measure time to first page, stable order and added write overhead.

**Evidence** · [R114 PG 18 · indexes ordering](https://www.postgresql.org/docs/18/indexes-ordering.html) · [R091 PG 18 · using explain](https://www.postgresql.org/docs/18/using-explain.html)

**Related** · [Q03 Deep pagination slows down](plans.md#q03) · [Q10 Mixed sort directions force extra work](plans.md#q10)

## Q03

### Deep pagination slows down

**Look for** · OFFSET, keyset pagination, Limit

With constant page size compare emitted child rows and buffers by application page depth. Offset still requires computing skipped rows.

**Alternative or limit.** Blocking sorts may dominate every page. A normalized fingerprint obscures depth. Concurrent changes can alter page membership.

**Discriminating test.** On a fixed snapshot compare shallow and deep offsets with seeking after a timestamp and unique ID. Verify ties, nulls and boundaries, then repeat under inserts. Check random access requirements.

**Evidence** · [R115 PG 18 · queries limit](https://www.postgresql.org/docs/18/queries-limit.html) · [R114 PG 18 · indexes ordering](https://www.postgresql.org/docs/18/indexes-ordering.html)

**Related** · [Q02 Ordered search rejects many rows](plans.md#q02) · [Q10 Mixed sort directions force extra work](plans.md#q10)

## Q04

### Partition pruning misses the target

**Look for** · partition pruning, Subplans Removed, loops

For a known time slice inspect executed leaves and buffers. Pruning can occur during planning, initialization or execution.

**Alternative or limit.** A large list of children is not a count of visited partitions. Zero loops may result from an empty outer branch.

**Discriminating test.** Compare a transformed key with equivalent half-open bounds using identical time-zone rules. Count visited partitions. If only expected leaves run, examine planning cost.

**Evidence** · [R063 PG 18 · ddl partitioning](https://www.postgresql.org/docs/18/ddl-partitioning.html) · [R091 PG 18 · using explain](https://www.postgresql.org/docs/18/using-explain.html)

**Related** · [Q07 Planning dominates execution](plans.md#q07) · [O09 Partition parent statistics lag](operations.md#o09) · [S04 Partition index asymmetry](schema.md#s04)

## Q05

### Composite index searches too broadly

**Look for** · skip scan, Index Searches, composite keys

A trailing-key lookup on a region-first B-tree may traverse much of it. PostgreSQL 18 can exploit a small number of distinct leading values via skip scan.

**Alternative or limit.** Multiple searches can also reflect an IN list. Index use alone cannot tell how much was skipped.

**Discriminating test.** Vary distinct regions at fixed row count and compare with a lookup-first path. Measure buffers per result and maintenance. Separate PG17 and PG18 trials.

**Evidence** · [R116 PG 17 · indexes multicolumn](https://www.postgresql.org/docs/17/indexes-multicolumn.html) · [R095 PG 18 · indexes multicolumn](https://www.postgresql.org/docs/18/indexes-multicolumn.html) · [R091 PG 18 · using explain](https://www.postgresql.org/docs/18/using-explain.html)

**Related** · [D05 Potential duplicate indexes](indexes.md#d05) · [Q02 Ordered search rejects many rows](plans.md#q02)

## Q06

### Materialized CTE prevents filtering

**Look for** · CTE Scan, materialization, temp blocks

A shared common table expression can compute a large intermediate result whose consumers discard most rows. Inspect producer output, consumer filters and spill evidence.

**Alternative or limit.** A generic Materialize node alone says little about a CTE. Repetition of expensive work may cost more than storage.

**Discriminating test.** For a side-effect-free nonrecursive query compare folding with materialization. Check identical results, repeated work, total duration and temporary traffic.

**Evidence** · [R117 PG 18 · queries with](https://www.postgresql.org/docs/18/queries-with.html) · [R091 PG 18 · using explain](https://www.postgresql.org/docs/18/using-explain.html)

**Related** · [C01 Sort or hash spills](resources.md#c01) · [Q07 Planning dominates execution](plans.md#q07)

## Q07

### Planning dominates execution

**Look for** · plans, total_plan_time, ORM, join search

Compare planning work per plan with execution work per call. Many generated joins can enlarge the search space. Confirm the application origin.

**Alternative or limit.** Tracking can be disabled or add contention. Replanning may improve execution for skewed parameters. Calls and plans have different populations.

**Discriminating test.** Remove unnecessary joins in a controlled query variant. Separately test prepared reuse. Include planning, round trips, complete results and large tenants.

**Evidence** · [R003 PG 18 · pgstatstatements](https://www.postgresql.org/docs/18/pgstatstatements.html) · [R118 PG 18 · explicit joins](https://www.postgresql.org/docs/18/explicit-joins.html)

**Related** · [P08 Generic plan hurts some tenants](oltp.md#p08) · [Q04 Partition pruning misses the target](plans.md#q04)

## Q08

### Queue workers skip locked jobs

**Look for** · SKIP LOCKED, LockRows, queue starvation

A confirmed queue can scan past many unavailable jobs with few lock waits. Check candidate rows below LockRows, outputs, oldest eligible age and buffers per claim.

**Alternative or limit.** An empty eligible set or concurrent changes can also reduce claims. Lack of waiting is weak evidence here.

**Discriminating test.** Lock and release the first eligible batch under fixed demand. If useful work changes, test shorter claims with lease recovery and duplicate-processing controls.

**Evidence** · [R119 PG 18 · sql select](https://www.postgresql.org/docs/18/sql-select.html) · [R091 PG 18 · using explain](https://www.postgresql.org/docs/18/using-explain.html)

**Related** · [P01 A waiting migration blocks readers](oltp.md#p01) · [P07 Conditional UPSERT contention](oltp.md#p07)

## Q09

### Large RETURNING payload

**Look for** · RETURNING, SERIALIZE, wide response

Separate server conversion, network transfer and client decoding. A single returned row can include a large payload.

**Alternative or limit.** PG17+ serialization measurements in an actual fixture plan exclude transmission. Narrow replies can trigger another read.

**Discriminating test.** Compare full replies with required IDs and generated fields. Match wire format. Measure bytes, time to drain and end-to-end latency including follow-up reads.

**Evidence** · [R120 PG 18 · dml returning](https://www.postgresql.org/docs/18/dml-returning.html) · [R121 PG 17 · sql explain](https://www.postgresql.org/docs/17/sql-explain.html)

**Related** · [O02 Slow result consumer](operations.md#o02) · [T01 Requests wait in a connection pool](transactions.md#t01)

## Q10

### Mixed sort directions force extra work

**Look for** · mixed ASC DESC, NULLS FIRST, incremental sort

A backward walk reverses all B-tree key directions. An ascending pair may still require sorting for a mixed order. Check equality-constrained keys and null placement.

**Alternative or limit.** Small groups can make incremental sorting cheaper than another physical index. A fixed leading value can change the order requirement.

**Discriminating test.** Trial a matching order and deterministic tie breaker on typical and unusually large groups. Compare first-page latency, temp bytes and write cost.

**Evidence** · [R114 PG 18 · indexes ordering](https://www.postgresql.org/docs/18/indexes-ordering.html) · [R091 PG 18 · using explain](https://www.postgresql.org/docs/18/using-explain.html)

**Related** · [D05 Potential duplicate indexes](indexes.md#d05) · [Q02 Ordered search rejects many rows](plans.md#q02) · [C01 Sort or hash spills](resources.md#c01)
