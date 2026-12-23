# Diagnostic check catalog

[Admin](admin.md) · [Required data and collection priorities](evidence-map.md) · [Test plan](validation.md)

Use the [research lookup](../knowledge/checks.md) to follow any ID to its mechanism, alternative explanations, independent comparison and references.

These 58 proposed entries supply the starting copy for the **Checks** view. The catalog is readable before a connection is established. Each entry explains a potential problem independently of findings on the current database. Each entry has its own enable preference. A check awaiting evidence must say which input is missing.

The 37 numbered investigations retain their original ordering. P01–P09 correspond to cases 1–9 in the first set. B01 adds UUID write locality, D01–D06 name the six existing general rules, and C01–C04 group the resource reviews. Use these stable IDs in profiles and reports. The linked chapter for each group supplies further interpretation, exceptions and test design. When implementing a check, separately declare required inputs, optional evidence, automation level, server scope, evaluation criteria and definition version. Derive counts from registered IDs. Never count multiple occurrences of a finding as separate checks.

G01–G06 and S01–S04 add ten configuration and schema checks. D03, D05, D06, P04 and P05 also accept preliminary [snapshot evidence](static-review.md) under their existing IDs. Show measured impact separately. D04 requires usage history.

## [Configuration review](static-review.md)

| ID | Check | Why it matters | Evidence | What to verify |
| --- | --- | --- | --- | --- |
| G01 | Buffer and cache assumptions | Memory allocation and planner estimates can reflect an older deployment. | Effective settings, target RAM budget and sharing | Confirm the budget and compare warmed plans and reads before tuning. |
| G02 | Concurrent memory exposure | Multiple sorts, hashes and maintenance tasks can compete for RAM. | Operation limits, hash multiplier, workers, operator scenarios | Vary active work at fixed slot count. Check spills, peak demand and latency. |
| G03 | Connection headroom | Pool maxima across replicas of the application may exceed available server slots. | Ordinary slots after reserves, declared backend demand | Check simultaneous demand, pooling mode and other database users. |
| G04 | Unreachable worker settings | A request can exceed a lower pool ceiling. | Parallel, per-Gather, maintenance and autovacuum limits where present | Distinguish a structural ceiling from measured worker starvation. |
| G05 | Storage profile assumptions | Planner costs or concurrency may assume a different device. | Storage mapping, costs, overrides and known limits | Check plans and I/O under realistic concurrency before changing costs. |
| G06 | WAL and checkpoint headroom | A soft WAL target may leave little margin for bursts or retention. | WAL settings, retention policy and mapped volume budget | Check free space, generation, archiving, slots and recovery needs. |

## [Schema review](static-review.md)

| ID | Check | Why it matters | Evidence | What to verify |
| --- | --- | --- | --- | --- |
| S01 | Constraint validation outstanding | Older rows may still await validation during a staged rollout. | Constraint type, validation and enforcement where supported | Check the migration plan. Distinguish unknown historical validity from a proven violation. |
| S02 | Routine autovacuum disabled | A table may rely on scheduled manual maintenance. | Global setting and relation or TOAST options | Check deliberate exceptions and maintenance history. Wraparound protection differs. |
| S03 | Published changes lack replica identity | Published updates or deletes may fail without a usable identity. | Publication membership, actions, routing and actual identity | Exclude insert-only cases. Recognize explicit index and FULL identities. Withhold on ambiguous partition mapping. |
| S04 | Partition index asymmetry | A new sibling can lack a path present on comparable partitions. | Mapped key structures, attachment and partition lifecycle | Verify deliberate hot/cold policies and in-flight changes. Group one gap per family. Route invalid build state to D06. |

## [B-tree locality](btree.md)

| ID | Check | Why it matters | Evidence | What to verify |
| --- | --- | --- | --- | --- |
| B01 | Scattered B-tree writes · UUIDs | Random leading keys can spread inserts across many leaf pages. As the working set grows, this can raise cache misses and slow writes even without a split. | Insert latency, index reads, key order and optional WAL evidence | Compare equal batches with sorted and shuffled keys. Check throughput and read latency before changing key generation. |

