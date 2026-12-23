---
topic: Indexes and workload cost
ids: [B01, D01, D02, D03, D04, D05, D06]
basis: literature-and-inference
local_trials: none
---

# Indexes and workload cost

[All investigations](../checks.md) · [Source register](../sources.md) · [Test record](../experiments/README.md)

[Leaf locality](../internals/btree-locality.md) · [Planning context for B IDs](../../docs/oltp.md) · [Index comparisons](../schema/catalog-analysis.md) · [Planning context for D IDs](../../docs/diagnostics.md)

Use the cited version for each mechanism. Interpretations are conditional. All comparisons below are proposed lab work or synthetic replay. See [coverage and scope](../statistics/intervals.md) before comparing counters.

## B01

### Scattered B-tree writes · UUIDs

**Look for** · UUIDv4, UUIDv7, insertion order, pg_walinspect

A B-tree descends to a target leaf. A scattered batch can repeatedly dirty distant pages without splitting any. Measure distinct original leaves per 50 events and same-page reuse alongside split records per 1,000 confirmed leaf events.

**Alternative or limit.** A primary key is maintained incrementally. A large persistent index, a UUID type or a spread of block numbers alone establishes neither a rebuild nor physical disk pressure. Retries, imports and concurrent delivery disrupt time ordering.

**Discriminating test.** Replay identical keys in sorted and shuffled order. Hold tree state and transaction size fixed. Check WAL, cache traffic and client latency separately. If locality changes without latency changing, the mechanism alone is a poor explanation for the slowdown.

