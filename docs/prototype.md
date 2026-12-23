# First prototype · a trustworthy ten-minute capture

[Roadmap](README.md#delivery-sequence) · [Lab and scenarios](validation.md) · [Measurement](measurement.md) · [Research questions](../knowledge/open-questions.md)

**Implementation scope. No implementation or trial results yet.** This page defines the exit criteria for steps 0 and 1. Later examples in the product plans illustrate the destination. They add no requirements to this prototype.

**Question.** Can a developer distinguish this run's most expensive SQL from historical noise, then reproduce the answer on a disconnected machine? Deliver one bounded, local, headless Rust CLI for one PostgreSQL 18 primary and one database, with a small Docker Desktop fixture. Start with the experiment below.

## Step 0 · establish an independent reference

1. **Lab.** Deliver a disposable Compose project, PowerShell launcher, pinned patched PG18 image, seed, workload and independent checker. Use [the fixture schema and limits](validation.md#a-bounded-local-lab). Enforce a loopback port, disposable credentials and separate fixture-admin, workload, observer and checker roles. Reject external targets. Record effective image, extension version, configuration, seed, timings, client count and size. Scope teardown to that run.
2. **Bound each run.** Two CPUs, 1 GiB database memory, four workload clients at most, ten minutes of dispatch at most, under 250 MiB of seeded relations including indexes. Stop load at the sampled 1 GiB database-volume guard. Check volume headroom before starting. Cap logs and history independently. Run native-only and enabled profiles separately, with negative cases for restricted visibility and preload without database objects.
3. **Prove the counters first.** Follow [STAT-01](../knowledge/statistics/statement-counters.md) with one warmed parameterized insert. Run 100 commits, 100 successful inserts followed by explicit rollback and 100 rejected duplicates in separate phases. The predictions for calls are 100, 100 and 0. Predictions for new committed rows are 100, 0 and 0. Log client outcomes without retries. Independently read surviving rows, statement counters, entry lifetime, reset and eviction metadata around each phase with stable visibility and a bounded settle wait. Distinguish invalid controls from counterexamples.
4. **Specify a replay fixture.** Capture sanitized paired readings for a stable key, zero work, a new key, eviction, reset with regrowth and a partial scan. Add synthetic unequal intervals, counters above the exact integer range of JSON consumers, and a steady query that ranks eleventh in each interval and wins across the whole run. Write expected deltas, exclusions and units independently of the collector using [DELTA-01](../knowledge/statistics/intervals.md).
5. **Gate.** Recreate the fixture from a clean start and preserve a dated [experiment record](../knowledge/experiments/README.md) with separate client and server evidence. Mark PGTB untested. Resolve contradictory accounting assumptions in scope before using them in step 1. Repeat inconclusive controls. A separate bounded B-tree study can use this lab later. It does not determine statement ranking correctness.

## Step 1 · implement one vertical slice

Use one Rust package with a thin command layer, a read-only PostgreSQL adapter, pure comparison and ranking functions, a SQLite writer and reader, and two renderers. Use the [planned libraries and connection safeguards](architecture.md#component-boundaries). No runtime services beyond the observed database are required.

| Order | Deliverable | Observable behavior |
| --- | --- | --- |
| 1 | Configuration and `doctor` | Validate a local TOML profile or explicit connection flags. Resolve flags over environment over profile over defaults. Reference a password file. Verify CA and hostname. Allow plaintext only by explicit loopback lab choice. Report server identity, role, versions, usable fields and reasons for missing capabilities. Reject unsupported targets before sampling. |
| 2 | Counter comparison | Run the step 0 cases before connecting the sampler. Use exact integer differences, actual elapsed time and explicit continuity rules. Keep incomplete intervals visible. |
| 3 | Bounded `collect` | Use a dedicated read-only observer. Save a sanitized revision and immediate baseline. Poll database and eligible statements every 30 seconds. Skip missed ticks. Stop at the requested deadline or interrupt. Attempt a bounded final sample without duplicating one already taken. |
| 4 | Durable history | Create a fresh SQLite capture. Refuse an existing output or another writer. Atomically persist each interval, all changed identities and coverage before publishing. Retain the last committed range on failure. Mark interruption on reopen. |
| 5 | Ranked output and `top queries` | Use the same reducer for the closing summary and a read-only reopen. Produce text or versioned JSON. Offline reading requires neither profile, network, credentials nor a running database. |

### Proposed CLI acceptance examples

```text
pgtb doctor --profile lab --format json
pgtb collect --profile lab --duration 10m --store run.db --format json
pgtb top queries --store run.db --format json
```

Default to text. Write structured results to stdout and diagnostics to stderr. Never prompt. Use a successful exit for complete or explicitly qualified partial results. Distinguish configuration, connection, required capability and persistence failures with nonzero exits and stable machine-readable reasons. With `--require-statements`, fail before collecting if ranking is unavailable. A missing optional extension alone is a warning. A capture with no comparable samples reports insufficient coverage.

### Minimum evidence contract

- **Identity and scope.** Include format version, run ID, target alias, database OID, server version, start and role, connection segment, observer role, capabilities, effective settings revision and source generation. Store no passwords, SQL text or bind values. Encode potentially large identifiers and exact integer counters as decimal strings in JSON.
- **Coverage.** Persist requested and actual UTC bounds, elapsed duration between sample midpoints, source, units, completion, timing, reset and eviction evidence, exclusions and gaps. Preserve idle coverage even when no key changes. Keep segments separate. Only use complete intervals within the selected run.
- **Database.** Use `pg_stat_database` for commits and rollbacks. Report their separate deltas and combined rate over valid seconds. Include the observer's own database transactions in the scope disclosure. Verify rates from database readings, never by equating them to application calls.
- **Statements.** Probe the installed `pg_stat_statements` projection and info view. Read counters without fetching SQL. Within a segment key by database, role, query ID and top-level flag. Rank identifiable top-level work in the target database, excluding the observer. Preserve all eligible keys before ranking. Apply the [boundary rules](measurement.md#when-to-discard-a-delta) for new entries, visibility changes, eviction, reset and interrupted scans.
- **Reduction.** Sort by summed execution milliseconds descending, then full key ascending. Show calls, execution time, weighted mean and execution share of all eligible time, plus Other for the remainder. Undefined ratios are null in JSON and an em dash in text. Keep unrounded inputs for replay. Report missing evidence separately from measured zero.

## Exit tests

| Test | Pass condition |
| --- | --- |
| Enabled ten-minute run | Follow the [step 1 scenario](validation.md#step-1-ten-minute-capture). The old lifetime leader contributes no new work. Match eligible identities, ordering and total calls to independent snapshots. Compare timings at reported precision. |
| Counted batch | In a separate isolated bracket, 1,000 successful executions of one warmed shape, no retries, match the driver ledger and independent counters exactly. Ensure stable boundaries and flush completion before scoring. |
| Absent or restricted statistics | Native throughput still works. Explain missing, unusable or partially visible rankings. Never group masked IDs. Test required-mode failure separately. |
| Boundary and failure cases | No rate from a baseline alone. No spike across reset, reconnect or missed scans. Reject a second writer, wrong TLS identity and unreadable history. A failed write leaves earlier committed results readable. |
| Reopen and privacy | Disconnect the database. Compare capture and offline JSON for identical bounds, exclusions, coverage, ordering and metrics. Check text rounding. Search the file, output and logs for seeded secret and SQL markers. |
| Evidence review | Repeat the controlled accounting experiment with the CLI. Record database and implementation verdicts independently. File counterexamples, fix measurement defects and rerun their regression tests before marking the step complete. |

**Stop at this boundary.** Static review starts at 1a. Published datasets start at 1b. Activity, blockers, relation statistics, WAL, I/O and additional majors start at 2. Continuous retention, Kubernetes, remote access, interactive screens, HTML, extension installation, analytical runtimes and diagnostic evaluators all remain later work. Record collector cost during the prototype and defer production performance claims until the [overhead study](validation.md#measure-the-observer).