## [General workload and index checks](diagnostics.md)

| ID | Check | Why it matters | Evidence | What to verify |
| --- | --- | --- | --- | --- |
| D01 | Repeated expensive work | A fast query called thousands of times can consume more execution time than a rare slow report. | Calls, total execution time and workload share | Test batching at the same request rate. Check total execution time and response latency. |
| D02 | Repeated broad scans | A selective lookup that repeatedly visits most rows can consume shared buffers and CPU. | Sequential tuples read, scans, estimated rows and a plan | Compare selective and broad requests. Check rows discarded and blocks read before adding an index. |
| D03 | Index maintenance overhead | A large set of indexes adds write work. Even useful indexes may have overlapping workloads. | Index definitions, size, row changes, HOT updates and read budgets | Test smaller sets against the same mix. Reject any set that breaks a critical read budget. |
| D04 | No observed index searches | Maintaining an index with no observed searches may add avoidable cost. Rare jobs, constraints and replica reads matter. | Index scans, protection flags and business-cycle coverage | Verify all read paths and dependencies. A short silent window cannot justify removal. |
| D05 | Potential duplicate indexes | Equivalent structures can duplicate storage and write work. A shared column prefix is weak evidence. | Key order, predicates, included columns, uniqueness and dependencies | Compare full semantics and measure the fallback plan in staging. |
| D06 | Persistent invalid index | An incomplete build can leave an index unusable for queries while still consuming space or maintenance work. | Validity, readiness, partition attachment and build progress | Recheck after the build window and inspect migration history before escalating. |

## [Original OLTP investigations](patterns.md)

| ID | Check | Why it matters | Evidence | What to verify |
| --- | --- | --- | --- | --- |
| P01 | A waiting migration blocks readers | A queued exclusive lock can stall new readers before the migration acquires it. | Blocking graph, lock modes and backend start times | Reproduce three sessions and let the migration request time out. Check whether readers resume. |
| P02 | Commits wait for a standby | Remote acknowledgement can dominate commit time even when primary storage is fast. | IPC / SyncRep waits, standby status and commit policy | Compare acknowledgement delay against local WAL flush time at constant durability. |
| P03 | Old snapshots prevent cleanup | Vacuum may run but be unable to reclaim old row versions while an earlier snapshot is needed. | Transaction horizons, prepared transactions, slots and dead rows | Release a held snapshot in a fixture and repeat vacuum. Compare removable tuples. |
| P04 | Covering index prevents HOT updates | Changing an included column can force index maintenance even when a new row version fits on the same heap page. | HOT, new-page and total updates plus indexed columns | Compare with and without the frequently changed payload. Measure WAL and read cost. |
| P05 | Foreign key lookup scans child table | A small parent deletion can search a large child table if its referencing columns lack an efficient access path. | Foreign key definitions, child indexes, scans and trigger timing | Test the same parent deletion with a matching child index. Account for cascading writes. |
| P06 | Checkpoint page-image bursts | The first change to a page after a checkpoint can increase WAL volume for otherwise identical updates. | Full-page images, WAL bytes, checkpoint activity and write volume | Compare the first and second update of the same pages in a controlled lab. |
| P07 | Conditional UPSERT contention | Conflicting rows can still be locked when the update condition is false, serializing writers. | Operation labels, conflicts, lock waits and rows affected | Compare one shared key with independent keys while holding conflict rate constant. |
| P08 | Generic plan hurts some tenants | A reused plan can behave poorly for unusual parameter distributions despite a good overall mean. | Parameter classes, prepared statement use and representative plans | Compare generic and custom plans for small and large tenants. Include planning cost. |
| P09 | Index-only scan visits the heap | Frequent updates can clear visibility information and force extra heap visits despite a covering index. | Actual plan heap fetches, buffers and update activity | Compare the same range before and after a quiet vacuum. Check latency as well as heap fetches. |

