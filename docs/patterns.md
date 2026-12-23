# Nine OLTP problems worth testing

[Plan](README.md) · [Evidence and ranking](diagnostics.md) · [OLTP comparisons](oltp.md) · [Lab](validation.md)

Use the first few minutes to narrow the investigation. **Show a live blocker immediately.** For cumulative signals, wait for a valid interval and show counts alongside rates. A short run can catch an event or establish a mechanism worth testing. It may miss intermittent waits, whole checkpoint cycles or delayed cleanup.

The order below reflects the strength and availability of evidence. Within each group, prioritize missed service budgets, then affected requests and measured excess work. Missing privileges, hidden IDs or absent plans should leave an explicit unknown. All comparison tests belong in disposable fixtures or approved staging environments. PGTB remains a passive observer.

| What the operator sees | First check | What a short capture can establish |
| --- | --- | --- |
| Reads suddenly queue behind a release | 1 · Blocking chain | A sampled chain, even if the migration has yet to acquire its lock |
| Commit latency rises across unrelated tables | 2 · Replica acknowledgement | The observed wait type and associated standby state |
| Updates generate dead rows despite vacuum | 3 · Old snapshots | A possible cleanup horizon. Confirm persistence across maintenance cycles. |
| Updates get slower after adding a read index | 4 · HOT eligibility and 9 · Heap visits | Update mix from native counters, actual heap visits only from a linked plan |
| A small parent-table cleanup takes minutes | 5 · Child lookup | A catalog gap. Confirm the parent operation independently. |
| WAL volume oscillates under steady load | 6 · Page images | One burst. Wait for several cycles before calling it periodic. |
| Writers stall while changing almost nothing | 7 · Conflict locks | Waiting writers. Ask the application to confirm conflict behavior. |
| A few tenants report latency spikes | 8 · Plan selection | A workload lead only, unless the application supplies per-class evidence |

For 28 additional cases see [query plans](query-patterns.md), [operations](operations-patterns.md) and [transactions](transaction-patterns.md). Use the [evidence map](evidence-map.md) to choose which data to gather during a live run.

## Start with live incidents

These investigations need visibility into other sessions. Full SQL text is unnecessary. Preserve the instance, backend start time and PID with each observation so a reused PID cannot join unrelated incidents.

### 1. A waiting migration stalls ordinary reads

