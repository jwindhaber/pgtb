# Which data should PGTB collect first?

[Roadmap](README.md) · [Live controls](live-controls.md) · [Measurements](measurement.md)

The [original nine cases](patterns.md) now have **28 additional investigations**. Use these references to choose what to collect and test. Each investigation describes a signal, competing explanations and a small experiment. IDs are stable references. Each finding gets a separate priority and evidence level.

| Start here | Examples | Best first evidence |
| --- | --- | --- |
| [Q01–Q10 · Query execution](query-patterns.md) | Filters with correlated values, deep pagination, locked queue work, ORM planning, wide replies | Completed statement deltas, operation classes and reviewed plans |
| [O01–O10 · Operations](operations-patterns.md) | Connection churn, WAL retention, subscriber failures, GIN cleanup, repeated vacuum passes | Native counters, progress, role-specific replication views and object inventory |
| [T01–T08 · Transactions and clients](transaction-patterns.md) | Pool queues, retries, savepoint overflow, prepared or advisory locks, sequence exhaustion | Sampled activity, conditional session probes, client timings and error counts |

## Collection priorities

Start with reusable evidence. The first release need not poll every view or implement all rules. The cadences below are initial test values. Scope instance-wide readings explicitly and use the correct server role. A target remains one database on one server at a time.

| Priority and source | Smallest useful projection | Where it helps |
| --- | --- | --- |
| Standard · database, 30 s | Commit, rollback, deadlock, session starts, abandoned/fatal/killed sessions, current backend count, temp bytes, reset | O01, T01, T02, T08. Distinguishes churn from a rising connection count. |
| Standard · activity, 5 s | Backend identity/start, type, state, transaction age, visible query ID, wait type **and** event, sample count including idle ticks | O02, T03–T05, T08 and original cases 1–3. Preserve short-lived evidence. |
| Standard when available · statements, 30 s | Full fingerprint key, calls, rows, planning and execution totals, plans, shared and temp blocks, WAL, full-page images, visibility, reset and eviction information | Q01–Q10 screening, T02, T08. Distinguish missing planning instrumentation from zero cost. |
| Standard · tables and indexes, 60 s plus bounded inventory | Writes, HOT and new-page updates, sequential tuples, index scans and buffer traffic, analysis dates, physical identity, partitions, constraints | O06–O09, Q04–Q05, Q10, original cases 4–5 and 9. Use actual plans for linkage. |
| Standard · instance, 30 s | WAL volume, sync metrics when present, checkpoint counts, I/O by context, source reset | O03, O05, T08 and original case 6. Preserve attribution limits. |
| Focus · waits and transactions | Limited blocking edges and lock classes when waiting. On request add prepared transaction ages, backend subtransaction overflow, Subtrans counters or notification occupancy | T03–T05, T07. Avoid polling all lock rows or all backend functions every second. |
| Focus · replication and recovery, 30 s | Primary slot distance and status, archive successes/failures, standby conflict causes, subscriber error and progress counts, version and role | O03–O05, O10. Only offer the applicable subset. Use volume telemetry for actual space risk. |
| Focus · maintenance | Active vacuum phase and pass count every 5 s during a selected run. Check freeze ages, sequence bounds and parent/child analysis history in a bounded inventory. Optional GIN pending pages on one selected object. | O06–O09, T06. Distinguish current gauges from evidence of past events. |
| Enrichment · application, pool and infrastructure | Counts of offered, successful and retried operations, SQLSTATE classes, phase latency distributions, response bytes, queue depth, oldest wait, client concurrency and resource pressure | T01–T03, T07–T08, Q03, Q07–Q09, O01–O05. Start with optional time-aligned imports. |
| Enrichment · reviewed plan | Node type, estimates, actual rows, loops, discarded rows, heap fetches, scan direction, sorts, buffers, partition execution and serialization cost when supplied | Q01–Q06, Q08–Q10, O09. Distinguish per-loop values and partially consumed nodes. Avoid raw expressions and customer data. |

Treat each new case as a rule with required evidence, optional corroboration, disqualifying conditions and a least-cost next step. For each data source declare its scope, privileges, version check, units, reset boundary, expected collection cost, sensitivity and expiration. A signal already present in the store should be analyzed before proposing more polling.

## What should the TUI suggest?

| Observation | Next smallest useful action | Why |
| --- | --- | --- |
| API latency rises, SQL time stays flat | Import queue, retry and response phase timings. Inspect current ClientWrite samples. | Faster statement polling cannot see a queue before PostgreSQL or a retry hidden behind a successful request. |
| One query returns 25 rows after reading many blocks | Ask for page depth, a parameter class and a linked plan. | Q02, Q03 and Q08 can have similar ratios but different fixes. |
| Writes stall and transaction waits appear | Offer a two-minute blocker investigation. Include prepared transactions when a PID is zero. | T04 needs a different owner from an ordinary lock holder. |
| Many waits reference Subtrans | Offer a short per-backend overflow check and instance counters. | T03 can be gone once the transaction ends. |
| A table's updates get more expensive after deployment | Compare HOT placement and changed index definitions, then check whether an index-only plan actually avoids heap visits. | A covering index can hurt writes while saving little read work. |
| WAL volume rises and free space falls | Check generation rate, slot restart positions and archive failures before suggesting a B-tree probe. | O03 and O05 concern retained WAL. High generation and failed cleanup can coexist. |

**Preserve what cannot be recovered.** Live waits, queues and vacuum phases can disappear before an operator turns on extra sampling. Store low-cost samples from the beginning. An investigation started later should say *evidence begins at 10:04* and leave the prior period unknown. A more expensive profile can gather the next occurrence. It cannot reconstruct the last one.
