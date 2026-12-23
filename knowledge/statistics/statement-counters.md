---
topic: Statement execution and transaction outcome
postgresql: ["18"]
tags: [pg_stat_statements, rollback, sampling]
---

# What does a statement call count?

[Research index](../README.md) · [Experiment record](../experiments/README.md)

**Source basis.** PostgreSQL 18 documents separate accounting for successful planning and execution phases in [pg_stat_statements](https://www.postgresql.org/docs/18/pgstatstatements.html). Entries accumulate by database, user, query ID and top-level status. The extension tracks statements across the instance. SQL objects and visibility depend on the database and role.

A call count answers a different question from the number of committed business operations. A client may execute several statements, retry an operation or roll back after an earlier statement completed. Client records are needed to distinguish these outcomes.

## STAT-01 · Successful calls before rollback

**Prediction, untested.** In an isolated PostgreSQL 18 fixture, a successfully executed insert contributes one call to its statement entry even if the client then rolls back the surrounding transaction.

**Discriminating experiment.** Use a dedicated writer role, a table with a unique key, a single parameterized insert shape and a separate checker. Warm the statement once. Take independent baseline and end readings around each phase. Record exact client completions, SQLSTATE classes and transaction outcomes. Check surviving rows through a different connection after each phase.

| Phase | Client stimulus | Predicted call delta | Predicted additional committed rows |
| --- | --- | ---: | ---: |
| Positive control | 100 successful single-row inserts with distinct keys, each committed | 100 | 100 |
| Treatment | 100 successful single-row inserts with new keys, each rolled back explicitly | 100 | 0 |
| Negative control | 100 inserts rejected during execution by the unique constraint, with failed transactions rolled back | 0 | 0 |

All values above are predictions. Disable retries. Count only the insert shape, excluding transaction control and checker reads. Ensure the role, database, top-level flag, query ID and entry lifetime remain comparable. Check reset and deallocation counters around each reading. If identity or visibility changes, repeat before interpreting a mismatch.

**What could overturn it?** A reproducible difference in successful insert calls between commit and rollback phases with the controls intact would challenge STAT-01 for that configuration. Rows disappearing after rollback is expected under both interpretations and cannot decide this question alone.

**Local results.** None. Preserve the client ledger and independent counter deltas as separate evidence in the result summary.