## [Query plans and application requests](query-patterns.md)

| ID | Check | Why it matters | Evidence | What to verify |
| --- | --- | --- | --- | --- |
| Q01 | Correlated filters mislead the planner | Assuming independent predicates can lead to serious row estimate errors and excessive joins. | Estimated and actual rows, loops and predicate classes | Compare joint and individual estimates after analysis. Trial multivariate statistics. |
| Q02 | Ordered search rejects many rows | An ordered scan may discard thousands of entries before finding a few matching rows. | Filter losses, sort order, parameter class and limit | Compare common and rare statuses with the same limit and no offset. |
| Q03 | Deep pagination slows down | Large offsets make PostgreSQL process skipped rows even when the page size stays fixed. | Page depth, rows below Limit and blocks per call | Compare a deep page with a deterministic seek from the last returned key. |
| Q04 | Partition pruning misses the target | A narrow date request can end up scanning partitions outside its intended range. | Requested range, subplans removed, loops and leaf buffers | Test equivalent range bounds directly on the partition key. Preserve time zones. |
| Q05 | Composite index searches too broadly | A lookup missing a leading key may scan widely or repeatedly reposition in the index. | Index key order, server version, search counts and buffers | Vary leading-key cardinality and compare a lookup-key-first alternative. |
| Q06 | Materialized CTE prevents filtering | A large shared intermediate result can be produced before each consumer discards most of it. | Producer rows, CTE filters, loops and temporary blocks | Compare folding with materialization for a safe read. Include repeated computation. |
| Q07 | Planning dominates execution | Frequent planning of generated joins can outweigh their execution time. | Plans, planning milliseconds and execution milliseconds | Compare simplified joins and prepared reuse across representative parameter values. |
| Q08 | Queue workers skip locked jobs | Workers can search many locked candidates without appearing as blocked sessions. | Queue backlog, claims, LockRows plan and oldest job age | Compare a locked leading batch with a released one. Check work per successful claim. |
| Q09 | Large RETURNING payload | Returning a whole changed row can spend more time on output conversion and transmission than on the change. | Reply bytes, client timings and optional serialization test | Return required fields only and include the cost of follow-up requests. |
| Q10 | Mixed sort directions force extra work | A backward scan reverses all key directions. An index can leave a mixed order unsatisfied. | Ordering, null placement, sort type and disk use | Trial a matching key order. Compare first-page latency and additional write work. |

## [Operations and maintenance](operations-patterns.md)

| ID | Check | Why it matters | Evidence | What to verify |
| --- | --- | --- | --- | --- |
| O01 | Connection churn behind a steady count | A stable number of sessions can conceal rapid backend replacement and repeated connection setup. | Session starts, current backends and session end reasons | Compare persistent and fresh connections at equal offered load. |
| O02 | Slow result consumer | PostgreSQL may be waiting to send data while the client or network drains the result. | ClientWrite samples, response size and drain time | Compare a fast and throttled reader with identical results. |
| O03 | Replication slot retains old WAL | A connected consumer can hold an old restart position and put volume space at risk. | Slot restart positions, status, safe WAL size and volume space | Track restart progress over several samples. Never sum overlapping slot distances. |
| O04 | Standby recovery cancels reads | A read can conflict with recovery even when the query itself has only run briefly. | Standby conflict counters, replay progress and client errors | Compare shorter read transactions under equivalent replay load. |
| O05 | Repeated archive failures | Retries can pin WAL files while streaming replication still looks healthy. | Archiver successes and failures, WAL generation and free space | Compare retry activity with destination health and actual storage headroom. |
| O06 | GIN pending-list cleanup spikes | An insert can inherit the cost of flushing accumulated index changes. | GIN pending pages, tuple counts and client latency | Compare matched batches with two pending-list limits and check background cleanup. |
| O07 | Vacuum repeatedly visits indexes | One vacuum can perform multiple index cleanup cycles when dead items exceed its working space. | Vacuum phase, index passes and dead-item capacity | Compare equally churned fixtures with bounded maintenance memory settings. |
| O08 | Quiet table nears forced vacuum | Few dead tuples can mask aging transaction or multitransaction identifiers. | Relation and TOAST ages, freeze settings and progress | Replay age changes with and without successful maintenance. |
| O09 | Partition parent statistics lag | Child analysis can leave parent estimates stale as the overall distribution changes. | Attachment history, parent analysis and cross-partition estimates | Compare a parent-level query before and after refreshing parent statistics. |
| O10 | Logical replication apply failure | A conflicting row can prevent later changes from reaching the subscriber. | Subscriber worker state, error deltas and delivery progress | Verify a marker transaction arrives after fixture reconciliation. |

