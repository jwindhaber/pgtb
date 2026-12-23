# Ten OLTP incidents beyond query performance

[Plan](README.md) · [Earlier OLTP cases](patterns.md) · [Measurement rules](measurement.md) · [Validation lab](validation.md)

**First decide which server can see the symptom.** A primary cannot report all standby cancellations or subscriber errors. Keep each target's identity, role, time window and coverage beside its findings. A missing target means unknown. Use short captures to identify an event or current exposure. Establish recurring harm with representative history and application evidence.

The tests below belong in disposable fixtures. Use synthetic replay for risky conditions, enforce the lab's storage budget and leave production settings, slots and data untouched.

## Client behavior

### O01 · Stable connection counts hide rapid turnover

**Short capture.** Compare [`pg_stat_database` session starts](https://www.postgresql.org/docs/18/monitoring-stats.html) per second and per 1,000 transactions against sampled `numbackends`. Show abandoned, fatal and operator-terminated sessions separately. A steady 20 connections can hide hundreds of replacements per minute. Server sessions may be pooled. PostgreSQL cannot count every application checkout. Deployments and short batch jobs can explain a burst.

**Test.** Run the same 500 requests at the same offered rate with a fresh connection per request and with reuse. Compare client connection time, total request time and SQL execution time. Check pool churn first if only connection time improves.

### O02 · The database waits for the reader

**Live.** Count active backend observations in [`ClientWrite`](https://www.postgresql.org/docs/18/monitoring-stats.html) by visible query ID. Repeated samples show difficulty sending output. Check result bytes, client consumption time and network telemetry. A legitimate export, slow proxy or saturated network can look alike. A brief wait can disappear between samples.

**Test.** Stream the same bounded result to a fast client and a deliberately throttled reader. Compare time to first row, time to drain and wait samples. If draining dominates, test smaller projections or bounded batches. For server output conversion costs see [query case Q09](query-patterns.md).

## Replication and recovery

### O03 · A connected consumer keeps old WAL pinned

**One snapshot, then a trend.** On the primary, rank [replication slots](https://www.postgresql.org/docs/18/view-pg-replication-slots.html) by current WAL position minus valid `restart_lsn`. Show active status, `wal_status`, `safe_wal_size` and actual WAL volume headroom separately. An active consumer can lag. Slots overlap, so never sum their distances as disk usage. Null safe size can mean unlimited retention or a lost slot. A long logical transaction can delay restart advancement despite acknowledgements.

**Test.** Replay two snapshots where acknowledgement advances but restart stays fixed, then a third where it catches up. Verify that only persistent exposure escalates unless measured space or slot availability is already critical.

### O04 · Read-only requests fail during recovery

**One interval on the standby.** Break down [`pg_stat_database_conflicts`](https://www.postgresql.org/docs/18/monitoring-stats.html) deltas by snapshot, lock, buffer pin and other causes. Compare application errors and replay delay. [Standby delay limits](https://www.postgresql.org/docs/18/hot-standby.html) budget WAL replay delay across conflicts. Even a short query can be canceled. Client timeouts alone cannot establish a recovery conflict.

**Test.** With standby feedback disabled in a replicated fixture, hold a standby snapshot while updating and vacuuming the corresponding primary rows. Compare cancellations and replay progress with shorter read transactions. Check primary cleanup costs before considering feedback.

### O05 · Archive retries threaten space despite healthy replication

**One interval can reveal retries.** When archiving is expected, compare [archived and failed attempt deltas](https://www.postgresql.org/docs/18/monitoring-stats.html), last success and failure times, completed WAL segments, archive destination status and free space. Repeated attempts can concern one file. Quiet traffic can leave an old success timestamp. Some [archiver process failures](https://www.postgresql.org/docs/18/continuous-archiving.html) bypass the counters, so check logs. Successful streaming alone cannot establish archive completeness.

**Test.** Replay an idle interval, then repeated failures on one segment while space falls, followed by recovery. Verify that retries do not become a fabricated count of missing files.

## Index and table maintenance

### O06 · A GIN index periodically slows one unlucky writer

**Conditional.** On a selected GIN index inspect `fastupdate` and the effective pending-list limit. With explicit access to [`pgstatginindex` from pgstattuple](https://www.postgresql.org/docs/18/pgstattuple.html), track pending pages and tuples. A sudden drop near a latency spike suggests [pending-list cleanup](https://www.postgresql.org/docs/18/gin.html). Background maintenance can also drain it. A short capture may miss the entire cycle.

**Test.** Insert equal batches of tagged documents into matched fixtures with two pending-list limits. Compare client tail latency, search time and cleanup timing. A larger pending list can also slow searches.

### O07 · One vacuum repeatedly revisits indexes

**Live during vacuum.** Read phase and `index_vacuum_count` in [`pg_stat_progress_vacuum`](https://www.postgresql.org/docs/18/progress-reporting.html). Two completed cycles within one operation prove repeated passes. Compare dead-item storage with capacity, respecting [16's tuple units](https://www.postgresql.org/docs/16/progress-reporting.html) versus byte fields where available. A high count can reflect an unusual purge. Confirm maintenance time and I/O impact before proposing more memory.

**Test.** Vacuum equally churned indexed tables with two bounded session maintenance memory settings. Compare completed cycles and runtime using verbose fixture output. If both fit in one pass, retain that negative result. Account for simultaneous workers before extrapolating.

### O08 · A quiet relation approaches forced vacuum

**One inventory pass.** Rank tables and TOAST relations separately by `age(relfrozenxid)` and `mxid_age(relminmxid)` against effective [freeze limits](https://www.postgresql.org/docs/18/routine-vacuuming.html). Check database ages and active vacuum progress. Few dead tuples can coexist with old IDs. The forced-vacuum threshold is distinct from exhaustion. Transaction and multitransaction ages advance at different rates.

**Test.** Replay a quiet table with increasing age, first with a vacuum that advances its horizon and then with repeated failed maintenance. Verify separate escalation paths without generating millions of transactions.

### O09 · Fresh partitions hide stale parent statistics

**One pass can flag risk.** Compare partition loads, attachments and child analysis times with the parent's last manual analysis. [Autovacuum skips partitioned parents](https://www.postgresql.org/docs/19/routine-vacuuming.html). A missing timestamp after statistics reset proves little. Distribution can stay stable, and a query confined to one partition may be unaffected.

**Test.** Add a skewed partition after analyzing the parent. Analyze children only, then refresh parent statistics. Compare row estimates and timing for the same cross-partition operation. If quality improves, tie parent maintenance to material distribution changes.

## Logical subscribers

### O10 · One conflicting row stalls later changes

**One subscriber interval.** Check [`pg_stat_subscription_stats`](https://www.postgresql.org/docs/18/monitoring-stats.html) apply errors, available conflict counts, `pg_stat_subscription` worker state and independent delivery progress. Keep initial synchronization errors separate. The column changes from `sync_error_count` to [`sync_table_error_count` in 19](https://www.postgresql.org/docs/19/monitoring-stats.html). The same event can increment both conflict and error counts. Some [missing-row conflicts](https://www.postgresql.org/docs/18/logical-replication-conflicts.html) skip a change without stopping replay. Ask the operator to confirm the error class from logs without importing row values.

**Test.** Introduce a duplicate subscriber key in a disposable pair, publish the conflicting insert and then a marker transaction. Verify that delivery stalls and resumes after fixture reconciliation. Never automatically skip transactions.
