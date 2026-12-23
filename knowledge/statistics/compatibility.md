---
topic: "Which measurements change across PostgreSQL versions?"
tags: [postgresql-16, postgresql-17, postgresql-18, postgresql-19, pg_stat_io, checkpointer]
basis: literature-and-inference
local_trials: none
---

# Which measurements change across PostgreSQL versions?

[Research index](../README.md) · [Investigations](../checks.md) · [Sources](../sources.md) · [Experiment record](../experiments/README.md)

**Reference matrix.** Documentation describes the upstream server and extension releases. Verify actual columns, function signatures, extension versions, visibility and tracking on each target. None of these combinations has a local qualification result.

| Major | I/O and checkpoint interpretation | Statement evidence | References |
| --- | --- | --- | --- |
| 16 | Convert each eligible operation count using that row's op_bytes. Checkpoint fields share pg_stat_bgwriter. WAL write and sync counters live in pg_stat_wal. | Combined file timings and no per-entry stats_since. Eviction makes continuity harder. | [PG 16 · monitoring stats](https://www.postgresql.org/docs/16/monitoring-stats.html) · [PG 16 · pgstatstatements](https://www.postgresql.org/docs/16/pgstatstatements.html) |
| 17 | Same row-wise byte conversion. Dedicated pg_stat_checkpointer. Scheduled and requested counters can include skipped work. | Per-entry stats_since and separate local and shared timing fields in the matching extension. | [PG 17 · monitoring stats](https://www.postgresql.org/docs/17/monitoring-stats.html) · [PG 17 · pgstatstatements](https://www.postgresql.org/docs/17/pgstatstatements.html) |
| 18 | Use read_bytes, write_bytes and extend_bytes deltas when available. Separate WAL I/O from relation I/O. num_done counts completed checkpoints. | Check the installed statement projection. Keep min/max reset times distinct from the ordinary epoch. | [PG 18 · monitoring stats](https://www.postgresql.org/docs/18/monitoring-stats.html) · [PG 18 · pgstatstatements](https://www.postgresql.org/docs/18/pgstatstatements.html) |
| 19 | Check the byte columns directly. pg_stat_lock counts successful acquisitions after waiting beyond deadlock_timeout. It misses other waits. | Probe generic_plan_calls and custom_plan_calls. Neither maps a parameter to the chosen plan. | [PG 19 · monitoring stats](https://www.postgresql.org/docs/19/monitoring-stats.html) · [PG 19 · pgstatstatements](https://www.postgresql.org/docs/19/pgstatstatements.html) |

## IO-01 · Byte attribution

Group pg_stat_io by backend type, object and context before deriving rates. A missing operation is different from zero activity. PostgreSQL blocks, pg_stat_io operation units and WAL bytes need explicit unit labels. For statement block counts use the target block size. WAL generated, bytes issued by an I/O path and physical device traffic describe different stages. Dirtying a page can precede its later write by another backend.

A statistical row for a client backend class is still instance-wide. It cannot supply a query's physical I/O cost. A hot OS page can satisfy a PostgreSQL buffer miss. Compare [device telemetry](../systems/resource-evidence.md) and [short write investigations](../internals/wal-evidence.md).

## Other version traps

- [O07](../investigations/operations.md#o07) compares vacuum progress. Check tuple versus byte capacities in [PG 16 · progress reporting](https://www.postgresql.org/docs/16/progress-reporting.html) and [PG 18 · progress reporting](https://www.postgresql.org/docs/18/progress-reporting.html).
- [O10](../investigations/operations.md#o10) separates initial table synchronization from apply. PG18 uses sync_error_count and PG19 uses sync_table_error_count. Cross-check field presence.
- [Q05](../investigations/plans.md#q05) depends on B-tree skip scan. Contrast [PG 17 · indexes multicolumn](https://www.postgresql.org/docs/17/indexes-multicolumn.html) with [PG 18 · indexes multicolumn](https://www.postgresql.org/docs/18/indexes-multicolumn.html). [Q09](../investigations/plans.md#q09) has an output-conversion experiment in [PG 17 · sql explain](https://www.postgresql.org/docs/17/sql-explain.html).
- [S01](../investigations/schema.md#s01) needs actual enforcement metadata. Treat a missing field as an unsupported distinction. See [PG 18 · catalog pg constraint](https://www.postgresql.org/docs/18/catalog-pg-constraint.html) and [PG 18 · sql altertable](https://www.postgresql.org/docs/18/sql-altertable.html).

**Proposed test.** On each disposable major capture field names, types, declared units and available privileges. Vary one source at a time. Compare direct readings with an independently computed byte total and an idle control. A correct total with incorrect scope still fails interpretation. Check the [upstream support policy](https://www.postgresql.org/support/versioning/) separately from feature availability.
