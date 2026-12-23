# Find an investigation by symptom, signal or ID

[Research index](README.md) · [Data sources](statistics/providers.md) · [Evidence across windows](statistics/intervals.md) · [Product catalog](../docs/check-catalog.md)

Each link opens the mechanism, a competing explanation, a proposed comparison and upstream references. The ID is a join to the planning catalog. It carries no assertion that the check is implemented. No lab outcomes have been recorded.

## Settings and budgets

| ID | Question or symptom | Search terms and fields |
| --- | --- | --- |
| [G01](investigations/settings.md#g01) | Buffer and cache assumptions | shared_buffers, effective_cache_size, pg_settings |
| [G02](investigations/settings.md#g02) | Concurrent memory exposure | work_mem, hash_mem_multiplier, maintenance_work_mem |
| [G03](investigations/settings.md#g03) | Connection headroom | max_connections, reserved_connections, pooling |
| [G04](investigations/settings.md#g04) | Unreachable worker settings | max_parallel_workers_per_gather, autovacuum_worker_slots |
| [G05](investigations/settings.md#g05) | Storage profile assumptions | random_page_cost, effective_io_concurrency, storage profile |
| [G06](investigations/settings.md#g06) | WAL and checkpoint headroom | max_wal_size, checkpoint_timeout, WAL budget |

## Schema state

| ID | Question or symptom | Search terms and fields |
| --- | --- | --- |
| [S01](investigations/schema.md#s01) | Constraint validation outstanding | convalidated, conenforced, NOT VALID |
| [S02](investigations/schema.md#s02) | Routine autovacuum disabled | autovacuum_enabled, reloptions, TOAST |
| [S03](investigations/schema.md#s03) | Published changes lack replica identity | replica identity, relreplident, pubviaroot |
| [S04](investigations/schema.md#s04) | Partition index asymmetry | partition siblings, pg_inherits, ATTACH PARTITION |

## Indexes and workload cost

| ID | Question or symptom | Search terms and fields |
| --- | --- | --- |
| [B01](investigations/indexes.md#b01) | Scattered B-tree writes · UUIDs | UUIDv4, UUIDv7, insertion order, pg_walinspect |
| [D01](investigations/indexes.md#d01) | Repeated expensive work | pg_stat_statements, total_exec_time, calls, workload share |
| [D02](investigations/indexes.md#d02) | Repeated broad scans | seq_tup_read, seq_scan, nested loop, missing index |
| [D03](investigations/indexes.md#d03) | Index maintenance overhead | index count, write amplification, pg_stat_user_tables, INSERT |
| [D04](investigations/indexes.md#d04) | No observed index searches | idx_scan, last_idx_scan, silent index |
| [D05](investigations/indexes.md#d05) | Potential duplicate indexes | pg_index, duplicate, prefix, INCLUDE |
| [D06](investigations/indexes.md#d06) | Persistent invalid index | indisvalid, indisready, indislive, pg_stat_progress_create_index |

## Concurrent OLTP work

| ID | Question or symptom | Search terms and fields |
| --- | --- | --- |
| [P01](investigations/oltp.md#p01) | A waiting migration blocks readers | pg_blocking_pids, ACCESS EXCLUSIVE, lock queue |
| [P02](investigations/oltp.md#p02) | Commits wait for a standby | IPC SyncRep, synchronous_commit, pg_stat_replication |
| [P03](investigations/oltp.md#p03) | Old snapshots prevent cleanup | backend_xmin, backend_xid, xmin, old snapshot |
| [P04](investigations/oltp.md#p04) | Covering index prevents HOT updates | HOT ratio, n_tup_newpage_upd, INCLUDE |
| [P05](investigations/oltp.md#p05) | Foreign key lookup scans child table | foreign key, trigger latency, child scans |
| [P06](investigations/oltp.md#p06) | Checkpoint page-image bursts | wal_fpi, wal_bytes, num_done, full-page images |
| [P07](investigations/oltp.md#p07) | Conditional UPSERT contention | ON CONFLICT DO UPDATE WHERE, transactionid waits |
| [P08](investigations/oltp.md#p08) | Generic plan hurts some tenants | generic_plan_calls, custom_plan_calls, prepared statements |
| [P09](investigations/oltp.md#p09) | Index-only scan visits the heap | Index Only Scan, Heap Fetches, visibility map |

## Query plans and application requests

| ID | Question or symptom | Search terms and fields |
| --- | --- | --- |
| [Q01](investigations/plans.md#q01) | Correlated filters mislead the planner | row estimates, extended statistics, dependencies, MCV |
| [Q02](investigations/plans.md#q02) | Ordered search rejects many rows | Rows Removed by Filter, ORDER BY LIMIT, top N |
| [Q03](investigations/plans.md#q03) | Deep pagination slows down | OFFSET, keyset pagination, Limit |
| [Q04](investigations/plans.md#q04) | Partition pruning misses the target | partition pruning, Subplans Removed, loops |
| [Q05](investigations/plans.md#q05) | Composite index searches too broadly | skip scan, Index Searches, composite keys |
| [Q06](investigations/plans.md#q06) | Materialized CTE prevents filtering | CTE Scan, materialization, temp blocks |
| [Q07](investigations/plans.md#q07) | Planning dominates execution | plans, total_plan_time, ORM, join search |
| [Q08](investigations/plans.md#q08) | Queue workers skip locked jobs | SKIP LOCKED, LockRows, queue starvation |
| [Q09](investigations/plans.md#q09) | Large RETURNING payload | RETURNING, SERIALIZE, wide response |
| [Q10](investigations/plans.md#q10) | Mixed sort directions force extra work | mixed ASC DESC, NULLS FIRST, incremental sort |

## Operations and maintenance

| ID | Question or symptom | Search terms and fields |
| --- | --- | --- |
| [O01](investigations/operations.md#o01) | Connection churn behind a steady count | sessions, numbackends, abandoned connections |
| [O02](investigations/operations.md#o02) | Slow result consumer | ClientWrite, slow consumer, result drain |
| [O03](investigations/operations.md#o03) | Replication slot retains old WAL | pg_replication_slots, restart_lsn, safe_wal_size |
| [O04](investigations/operations.md#o04) | Standby recovery cancels reads | pg_stat_database_conflicts, recovery conflict, replay delay |
| [O05](investigations/operations.md#o05) | Repeated archive failures | pg_stat_archiver, failed_count, archive retries |
| [O06](investigations/operations.md#o06) | GIN pending-list cleanup spikes | GIN fastupdate, pending_pages, pgstatginindex |
| [O07](investigations/operations.md#o07) | Vacuum repeatedly visits indexes | pg_stat_progress_vacuum, index_vacuum_count |
| [O08](investigations/operations.md#o08) | Quiet table nears forced vacuum | relfrozenxid, relminmxid, freeze age, wraparound |
| [O09](investigations/operations.md#o09) | Partition parent statistics lag | ANALYZE, partition parent, stats reset |
| [O10](investigations/operations.md#o10) | Logical replication apply failure | pg_stat_subscription_stats, apply_error_count, logical conflicts |

## Transaction and application boundaries

| ID | Question or symptom | Search terms and fields |
| --- | --- | --- |
| [T01](investigations/transactions.md#t01) | Requests wait in a connection pool | pool acquisition, PgBouncer SHOW POOLS, queue |
| [T02](investigations/transactions.md#t02) | Retries amplify transaction work | 40001, 40P01, retries per success |
| [T03](investigations/transactions.md#t03) | Subtransaction cache overflow | pg_stat_get_backend_subxact, SubtransSLRU, SubtransBuffer |
| [T04](investigations/transactions.md#t04) | Prepared transaction holds locks | prepared transaction, pg_prepared_xacts, PID 0 |
| [T05](investigations/transactions.md#t05) | Advisory lock survives rollback | advisory lock, idle pooled session |
| [T06](investigations/transactions.md#t06) | Sequence approaches exhaustion | pg_sequences, sequence gap, nextval exhaustion |
| [T07](investigations/transactions.md#t07) | Notification backlog | LISTEN, NOTIFY, pg_notification_queue_usage |
| [T08](investigations/transactions.md#t08) | Tiny transactions dominate a batch | commit overhead, WAL sync, batching |

## Measured resource pressure

| ID | Question or symptom | Search terms and fields |
| --- | --- | --- |
| [C01](investigations/resources.md#c01) | Sort or hash spills | temp_blks_written, external sort, hash batches |
| [C02](investigations/resources.md#c02) | Working set under memory pressure | buffer misses, refaults, reclaim, pg_buffercache |
| [C03](investigations/resources.md#c03) | CPU quota pressure | CPU throttling, quota, runnable demand |
| [C04](investigations/resources.md#c04) | Unused capacity across peak periods | rightsizing, representative peaks, working set |