**Evidence** · [R028 PG 18 · btree](https://www.postgresql.org/docs/18/btree.html) · [R030 PG 18 · functions uuid](https://www.postgresql.org/docs/18/functions-uuid.html) · [R033 PG 18 · pgwalinspect](https://www.postgresql.org/docs/18/pgwalinspect.html) · [R039 PG18 B-tree WAL layout](https://raw.githubusercontent.com/postgres/postgres/REL_18_STABLE/src/include/access/nbtxlog.h)

**Related** · [P06 Checkpoint page-image bursts](oltp.md#p06) · [C02 Working set under memory pressure](resources.md#c02) · [D03 Index maintenance overhead](indexes.md#d03)

## D01

### Repeated expensive work

**Look for** · pg_stat_statements, total_exec_time, calls, workload share

Rank complete top-level deltas by aggregate time. A 3 ms lookup at 100/s consumes 1,080 execution seconds in an hour. A single 40 s report may still miss a deadline.

**Alternative or limit.** Elapsed execution includes waits and overlap. Retries, helper statements and nested calls can inflate apparent work per business success.

**Discriminating test.** Reduce round trips for one labeled operation at constant offered rate. Compare completed requests, errors, aggregate work and client tails. A lower call count alone cannot show benefit.

**Evidence** · [R003 PG 18 · pgstatstatements](https://www.postgresql.org/docs/18/pgstatstatements.html) · [R046 PG 18 · monitoring stats](https://www.postgresql.org/docs/18/monitoring-stats.html)

**Related** · [T02 Retries amplify transaction work](transactions.md#t02) · [Q07 Planning dominates execution](plans.md#q07) · [T08 Tiny transactions dominate a batch](transactions.md#t08)

## D02

### Repeated broad scans

**Look for** · seq_tup_read, seq_scan, nested loop, missing index

A large repeated sequential read count coupled with few required rows suggests checking selectivity and the earliest plan node doing excess work. Look at buffers and actual rows times loops.

**Alternative or limit.** Sequential access is often appropriate for a small table or an export. A simultaneous slow query need not be the reader.

**Discriminating test.** Compare selective and broad requests after refreshing statistics in a fixture. Test the specific predicate and join order. If expected rows are broad, revisit the request before adding an index.

**Evidence** · [R046 PG 18 · monitoring stats](https://www.postgresql.org/docs/18/monitoring-stats.html) · [R067 PG 18 · indexes examine](https://www.postgresql.org/docs/18/indexes-examine.html) · [R091 PG 18 · using explain](https://www.postgresql.org/docs/18/using-explain.html)

**Related** · [Q01 Correlated filters mislead the planner](plans.md#q01) · [P05 Foreign key lookup scans child table](oltp.md#p05) · [Q02 Ordered search rejects many rows](plans.md#q02)

## D03

### Index maintenance overhead

**Look for** · index count, write amplification, pg_stat_user_tables, INSERT

Group key and INCLUDE dependencies by table. Compare insert and non-HOT update rates, per-operation WAL and aggregate index size. Include partial predicate applicability and deferred cleanup.

**Alternative or limit.** Fifteen indexes on twenty columns is an inventory fact. Multiplying writes by indexes ignores HOT, predicates and maintenance timing. No native per-index write timer follows from this.

**Discriminating test.** Trial a smaller index set on a copy. Accept only if every protected read meets a predeclared latency budget and write capacity improves at equal correctness. Check rare jobs too.

**Evidence** · [R068 PG 18 · storage hot](https://www.postgresql.org/docs/18/storage-hot.html) · [R070 PG 18 · catalog pg index](https://www.postgresql.org/docs/18/catalog-pg-index.html) · [R065 PG 18 · functions admin · functions admin dbsize](https://www.postgresql.org/docs/18/functions-admin.html#FUNCTIONS-ADMIN-DBSIZE)

**Related** · [P04 Covering index prevents HOT updates](oltp.md#p04) · [D04 No observed index searches](indexes.md#d04) · [D05 Potential duplicate indexes](indexes.md#d05)

## D04

### No observed index searches

[Search counts and physical size](../statistics/index-usage.md) explains why statements, searches, entries and heap fetches need separate denominators.

**Look for** · idx_scan, last_idx_scan, silent index

A zero search delta over a known cycle limits the visible uses of that index on that instance. Check reset epochs, partitions, rare reports, foreign keys, uniqueness and read traffic on replicas.

**Alternative or limit.** One query may perform multiple index searches. A low count can hide an essential lookup or a constraint. A primary has no direct evidence of read-only uses elsewhere.

**Discriminating test.** Include a periodic expensive report and a protected unique path in the workload. Verify that a quiet short interval leaves the dependency unresolved. Compare plans on every relevant reader before a removal trial.

**Evidence** · [R061 PG 18 · monitoring stats · pg_stat_all indexes view](https://www.postgresql.org/docs/18/monitoring-stats.html#MONITORING-PG-STAT-ALL-INDEXES-VIEW) · [R062 PG 19 · monitoring stats · pg_stat_all indexes view](https://www.postgresql.org/docs/19/monitoring-stats.html#MONITORING-PG-STAT-ALL-INDEXES-VIEW) · [R071 PG 18 · catalog pg constraint](https://www.postgresql.org/docs/18/catalog-pg-constraint.html)

**Related** · [D03 Index maintenance overhead](indexes.md#d03) · [S03 Published changes lack replica identity](schema.md#s03) · [Q05 Composite index searches too broadly](plans.md#q05)

## D05

### Potential duplicate indexes

**Look for** · pg_index, duplicate, prefix, INCLUDE

Equal search keys can still differ in uniqueness, predicate, expression, order, opclass, collation, payload, tablespace or purpose. A narrower leading prefix is a separate comparison.

**Alternative or limit.** A time-only path can supply global order that tenant-first keys cannot. An explicit dependency may protect either candidate. Unsupported semantics leave equivalence open.

**Discriminating test.** Create an exact pair and near-matches differing in one property. Compare plans for global and per-tenant reads with one path omitted at a time. Verify enforcement independently.

**Evidence** · [R070 PG 18 · catalog pg index](https://www.postgresql.org/docs/18/catalog-pg-index.html) · [R071 PG 18 · catalog pg constraint](https://www.postgresql.org/docs/18/catalog-pg-constraint.html) · [R095 PG 18 · indexes multicolumn](https://www.postgresql.org/docs/18/indexes-multicolumn.html) · [R114 PG 18 · indexes ordering](https://www.postgresql.org/docs/18/indexes-ordering.html) · [R180 PG 18 · catalog pg depend](https://www.postgresql.org/docs/18/catalog-pg-depend.html)

**Related** · [Q05 Composite index searches too broadly](plans.md#q05) · [Q10 Mixed sort directions force extra work](plans.md#q10) · [P04 Covering index prevents HOT updates](oltp.md#p04)

## D06

### Persistent invalid index

**Look for** · indisvalid, indisready, indislive, pg_stat_progress_create_index

A live, ready but invalid physical index can consume maintenance without being a usable query path. Check build phase, ownership and migration timing.

**Alternative or limit.** A concurrent build, reindex or intentionally staged partition attachment can explain the same state. One snapshot cannot establish persistence.

**Discriminating test.** Follow a successful and a failed fixture build across completion. Inspect the remaining object and any uniqueness behavior. Recheck attachment before treating a parent as abandoned.

**Evidence** · [R070 PG 18 · catalog pg index](https://www.postgresql.org/docs/18/catalog-pg-index.html) · [R072 PG 18 · progress reporting · create index progress reporting](https://www.postgresql.org/docs/18/progress-reporting.html#CREATE-INDEX-PROGRESS-REPORTING) · [R063 PG 18 · ddl partitioning](https://www.postgresql.org/docs/18/ddl-partitioning.html) · [R173 PG 18 · sql createindex](https://www.postgresql.org/docs/18/sql-createindex.html)

**Related** · [S04 Partition index asymmetry](schema.md#s04) · [D03 Index maintenance overhead](indexes.md#d03)
