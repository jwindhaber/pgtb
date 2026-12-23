---
topic: "How much are indexes used, and where do the bytes live?"
tags: [idx_scan, idx_tup_read, idx_tup_fetch, TOAST, tablespace, pg_relation_size]
basis: literature-and-inference
local_trials: none
---

# How much are indexes used, and where do the bytes live?

[Research index](../README.md) · [Investigations](../checks.md) · [Sources](../sources.md) · [Experiment record](../experiments/README.md)

## USE-01 · Searches, rows and calls use different units

Read [PG 18 · monitoring stats · pg_stat_all indexes view](https://www.postgresql.org/docs/18/monitoring-stats.html#MONITORING-PG-STAT-ALL-INDEXES-VIEW) and [PG 19 · monitoring stats · pg_stat_all indexes view](https://www.postgresql.org/docs/19/monitoring-stats.html#MONITORING-PG-STAT-ALL-INDEXES-VIEW) with the [counter continuity rules](intervals.md). Interpret only comparable changes per physical relation. The PostgreSQL 19 index view documents an object-level stats_reset. Probe for it before relying on it. A later last_idx_scan reflects transaction stop time and is not an exact timestamp of a query starting.

| Observation | Supported interpretation | What it cannot establish |
| --- | --- | --- |
| idx_scan rises by ten | Index search activity. A list of values or skip scan can perform repeated searches within one execution. | Ten distinct statements or the fraction of all SQL that used the index |
| idx_tup_read rises with no corresponding index idx_tup_fetch | Index entries were returned. A bitmap path may count heap fetches at table scope, or an index-only path may avoid them. | A useless index, zero heap activity or ten wasted reads |
| pg_statio_user_indexes shows reads | Traffic missed PostgreSQL buffers for this index. | A physical disk read, a specific writer or one query's latency |
| No change during a short run | No counted usage in the verified interval on this server. | Absence of rare, replica, constraint or future use |

**Proposed check.** Verify actual plans for simple, bitmap and index-only variants. Record table and index counters independently and allow statistics to settle. If the desired plan is absent, mark that branch inconclusive. Confirm several searches within a single request before using it as a counterexample. See [D04](../investigations/indexes.md#d04), [Q05](../investigations/plans.md#q05) and [P09](../investigations/oltp.md#p09).

## SPACE-01 · Two ways of accounting for size

**By logical table.** [PG 18 · functions admin · functions admin dbsize](https://www.postgresql.org/docs/18/functions-admin.html#FUNCTIONS-ADMIN-DBSIZE) defines pg_total_relation_size as pg_table_size plus pg_indexes_size. The former table component already includes TOAST. For 600 MiB of table storage and 900 MiB of attached indexes, the total is 1,500 MiB and the index share is **60%**. The ratio to table bytes is **150%**. Always state the denominator. One number cannot establish the read/write trade-off.

**By tablespace.** Resolve each physical object's reltablespace, falling back from zero to the database's dattablespace. Count its forks once using pg_relation_size with the appropriate main, free space, visibility and initialization forks. The one-argument form covers the main fork only. Attribute TOAST and its indexes consistently. Never add those bytes again to an already inclusive table figure. An index can have a different placement from its table. A cluster-wide pg_tablespace_size includes other databases and does not report free device capacity. See [PG 18 · catalog pg class](https://www.postgresql.org/docs/18/catalog-pg-class.html), [PG 18 · catalog pg database](https://www.postgresql.org/docs/18/catalog-pg-database.html), [PG 18 · functions admin](https://www.postgresql.org/docs/18/functions-admin.html) and [PG 18 · ddl partitioning](https://www.postgresql.org/docs/18/ddl-partitioning.html).

**Proposed reconciliation.** Use a quiet disposable fixture with large out-of-line values, two partitions and separately placed indexes. Compare component sums to an independently read total. Aggregate physical leaves once and retain virtual parents as labels. Track file replacement, truncation, moves, object scope and sample ages. A live set of size calls can race growth. A sample taken before a rebuild is a weak baseline for extrapolation. Compare [D03](../investigations/indexes.md#d03) with [container pressure](../systems/resource-evidence.md).