**Observe.** A holds an `ACCESS SHARE` lock. B requests `ACCESS EXCLUSIVE` for a schema change. New reader C waits behind B even though A and C are compatible. For sampled lock waiters only, budget calls to [pg_blocking_pids](https://www.postgresql.org/docs/18/functions-info.html) and inspect requested and granted [lock modes](https://www.postgresql.org/docs/18/explicit-locking.html). Show A → B → C, blocked client count and capture time. B can block others while waiting. PID zero can represent a prepared transaction.

**Test.** Reproduce the three sessions. Give B a short migration-specific lock timeout. If C proceeds after B times out while A stays open, review the migration window and retry policy. If C still waits, inspect other blockers. Never end sessions automatically.

### 2. Commits wait for a standby

**Observe.** On the primary, repeated [IPC / SyncRep waits](https://www.postgresql.org/docs/18/monitoring-stats.html) indicate backends awaiting remote confirmation. The identically named LWLock event concerns internal synchronization. Check which standbys are synchronous or quorum candidates in `pg_stat_replication`. Compare write, flush and replay lag with the application's actual [commit policy](https://www.postgresql.org/docs/18/runtime-config-wal.html). Replay delay matters directly for `remote_apply`. The observer's own setting may differ.

**Test.** In a replicated lab, vary only the acknowledgement path's network delay while holding durability and workload constant. Compare commit latency and wait samples. If latency follows local WAL flush time instead, investigate primary storage. An idle asynchronous replica falling behind is weak evidence.

### 3. Vacuum runs but old rows remain

**Observe.** Rank old transaction IDs and snapshot horizons by transaction age using `backend_xid` and `backend_xmin`. Show wall-clock age separately. Check [prepared transactions and vacuum horizons](https://www.postgresql.org/docs/18/routine-vacuuming.html) and [slot xmin](https://www.postgresql.org/docs/18/view-pg-replication-slots.html). A slot's `catalog_xmin` concerns catalog rows. An idle session without a relevant horizon and a growing dead-row estimate alone cannot establish blocked cleanup.

**Test.** Hold a repeatable-read snapshot after reading the fixture. Update rows elsewhere, vacuum and inspect the count of dead tuples that cannot yet be removed. Release the snapshot and repeat vacuum. If the count persists, check other horizons and ongoing writes. File shrinkage is a poor success criterion. Ordinary vacuum makes space available for reuse.

## Investigate with counters and catalogs

### 4. A covering index makes updates more expensive

The [HOT-01 experiment](../knowledge/internals/heap-only-updates.md) separates the effect of changing an included value from the effect of running out of space on the heap page.

**Observe.** Split 10,000 updates into 2,000 HOT, 500 moved to new pages and 7,500 same-page non-HOT updates. Compute that last group by subtracting both other deltas from total updates. Reject inconsistent intervals. [PostgreSQL 16](https://www.postgresql.org/docs/16/monitoring-stats.html) through [19](https://www.postgresql.org/docs/19/monitoring-stats.html) expose `n_tup_newpage_upd`. A large same-page remainder motivates checking changed indexed columns, including payload columns. Moving pages alone disqualifies HOT even without such changes. [Summarizing indexes have special treatment](https://www.postgresql.org/docs/18/storage-hot.html).

**Test.** Update a frequently changed payload with and without its inclusion in an otherwise identical index. Compare HOT fraction, WAL per update and covered read latency. If most versions still move pages, test more free page space separately.

### 5. Deleting a parent scans a much larger child table

**Observe.** Match [foreign key columns](https://www.postgresql.org/docs/18/catalog-pg-constraint.html) against usable child indexes. Screen for all equality columns among the leading B-tree keys in any order. Included columns do not qualify. Review partial predicates, other methods and individual partitions separately. PostgreSQL [does not automatically index the referencing side](https://www.postgresql.org/docs/18/ddl-constraints.html#DDL-CONSTRAINTS-FK). Bursts of child scans during known parent deletes or key changes strengthen the hypothesis. Unrelated reports can produce the same counters.

**Test.** Delete an unreferenced parent from equivalent fixtures with and without the candidate child index. Compare trigger time, child scans and buffers. Repeat with representative fan-out and the actual referential action. Cascading writes can dominate even with an efficient lookup.

### 6. The same updates suddenly generate more WAL

**Observe.** Check whether WAL bytes and full-page image counts rise together at comparable write volume. The [first change to a page after a checkpoint](https://www.postgresql.org/docs/18/wal-configuration.html) can log a page image. Use the same scope for numerator and denominator. Cluster WAL includes other databases. On [16](https://www.postgresql.org/docs/16/monitoring-stats.html) inspect `pg_stat_bgwriter`, on [17](https://www.postgresql.org/docs/17/monitoring-stats.html) onward `pg_stat_checkpointer`. Prefer `num_done` on [18](https://www.postgresql.org/docs/18/monitoring-stats.html) and later because requests may be skipped. Completion timestamps cannot precisely locate first writes.

**Test.** In an isolated database, update a fixed page set twice after a controlled checkpoint. Compare images and WAL per operation. If both passes stay expensive with few images, inspect write mix and index maintenance. Preserve durability settings.

## Ask for application or plan evidence

### 7. A conditional UPSERT still serializes writers

**Observe.** For an application-confirmed UPSERT, correlate high call volume, few changed rows and transaction lock waits. A false update condition can avoid rewriting the row while [still locking the conflict target](https://www.postgresql.org/docs/18/sql-insert.html). Statement counters do not reveal the conflict rate or which key is hot.

**Test.** Keep client count, conflict rate and payload fixed. Compare one shared existing key with separate existing keys per worker. If only the shared key stalls, test coalescing redundant updates where semantics allow. A filtered update can also change returned rows. Verify application behavior alongside throughput.

### 8. Only large tenants slow down after statement reuse

**Observe.** Confirm parameterized prepared statements and tenant classes with the application. In automatic mode PostgreSQL [initially tries five custom plans](https://www.postgresql.org/docs/19/sql-prepare.html) before comparing estimated costs. A switch on execution six is possible, never guaranteed. [Prepared statement counters](https://www.postgresql.org/docs/18/view-pg-prepared-statements.html) are session-local. A separate observer cannot inspect the application's counters. Where [PostgreSQL 19 statement counters](https://www.postgresql.org/docs/19/pgstatstatements.html) expose `generic_plan_calls` and `custom_plan_calls`, show their deltas as a separate clue. They cannot identify which tenant received a particular plan.

**Test.** Compare forced generic and custom plans in dedicated test sessions for small and large tenants. Include planning cost and realistic connection reuse. If both plans perform poorly for large tenants, inspect row estimates, data volume and access paths before blaming reuse.

### 9. An index-only scan keeps visiting the heap

**Observe.** Look for substantial [heap fetches in an actual plan](https://www.postgresql.org/docs/18/using-explain.html) despite an index-only scan. Frequent changes can clear [visibility map bits](https://www.postgresql.org/docs/18/indexes-index-only-scans.html), forcing visibility checks on heap pages. A high table-wide visible fraction can hide a frequently updated subset. Heap visits can hit cache.

**Test.** Compare the same recently updated key range before and after a quiet vacuum, then resume writes. Track heap fetches, buffers and elapsed time. If fetches fall but latency barely moves, the visibility checks explain little of the slowdown. Reassess the cost of carrying extra index columns using case 4.
