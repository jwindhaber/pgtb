---
topic: "Which statistics or extension can answer the question?"
tags: [extensions, pg_stat_statements, pg_stat_kcache, preload, permissions, capability]
basis: literature-and-inference
local_trials: none
---

# Which statistics or extension can answer the question?

[Research index](../README.md) · [Investigations](../checks.md) · [Sources](../sources.md) · [Experiment record](../experiments/README.md)

## OBS-01 · Availability has several dimensions

For literal setting names, version-specific fields, roles and missing evidence, use the [PostgreSQL field lookup](fields.md).

A server may have extension control files without SQL objects in this database. An installed extension may require a library at server startup. A readable function may have no identifiable rows for this role. A healthy provider can also be idle while local polling is off. Check [PG current · view pg available extension versions](https://www.postgresql.org/docs/current/view-pg-available-extension-versions.html), [PG current · catalog pg extension](https://www.postgresql.org/docs/current/catalog-pg-extension.html), [PG 18 · view pg settings](https://www.postgresql.org/docs/18/view-pg-settings.html), [PG 18 · runtime config statistics](https://www.postgresql.org/docs/18/runtime-config-statistics.html) and the [role definitions](https://www.postgresql.org/docs/19/predefined-roles.html).

Record package and candidate versions, installed version and schema, membership and dependencies, effective startup state, readable signature, tracking mode, visible population and most recent successful observation separately. Empty output, permission failure and a disabled source have different meanings. A pending restart is not evidence that a library is active.

| Question | Best evidence | What remains if unavailable |
| --- | --- | --- |
| What is running or blocked? | [PG 18 · monitoring stats · pg_stat_activity view](https://www.postgresql.org/docs/18/monitoring-stats.html#MONITORING-PG-STAT-ACTIVITY-VIEW) plus selective [PG 18 · functions info · functions info session](https://www.postgresql.org/docs/18/functions-info.html#FUNCTIONS-INFO-SESSION). Identify backends by server, PID and start time. | Completion counters cannot reconstruct a vanished chain. Blocker lookups have a cost. |
| What executed between samples? | [PG 18 · pgstatstatements](https://www.postgresql.org/docs/18/pgstatstatements.html) with effective query IDs, preload and database-local SQL access. Inspect track, utility scope, planning, max, reset and deallocation. | Database rates and sampled activity. Short statements may be invisible. |
| How much CPU did a statement consume? | [pg_stat_kcache](https://github.com/powa-team/pg_stat_kcache) with matching statement identities, query scope, interval, version and reset boundaries. Separate execution user/system seconds from planning. | Elapsed work and container CPU remain separate. Verify worker accounting. |
| Where did time go? | Data and WAL I/O timing switches are independent. [pg_wait_sampling](https://github.com/postgrespro/pg_wait_sampling) offers a denser wait profile with preload requirements. | Counts and sampled waits. Timing disabled never proves a zero duration. |
| Which pages are resident or underfilled? | [PG 18 · pgbuffercache](https://www.postgresql.org/docs/18/pgbuffercache.html) for shared buffers. [PG 18 · pgstattuple](https://www.postgresql.org/docs/18/pgstattuple.html) for selected relation or GIN diagnostics. Distinguish page walks from targeted metadata. | Buffer traffic, size and dead-row estimates leave current occupancy unresolved. |
| Did the B-tree split? | [PG 18 · pgwalinspect](https://www.postgresql.org/docs/18/pgwalinspect.html) over a small, approved range. See [WAL evidence](../internals/wal-evidence.md). | Order and traffic suggest hypotheses. No direct split count. |
| Would a proposed index be considered? | [HypoPG](https://github.com/HypoPG/hypopg) in an isolated planning session. | Compare real fixture plans. Hypothetical cost predicts no measured gain. |
| Which plan or distribution was seen? | [PG 19 · auto explain](https://www.postgresql.org/docs/19/auto-explain.html) can produce sensitive logs. [Percona pg_stat_monitor](https://docs.percona.com/pg-stat-monitor/) offers separate time buckets and histograms with its own retention. | [Representative plans](plan-evidence.md) and client metrics. Averages cannot establish tails. |

The intended completed-query extension is **pg_stat_statements**. The planner catalog [PG 18 · catalog pg statistic](https://www.postgresql.org/docs/18/catalog-pg-statistic.html) can expose data values. It has a different purpose. The WAL reader is **pg_walinspect**, sometimes recalled as “PGWire inspect”.

## Visibility and ownership

A dedicated observer role helps isolate its own ranking contribution. Cross-role access such as pg_read_all_stats can expose other sessions' SQL. pg_monitor grants more than statistics visibility. Test a restricted observer first. Use qualified objects under a trusted search path, small read-only probes and verified endpoint identity. Avoid raw SQL, arguments, full setting dumps and page payloads in research evidence. Server totals still include observation cost.

A self-managed database extension installation and a cluster startup change have different owners and failure modes. Check [PG 19 · sql createextension](https://www.postgresql.org/docs/19/sql-createextension.html). A lost acknowledgement after a schema change leaves the outcome uncertain until the catalog is re-read. CloudNativePG can manage both preload and installation across databases. See [operator scope](../systems/observer.md).

**Proposed test.** Cross absence, preload-only, installed with tracking off, restricted identity, stale extension schema, timing disabled and enabled with a known workload. Probe independently as each role. A readable but locally unused provider must remain distinguishable from a running source and an enabled diagnostic. Related [capability planning](../../docs/capabilities.md) and [Admin design](../../docs/admin.md).
