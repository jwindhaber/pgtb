# What PGTB can measure

[Plan](README.md) · [Diagnostics](diagnostics.md) · [Validation](validation.md)

The TUI and the offline report should use the same interval records. A user who selects the same time range and filters should get the same numbers, rankings and caveats.

## What belongs to a capture

One target means one database on one PostgreSQL instance at a time. A capture starts with a baseline, so a busy server's prior history contributes nothing to the first ranking. Show current activity and sizes immediately when available. Show *waiting for second sample* for counters. Take a final counter sample on orderly stop when possible.

| Proposed cadence | Sources | Scope and interpretation |
|---|---|---|
| 5 s | `pg_stat_activity`, selective `pg_blocking_pids` | Instantaneous client activity in the target database. Capture workers separately. |
| 30 s | `pg_stat_database`, `pg_stat_statements` and its info view | Filter by database OID. Keep database transactions separate from SQL calls. |
| 30 s | `pg_stat_io`, `pg_stat_wal`, background writer and checkpointer views | **Whole instance**, including other databases and maintenance processes. Never assign these totals to the target database or a single query. |
| 60 s | `pg_stat_user_tables`, `pg_stat_user_indexes`, `pg_statio_user_*` | Relation counters and estimates in the connected database. Use relation OIDs, retain schema and name for display. |
| 30 s, optional | [pg_stat_kcache](https://github.com/powa-team/pg_stat_kcache) execution user/system time | Only comparable, attributable statement entries. Probe plugin compatibility independently. |
| Source resolution, optional | [Infrastructure and workload telemetry](resources.md) | Match server and container identity before using these observations. Preserve reported resolution even when dashboards refresh faster. |
| Start, then 15 min | [Relation size functions](https://www.postgresql.org/docs/18/functions-admin.html#FUNCTIONS-ADMIN-DBSIZE) | Point-in-time bytes. Bound the work per pass, label stale or missing values and compare only repeated measurements of the same object. |

Use short read-only transactions per collection group. Finish each before the next tick. Core statistics can lag until a backend flushes and repeated reads in the same transaction can reuse cached values. Record UTC bounds, server timestamps, monotonic elapsed time, sample duration and completeness per source. Correlating samples across groups is approximate. Never reset server statistics to establish a baseline. See [PostgreSQL statistics collection and visibility](https://www.postgresql.org/docs/18/monitoring-stats.html).

Exclude PGTB's connections from activity by backend identity. Exclude a designated dedicated observation role from SQL rankings by user OID. For a shared role keep the rows and warn that application and observer work cannot be reliably separated. Database and instance totals will include collector work. Measure this effect in the harness.

## Continuity when collection changes

Track a **configuration revision** for each accepted change and a **source generation** for each uninterrupted series with comparable meaning. A revision can change without invalidating every source. Record effective boundaries, reason, requested and achieved cadence, quality and scope in the capture. A report that crosses a change must show which portions contributed.

| Change | Measurement rule |
| --- | --- |
| Display filter, sort or threshold | No new baseline. Recompute from retained facts and show the selected analysis policy. |
| Poll interval alone | Keep the previous compatible sample and use actual elapsed time. Mark a counter interval straddling a revision. It can count once toward the whole period. Exclude it from strict before/after splits unless a clean boundary sample was taken. |
| Newly enabled, paused then resumed, or temporarily unavailable | Open a fresh source generation. For counters take a baseline now. For gauges show the first observation. Never backfill the disabled span. A final poll is optional before voluntary pause and must respect cancellation. |
| Changed query visibility, database-side tracking, collection filter or units | Recheck capability and baseline affected series. Preserve unrelated sources. Do not silently combine different populations in one ranking. |
| Disabled probe or expired focus | Cancel outstanding work within its budget. Record the last covered instant. Mark missing evidence and disable rules needing it. Retain the old facts with their original interpretation. |
| Actual PostgreSQL restart or failover | Reconnect, close the segment and baseline again. Switching an adapter on in PGTB cannot avoid this boundary. |

**Example.** A ten-minute capture enables statements at 10:03 and pauses them at 10:05. Re-enable at 10:08 and finish at 10:10. With clean endpoint samples, statement coverage is four minutes. If 240 calls were observed, display 1 call/s over those four minutes, with six minutes unknown. A missed final sample shortens coverage further. Database throughput can still cover ten minutes.

## From counters to a report

For two comparable observations, compute `Δx = end − start`. Preserve integer and PostgreSQL `numeric` counters losslessly through subtraction. Divide by the **actual elapsed seconds** between sample midpoints. Persist duration with each interval for later replay. Only include complete intervals inside the selected window, display actual bounds and coverage by source, and never scale partial intervals to fit.

| Question | Calculation over valid intervals |
|---|---|
| Which SQL consumed most execution time? | Rank by `ΣΔtotal_exec_time` in ms. Share divides by total captured top-level execution time with the same filters. Summed time can exceed wall time under concurrency. |
| How often and how slowly? | `ΣΔcalls / covered seconds` and `ΣΔtotal_exec_time / ΣΔcalls`. Show counts next to means. Use `ΣΔplans` as the denominator for planning time when enabled. |
| How much database work? | `Σ(Δxact_commit + Δxact_rollback) / covered seconds`. Show rollbacks, deadlocks, temporary bytes and files separately. |
| Did reads miss shared buffers? | `ΣΔblks_read / Σ(Δblks_hit + Δblks_read)`, alongside reads per second. The OS may still serve these reads from memory. |
| Which SQL warrants I/O investigation? | Rank shared blocks read, dirtied and written separately, plus temporary blocks read/written and WAL bytes generated. Convert block counts using the target's block size. Dirty buffers can be written later by another process. |
| What changed in table health? | Show insert/update/delete rates, `ΣΔn_tup_hot_upd / ΣΔn_tup_upd`, sequential tuples read, scans and last maintenance times. Live/dead tuple estimates, active sessions and sizes are gauges. |

Undefined ratios display as unavailable. Sum numerators and denominators before division. Deduplicate elapsed time across simultaneous keys. Do not treat absent keys as zero work unless absence is known. See [database, I/O and relation field definitions](https://www.postgresql.org/docs/18/monitoring-stats.html) and [statement counter definitions](https://www.postgresql.org/docs/18/pgstatstatements.html).

**Worked example.** In 30 seconds one fingerprint moves from 100 calls and 5,000 ms to 120 calls and 6,200 ms. That gives 20 calls, 0.67 calls/s, 1.2 s total and 60 ms/call. If the next 30 seconds add 80 calls and 800 ms, the full minute averages 20 ms/call. A simple average of the two interval means would incorrectly give 35 ms.

## Comparing reads and writes

Keep **execution frequency, elapsed work, per-call time and CPU** as separate axes. For per-key workload contribution divide covered calls by the duration of the selected statement window, including known quiet periods. Also offer a rate over the key's observed lifetime, labeled separately. Show censored or uncertain periods. A query first observed during a ten-hour capture should not appear to run every 30 seconds merely because its only call occurred in the final interval.

| Measure | Interpretation and guardrail |
| --- | --- |
| Statement execution CPU | For a compatible [pg_stat_kcache](https://github.com/powa-team/pg_stat_kcache) version, add deltas in execution user and system CPU seconds. Divide by comparable calls for CPU/call or by covered seconds for average core equivalents. Keep planning separate. |
| Per-write cost | Compare elapsed time, shared reads, dirtied blocks, WAL bytes and full-page images per call. For verified single-purpose operations also divide totals by affected rows if positive. Statement rows can differ from successful business operations because of retries, rollbacks, triggers and conflicts. |
| Table and index change | Track inserts, deletes, updates, HOT and non-HOT updates, index scans and per-index buffer reads and hits. A non-HOT update count is updates minus HOT updates. A read-per-insert ratio needs a positive denominator and aligned coverage. A table's other traffic still contributes. |
| Growth | Use two actual size observations and elapsed time per unchanged object. Flag a rebuild, truncate, relfilenode change, partition move or configuration change. Avoid extrapolating growth from one sample or treating estimated live rows as exact. |
| Concurrent demand | Show completed throughput next to sampled active clients, lock waiters, queue and offered load when supplied. Compare by similar concurrency and batch size. A change in completions alone cannot establish changed capacity. |

Match CPU rows by database, role, query ID and compatible top-level scope. Align collection times and validate independent reset and eviction boundaries. Record extension version and worker accounting limits. If the projection is ambiguous, visibility differs or windows diverge, omit attribution. Do not recover CPU by subtracting guessed waits from elapsed time or allocating pod CPU by query share.

**Attribution boundary.** Statement counters contain no per-index write times or individual query-to-index links. Keep operation type unknown unless supported by workload metadata, a reviewed plan or opt-in SQL inspection. Never classify SQL by its first word alone. See [OLTP evidence levels](oltp.md).

## Query identity and coverage

Use [STAT-01](../knowledge/statistics/statement-counters.md) to test how statement calls relate to client completions and transaction outcomes. Keep these counts separate in the workload fixture.

Fetch eligible counters before ranking. A lifetime top-ten limit can hide every query that became expensive this minute. Prefer the schema-qualified [`pg_stat_statements(false)` function](https://www.postgresql.org/docs/18/pgstatstatements.html) to avoid fetching text. Keep `(dbid, userid, queryid, toplevel)` within the current instance segment. Never merge hidden query IDs into one fingerprint. Label restricted coverage. Keep nested work separate to avoid counting the same execution twice.

Query IDs represent normalized families and can collide or change across upgrades. Execution counters reflect successful execution phases. A long statement can contribute all its time when it finishes. Calls are neither a trace of every request nor a count of committed transactions. Cumulative means, minima and maxima cannot be subtracted to recover interval latency distributions. Omit interval p95 and p99 without a separate distribution source. [PostgreSQL describes these grouping and completion semantics](https://www.postgresql.org/docs/18/pgstatstatements.html).

### When to discard a delta

| Evidence | Decision |
|---|---|
| Reconnect, changed server identity, postmaster start, recovery role or database OID | Open a fresh segment. Preserve history and annotate the boundary. A stable service address can point to a different server. |
| Changed source `stats_reset`, changed statement `stats_since`, decreased cumulative counter or replaced relation | Discard the affected comparison, record the reason and rebaseline that source or key. Leave unrelated sources intact. |
| New statement after a complete baseline | Count from zero if its `stats_since` falls unambiguously after the prior scan ended, or complete consecutive scans prove prior absence with stable visibility and no evictions or resets. Otherwise baseline it. |
| Increased `pg_stat_statements_info.dealloc` | Flag potentially missing SQL across the instance. Retain comparable surviving rows with unchanged `stats_since`. Without per-entry timestamps, suppress ambiguous deltas for that interval. |
| Timeout, incomplete scan, omitted tick or changed permissions | Mark a gap for that source. Start with a new complete baseline. Do not publish a partial ranking as complete. |

Read statement reset and eviction metadata before and after the scan to detect races. Report covered seconds, planned and successful samples, reset events, missing intervals and reasons. A selective reset followed by enough new work can escape detection when per-object timestamps are absent. [Single-object resets exist](https://www.postgresql.org/docs/18/monitoring-stats.html), so label this limitation explicitly.

See the [case-to-source map](evidence-map.md) for conditional probes and data that PostgreSQL cannot supply. In particular, keep pool acquisition time, business attempts, SQLSTATE classes and result bytes distinct from database counters.

## Short investigations

Offer a bounded investigation with a named table, index or workload group alongside the ordinary duration-based capture. Use the same baselines and coverage checks. Stop at the first time, workload or resource limit, record actual activity, and allow a final flush interval for cumulative statistics. A target of 500 inserts never implies 500 executions or exactly 500 committed rows.

- **Always available when permitted.** Rank tables by insert volume and non-HOT updates. Compare index buffer traffic with write activity. For PostgreSQL 16+, compute same-page non-HOT updates as updates minus HOT updates minus new-page updates. Preserve all three counts.
- **Incident-specific probes.** On relevant waits, inspect a bounded lock chain or synchronous replication state. For suspected cleanup delays inspect transaction horizons, prepared transactions and slot horizons separately. Record scope and age. See [nine OLTP playbooks](patterns.md).
- **Optional operator evidence.** Accept [bounded B-tree aggregates](btree.md) with source version, physical identity, interval, event counts, completeness and layout validation. Keep them distinct from estimated correlations. Never interpolate leaf events across time or infer query identity from a WAL record.

## What activity samples mean

At each successful tick count visible active client backends, grouped by wait type and event. Keep idle-in-transaction ages and blockers separately. Within a fixed cadence, average active sessions over valid ticks including quiet ticks. Across cadences, weight each observation by its represented duration, capped at its scheduled interval, clipped to the selected window and cut off at changes or gaps. Never extend a stale value through a pause. Divide the weighted sum by covered seconds. Use the same time weights for active and waiting backend counts when computing wait shares. For example, five minutes averaging two active clients and five minutes averaging six yield four clients even if the second half polls five times faster. Keep raw sample counts separately. Missing ticks reduce coverage. A null wait event means no reported wait, which cannot prove CPU use. Short waits can be missed. Resolve only a bounded set of observed lock waiters because [blocker lookups briefly require exclusive access to shared lock-manager state](https://www.postgresql.org/docs/18/functions-info.html#FUNCTIONS-INFO-SESSION). See [activity states and wait events](https://www.postgresql.org/docs/18/monitoring-stats.html#MONITORING-PG-STAT-ACTIVITY-VIEW).

## Version checks for the harness

Start with PostgreSQL 18. Probe actual columns and privileges as well as server major version, since the installed extension can lag the server. Keep unavailable cells distinct from valid zeroes. If I/O timing is disabled or inconsistent, retain counts and mark time unavailable or partial. Check WAL timing independently.

| Server | Expected differences to exercise |
|---|---|
| [18](https://www.postgresql.org/docs/18/monitoring-stats.html#MONITORING-PG-STAT-IO-VIEW) | Delta `read_bytes`, `write_bytes` and `extend_bytes` by backend type, object and context. Keep WAL I/O separate from relation I/O and WAL generation. Use checkpointer `num_done` for completed checkpoints. |
| [16](https://www.postgresql.org/docs/16/monitoring-stats.html) | Multiply operation deltas by each row's `op_bytes`. Checkpoints reside in `pg_stat_bgwriter`, WAL writes and syncs in `pg_stat_wal`. [Statement data](https://www.postgresql.org/docs/16/pgstatstatements.html) lacks per-entry start times and combines data-file timings. |
| [17](https://www.postgresql.org/docs/17/monitoring-stats.html) | Same byte conversion as 16. Separate `pg_stat_checkpointer`. Scheduled and requested counts can include skipped checkpoints. [Statement data](https://www.postgresql.org/docs/17/pgstatstatements.html) adds `stats_since` and separates shared and local block timings. |
| [19](https://www.postgresql.org/docs/19/monitoring-stats.html) | Exercise the 18 byte path. Optional `pg_stat_lock` counts only successful acquisitions after waiting longer than `deadlock_timeout`. [Generic and custom plan call counts](https://www.postgresql.org/docs/19/pgstatstatements.html) are optional. |

Acceptance fixtures should replay the worked example, an idle interval, a new one-shot query, a previously insignificant query becoming dominant, a reset with a higher ending counter, eviction, masked IDs, a missed tick and failover. A second database generating WAL should move the instance chart without appearing in the target's SQL list.