## [Transactions and client behavior](transaction-patterns.md)

| ID | Check | Why it matters | Evidence | What to verify |
| --- | --- | --- | --- | --- |
| T01 | Requests wait in a connection pool | Requests may spend most of their time waiting before any database backend sees them. | Pool wait, connection hold time and server execution time | Compare queue delay after reducing non-SQL work while holding a connection. |
| T02 | Retries amplify transaction work | A single business request can cause multiple transaction attempts and worsen contention. | Attempt counts, successful operations, rollback and error classes | Compare retry policies under controlled conflicts and verify side effects occur once. |
| T03 | Subtransaction cache overflow | Nested writes can exceed the backend cache and add transaction lookup work. | Backend overflow flags, Subtrans waits and SLRU activity | Compare equivalent writes at different nesting depths with a read-only control. |
| T04 | Prepared transaction holds locks | A disconnected client can leave a prepared transaction holding locks without a live backend. | Zero blocker PID, prepared transaction age and lock identity | Confirm the coordinator owns the transaction. Only the coordinator can decide its outcome. |
| T05 | Advisory lock survives rollback | A pooled session can retain a session-level advisory lock after its transaction ends. | Advisory locks, backend identity and pool reset behavior | Compare lock lifetimes in a session-preserving pool. Verify intended coordination. |
| T06 | Sequence approaches exhaustion | Conflicts and rollbacks can consume values while the table barely grows. | Sequence bounds, increment, cache, cycle and recorded value | Compare allocation movement with accepted inserts. Check for other consumers. |
| T07 | Notification backlog | A listener holding an open transaction can delay queue cleanup and put notifying commits at risk. | Notification queue occupancy, long transactions and listener context | Compare queue direction before and after a listener completes its transaction in a fixture. |
| T08 | Tiny transactions dominate a batch | Many individual commits can increase network and durability overhead. | Business batch size, commit latency, transaction count and WAL waits | Test bounded batches. Preserve visibility requirements and measure rollback costs. |

## [Resource pressure and sizing](resources.md)

| ID | Check | Why it matters | Evidence | What to verify |
| --- | --- | --- | --- | --- |
| C01 | Sort or hash spills | An operation can spill temporary data even when the database container has available memory. | Temporary writes, plan nodes, concurrency and operation memory | Reduce input first. Test a session-local adjustment under representative concurrency. |
| C02 | Working set under memory pressure | Repeatedly reloading evicted pages can raise read latency as the active data set grows. | Buffer reads, refaults, reclaim, storage reads and latency | Compare warmed workloads with more headroom. Exclude one-pass scans. |
| C03 | CPU quota pressure | A saturated quota can limit throughput and increase queue time even on a lightly loaded host. | Container cores, throttling, request queues and optional statement CPU | Compare a controlled CPU change with a query optimization at equal traffic. |
| C04 | Unused capacity across peak periods | A consistently underused allocation may support a smaller tier if peaks and recovery are covered. | Representative peaks, resource limits, maintenance and service budgets | Trial one smaller resource tier under representative load. Stop on any breached budget. |
