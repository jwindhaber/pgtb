# Find the evidence behind a PostgreSQL field

[Research index](../README.md) · [Investigations](../checks.md) · [Provider choices](providers.md) · [Version differences](compatibility.md)

Use this reverse lookup when a snapshot, report or issue mentions a specific field. Names are search keys. Check the actual server major, SQL objects and visibility first. Cadences and sample budgets belong to the [measurement plan](../../docs/measurement.md) and [evidence map](../../docs/evidence-map.md).

## What could the observer actually see?

| Search keys | Scope and interpretation | Follow |
| --- | --- | --- |
| `server_version_num`, `pg_settings`, `pending_restart`, `pg_read_all_settings` | Server major and effective observer-session settings. The pending flag does not reveal the future value. Visibility of the setting origin can be restricted. | [Setting metadata](https://www.postgresql.org/docs/current/view-pg-settings.html) · [Tuning assumptions](../configuration/pgtune.md) |
| `track_counts`, `track_activities`, `track_io_timing`, `track_wal_io_timing` | Collection of counts, live activities, data I/O timing and WAL timing have separate prerequisites. Missing timing cannot be interpreted as zero latency. | [Statistics configuration](https://www.postgresql.org/docs/18/runtime-config-statistics.html) · [OBS-01](providers.md) |
| `shared_preload_libraries`, `compute_query_id`, `pg_stat_statements.track`, `track_utility`, `track_planning` | Check preload, effective identifier provider, captured statements, nesting and planning separately. Probe the installed extension version and schema. | [Statement setup and visibility](https://www.postgresql.org/docs/18/pgstatstatements.html) · [Q07](../investigations/plans.md#q07) |
| `pg_statistic`, `pg_stats`, `auto_explain` | Planner distributions can reveal column values. Plan logs can contain arguments. Neither is required to count statement calls. | [Planner catalog](https://www.postgresql.org/docs/18/catalog-pg-statistic.html) · [Plan logging](https://www.postgresql.org/docs/19/auto-explain.html) · [Plan evidence](plan-evidence.md) |

## What is the denominator?

| Search keys | Unit and caveat | Follow |
| --- | --- | --- |
| `pg_stat_statements(false)`, `pg_stat_statements_info.dealloc`, `stats_since` | Omit representative SQL. Compare calls, plans and execution time by database, role, query ID and nesting level. Check reset and eviction boundaries before and after the scan. | [Statement counters](https://www.postgresql.org/docs/18/pgstatstatements.html) · [DELTA-01](intervals.md) |
| `pg_stat_database`, `xact_commit`, `xact_rollback`, `blks_read`, `blks_hit` | Per database. Sum transaction deltas per covered second. Shared buffer miss fraction is reads divided by hits plus reads, using deltas and a positive denominator. These counts include observer work. | [Database statistics](https://www.postgresql.org/docs/18/monitoring-stats.html) · [STAT-01](statement-counters.md) |
| `pg_stat_io`, `op_bytes`, `read_bytes`, `write_bytes`, `extend_bytes` | Instance totals by backend type, object and context. The conversion changes across versions. Avoid mixing generated WAL with WAL I/O. | [PG16 operation units](https://www.postgresql.org/docs/16/monitoring-stats.html#MONITORING-PG-STAT-IO-VIEW) · [PG18 bytes](https://www.postgresql.org/docs/18/monitoring-stats.html#MONITORING-PG-STAT-IO-VIEW) · [IO-01](compatibility.md) |
| `pg_stat_user_tables`, `n_tup_upd`, `n_tup_hot_upd`, `n_tup_newpage_upd` | In a comparable interval, subtract HOT and moved-page update deltas from all updates to estimate same-page non-HOT work. Negative residuals require investigation. | [HOT-01](../internals/heap-only-updates.md) · [P04](../investigations/oltp.md#p04) |
| `pg_stat_user_indexes`, `pg_statio_user_*`, `idx_scan`, `pg_buffercache` | Per-object search and buffer counts answer different questions from a current residency sample. None measures per-index write latency. | [PG19 buffer cache](https://www.postgresql.org/docs/19/pgbuffercache.html) · [USE-01 and SPACE-01](index-usage.md) |

## Which focused investigation could settle it?

| Search keys | Interpretation and scope | Follow |
| --- | --- | --- |
| `ACCESS SHARE`, `ACCESS EXCLUSIVE`, `pg_blocking_pids` | A waiting exclusive request can hold up new readers. Capture lock queue and backend identity while the incident exists. | [P01](../investigations/oltp.md#p01) · [T04](../investigations/transactions.md#t04) |
| `pg_replication_slots`, `wal_status`, `restart_lsn`, `xmin`, `catalog_xmin` | WAL retention, row cleanup and catalog cleanup have distinct horizons. A slot can affect more than one. | [Slot fields](https://www.postgresql.org/docs/18/view-pg-replication-slots.html) · [P03](../investigations/oltp.md#p03) · [O03](../investigations/operations.md#o03) |
| `age(relfrozenxid)`, `mxid_age(relminmxid)` | Transaction ID and multixact age require separate limits. Include TOAST. | [O08](../investigations/operations.md#o08) |
| `fillfactor`, `pgstatindex`, `pg_stat_scan_tables` | Free space affects splits. A page inspection describes current structure and may disturb the cache. Check the specific function's cost and privileges before considering it. | [B-tree fillfactor](https://www.postgresql.org/docs/18/sql-createindex.html#SQL-CREATEINDEX-STORAGE-PARAMETERS) · [PG19 inspection functions](https://www.postgresql.org/docs/19/pgstattuple.html) · [BT-01](../internals/btree-locality.md) |
| `pg_relation_filenode`, `pg_get_wal_block_info`, `start_lsn`, `end_lsn`, `INSERT_LEAF`, `pg_read_server_files` | Confirm physical identity and range before classification. One event can have multiple references. Omitting block payloads does not remove the need for operator authorization or a byte limit. | [WAL block inspection](https://www.postgresql.org/docs/18/pgwalinspect.html) · [WAL-01 and WAL-02](../internals/wal-evidence.md) |

A later probe cannot recover a vanished blocker, a missed interval or a recycled WAL range. Record when evidence started and what remains unknown.
