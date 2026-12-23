# Eight transaction and application patterns

[Roadmap](README.md) · [Query plans](query-patterns.md) · [Operations](operations-patterns.md) · [Live controls](live-controls.md)

When request times and SQL times disagree, follow one business operation across the pool, transaction and commit. These cases are separate from the [original nine](patterns.md). Each test belongs in a bounded fixture or synthetic replay. Use operation labels and error counts without argument values or raw client logs.

## T01 · The request waits before PostgreSQL sees it

**Signal.** A user waits two seconds for a request whose visible SQL takes 30 ms. Compare client pool acquisition time with connection setup, execution and result consumption. For PgBouncer, import [pool statistics](https://www.pgbouncer.org/usage.html#show-pools) including waiting clients, oldest wait, server assignments and active connections for the matching pool. A wait before assignment has no corresponding active PostgreSQL backend. Application-side queuing can also happen before PgBouncer.

**Check.** Hold pool size constant and shorten the time a test client holds a connection outside SQL. Compare queue delay and throughput. Growing the pool could increase database contention. Keep pool data optional and separate from privileged administration.

## T02 · A retry loop makes one checkout look like several writes

**Signal.** Compare attempts per successful business operation, end-to-end latency and counts of [serialization failures and deadlocks](https://www.postgresql.org/docs/18/mvcc-serialization-failure-handling.html) from the application. Correlate SQLSTATE `40001` and `40P01` with database deadlocks and rollback deltas. A legitimate business rollback can have no retry. A failed execution may be missing from statement totals, while earlier successful statements in a rolled-back transaction may still contribute.

**Check.** Force a controlled conflict between two fixture clients. Compare immediate retries with bounded backoff and an alternative transaction order. Verify the whole transaction is retried correctly and external side effects occur once. Count completed operations separately from attempts.

## T03 · Nested writes overflow the subtransaction cache

**Signal.** When long writes coincide with `SubtransSLRU` or `SubtransBuffer` waits, inspect [backend subtransaction statistics](https://www.postgresql.org/docs/18/monitoring-stats.html). Use `pg_stat_get_backend_subxact` with the server's backend identifier, resolving it to a PID and validating backend start time. The overflow flag is direct evidence. Instance-wide Subtrans hits and reads cannot attribute a cost to one transaction. [PostgreSQL caches up to 64 open subtransaction IDs per backend](https://www.postgresql.org/docs/18/subxacts.html). A read-only savepoint need not acquire an ID.

**Check.** Compare 32 and 96 nested writing savepoints while another session reads, keeping total writes fixed. Include a read-only control. Sample while the transaction is open. An overflow without additional waits or latency is an observation. Verify error-handling semantics before reducing savepoint usage.

## T04 · A blocker has no live backend

**Signal.** A [zero PID in the blocker list](https://www.postgresql.org/docs/18/functions-info.html) can indicate a prepared two-phase transaction. Look for corresponding [locks with null PID](https://www.postgresql.org/docs/18/view-pg-locks.html) and inspect `pg_prepared_xacts` for ownership, age and database. Do not equate every zero with the same transaction. An application coordinator may still be completing a legitimate operation.

**Check.** Replay a captured lock graph with two prepared transactions. In an isolated two-phase fixture verify the wait survives client disconnect and ends after the fixture coordinator resolves it. [Prepared transactions retain locks](https://www.postgresql.org/docs/18/sql-prepare-transaction.html). PGTB cannot decide whether to commit or roll one back.

## T05 · An idle pooled session holds an advisory lock

**Signal.** A blocked worker waits on an advisory lock held by a session whose last transaction ended. Correlate granted and waiting advisory locks, backend identity, transaction state and the application's locking convention. [Session advisory locks survive rollback](https://www.postgresql.org/docs/18/explicit-locking.html#ADVISORY-LOCKS) and repeated acquisition can require multiple releases. An intentional leader-election lock is a plausible explanation. Avoid storing business lock keys in reports.

**Check.** In a session-preserving pool, acquire a lock, roll back and return the connection. Compare another worker's behavior with a transaction-scoped lock. Verify physical session reuse and pool reset policy. A change in lock lifetime may break the application's coordination model.

## T06 · A sequence runs out while the table barely grows

**Signal.** Compare [sequence bounds, increment, cycle, cache and last recorded value](https://www.postgresql.org/docs/18/view-pg-sequences.html) with the target column's range. For an ascending non-cycling sequence, divide remaining positive range by increment for a rough remaining allocation count. Reverse direction for a descending sequence. Cached reservations can run ahead of values handed out. Null visibility, resets, shared consumers or manually assigned IDs invalidate simple forecasts.

**Check.** Use a small sequence in a disposable table. Repeatedly insert conflicting rows. [Conflict handling and rollbacks can consume values](https://www.postgresql.org/docs/18/functions-sequence.html) even when few rows survive. Compare sequence movement to accepted inserts. Forecast a date only with stable allocation history. Never advance the sequence to inspect it.

## T07 · Notifications accumulate behind a long-running listener

**Signal.** Sample [pg_notification_queue_usage](https://www.postgresql.org/docs/18/sql-notify.html) for applications using LISTEN/NOTIFY. A rising queue can indicate a listener holding a transaction open. It is an instance signal. A burst of producers can look similar. Do not infer the listening backend from transaction age alone. Ask for application or operator confirmation. Capture neither channels nor payloads.

**Check.** In a small fixture register a listener, hold a transaction, emit a bounded number of distinct notifications, then release it. Compare queue direction and delivery delay. Use synthetic values for dangerous occupancy. Never fill the queue to test the commit-failure path.

## T08 · Many tiny commits dominate a batch

**Signal.** A bulk job writes one row per transaction. Compare completed rows per business batch, client commit duration, transaction rate, WAL sync latency where measured, and WAL or replica wait samples. Background activity, group commit and WAL sync method prevent a one-to-one mapping between commits and sync operations. The cost may also be network round trips.

**Check.** Compare batches of one, ten and 100 rows with identical input, durability and client concurrency. PostgreSQL documents the [overhead of per-row commits](https://www.postgresql.org/docs/18/populate.html#POPULATE-RM-XACT). Measure throughput, lock duration, affected readers and rollback cost. Reject batching where independent visibility, retry or durability boundaries must be preserved.
