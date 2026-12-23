# How PGTB should prioritize investigations

[Plan](README.md) · [Measurement rules](measurement.md) · [Validation](validation.md)

The report and TUI should answer three questions in order. **Where did the work go? What evidence suggests a change? How could we verify it?** A ranking answers only the first question. The proposed thresholds below are adjustable starting points for the Docker workload.

## Checks and findings

Keep [exploratory recipe findings](agent-analysis.md) separate from built-in checks. A saved recipe can raise a hypothesis, supply a counterexample or dispute a built-in result. Preserve both explanations and their evidence. Promotion to a check requires independent validation, regression fixtures, documented prerequisites, failure behavior and an Admin entry.

Keep [point-in-time reviews](static-review.md) in a separate filter with snapshot time, scope and profile revision. A later workload finding can link to the same object and check ID if the definition still matches. Keep the original review and its uncertainty visible.

[Admin → Checks](admin.md) is the full [reference catalog](check-catalog.md), including disabled entries, checks awaiting data and manual reviews. Findings is the list of observed cases for the selected window. Link each finding to its check ID, version and evidence. Check preferences govern evaluation independently of query rankings, collector settings and PostgreSQL installation. Opting out of D01, for example, stops new repeated-work findings but leaves the top-ten ranking available.

## Which ten queries deserve a look?

Start with the selected database and time window. Use valid differences between snapshots, grouped by database, role, query ID and top-level flag. Show the query ID by default. Keep nested calls separate to avoid counting the same work twice. Exclude the dedicated observer role and disclose exclusions, gaps and evictions. Exclude hidden IDs and label partial visibility. If no eligible IDs remain, suppress the ranking and explain why. Never combine unrelated masked rows. See [pg_stat_statements on PostgreSQL 18](https://www.postgresql.org/docs/18/pgstatstatements.html) and [19](https://www.postgresql.org/docs/19/pgstatstatements.html).

Aggregate **before** selecting the ten leaders. A query ranked 11th in every interval may dominate the entire run if the first ten keep changing. Include an “Other” row for the remaining measured work. Tie-break by the full identity for reproducible reports.

| Sort | What to display | Investigation |
|---|---|---|
| Execution time, default | Sum of execution milliseconds and share of all eligible execution time | Which changes could affect the most work? |
| Mean time per call | Total execution time divided by total calls. Default minimum 20 calls, with a toggle for rare calls | Which operations have a high average cost per call? |
| Rare slow statements | Always show a separate list for 1–19 calls ordered by window mean with exact count and total. Highlight single completions. | Does an infrequent report or batch miss a business deadline? A mean over several calls can hide an outlier. |
| Execution CPU, when measured | Total CPU seconds and CPU per call from [compatible counters](measurement.md). Show matched coverage. | Which statements consume computing capacity? Compare with lock-heavy work of similar elapsed duration. |
| Frequency | Calls per observed second, rows per call and mean time | Would batching or eliminating repeated lookups help? |
| Block reads and temporary writes, separate lists | Total and per-call volumes, I/O time when enabled | Are scans, sorts or hashes expensive? |
| WAL generated | Bytes and bytes per call alongside rows affected | Is the application rewriting unchanged data or maintaining expensive indexes? |
| Planning, when tracked | Total planning time, plans and mean per plan | Would statement reuse help? Check plan quality across parameter values. |

Use an em dash for undefined ratios. Execution time accumulates across concurrent sessions and includes waits. Its share describes the visible workload. Measuring CPU use or end-user latency requires additional sources.

**Example.** In ten minutes, query 817 has 120,000 calls at 3 ms each. Query 945 has 30 calls at 2 s each. Of 600 measured execution seconds, they account for 60% and 10% respectively. Query 945 leads on mean latency. Eliminating a quarter of 817's calls at unchanged cost per call would save 90 execution seconds. The wall-clock benefit depends on concurrency and which calls lie on the critical path.

## What did the indexes do?

For each table, show scans and live rows read sequentially, index scans, row changes and estimated live rows. Expand to see each index's method, size, scan delta, last recorded scan, entries read and heap tuples fetched. Show index buffer hits and reads separately. An index can be used even when its blocks are absent from shared buffers.

A single statement can trigger several index searches, each incrementing `idx_scan`. Bitmap scans can fetch heap rows without incrementing an individual index's fetch count. Index-only scans can avoid heap visits entirely. Avoid a single “percent of queries using indexes” gauge. See [table, index and I/O statistics](https://www.postgresql.org/docs/18/monitoring-stats.html#MONITORING-PG-STAT-ALL-INDEXES-VIEW) and [PostgreSQL 19 scan semantics](https://www.postgresql.org/docs/19/monitoring-stats.html#MONITORING-PG-STAT-ALL-INDEXES-VIEW).

**Did my new index help?** Pin the index by database and object OID. Start its baseline at first observation. Compare matched workload windows before and after deployment, including calls, mean execution time, blocks per call, writes and WAL. Mark changed definitions, replacements, stale samples and resets. A rising scan count proves observed search activity. Linking a specific query to the index requires its plan. A concurrent speedup alone cannot establish cause.

**Is an index missing?** Suppose the orders table shows 40 broad scans and a slow query peaks in the same window. Keep these observations separate until the user supplies a representative plan. If the plan reads most orders to return the latest ten for one customer, check estimates against actual rows, look for a usable existing index and inspect filter and sort expressions. In staging, compare a customer-and-time index against the original plan with both common and rare customers. Check write overhead too. If the query needs most rows, a sequential scan may already be appropriate.

## How much space goes to indexes?

Maintain two separate views, with sample age, measured object count and incomplete coverage visible. Bound size probes by time and objects per pass. A partial pass yields “largest measured”, never a definitive database ranking.

* **By table.** Use `pg_table_size` for table storage including TOAST, `pg_indexes_size` for attached indexes, and their sum for total. Show index share as index bytes divided by total bytes. For example, 600 MiB of table storage and 900 MiB of indexes gives 60% index share. Roll up local physical leaves once per [partition tree](https://www.postgresql.org/docs/18/ddl-partitioning.html). Keep parent summaries out of totals. Separate logical index definitions from physical copies across partitions.
* **By tablespace.** Group each physical object by its own [reltablespace](https://www.postgresql.org/docs/18/catalog-pg-class.html), resolving zero to [dattablespace](https://www.postgresql.org/docs/18/catalog-pg-database.html). Sum its main, FSM, VM and initialization forks once using `pg_relation_size`. Attribute TOAST storage and its internal indexes to a separate TOAST column. Use the same fork sum for individual index sizes. An optional `pg_tablespace_size` gives a separate cluster-wide total, which can include other databases. It cannot show free volume capacity. See [size and partition functions](https://www.postgresql.org/docs/18/functions-admin.html#FUNCTIONS-ADMIN-DBSIZE).

## Which findings should PGTB raise?

Every finding should carry a rule ID and version, object, window, observed values and units, coverage, confidence, alternative explanation, next action and success measure. Separate direct observations from hypotheses. Suppress absence-based advice on incomplete data. Never replay application queries or apply schema or tuning changes from a finding.

### First rules

1. **Repeated expensive work.** Flag statements contributing at least 5% of visible execution time in three consecutive valid intervals. Show absolute time so a quiet database is obvious. Separate frequency from per-call cost. When temp writes recur, inspect plan nodes for spilling sorts or hashes. Test narrower rows, earlier filtering or a session-local memory adjustment in staging. Measure temp bytes, elapsed time and peak memory under concurrency. [Memory limits can apply to several operations per session](https://www.postgresql.org/docs/18/runtime-config-resource.html#GUC-WORK-MEM).
2. **Repeated broad scans.** Rank tables by sequential tuples read. Flag repeated scans reading at least ten times estimated live rows over the window, initially requiring at least 100,000 estimated rows and ten scans. Skip unreliable row estimates. Large reports can legitimately scan everything. Inspect representative plans, predicate selectivity and statistics freshness before proposing an index. Compare actual rows, buffers and timing on representative data. [PostgreSQL's index evaluation guidance](https://www.postgresql.org/docs/18/indexes-examine.html) explains why small or uniform test data can mislead.
3. **Index maintenance worth reviewing.** Prioritize write-active tables with excess space, overlapping definitions, a large low-use index or a cost regression. A high count alone triggers inventory review. Retain the possibility of [consolidating actively used indexes](oltp.md). Compute the heap-only update fraction from HOT updates divided by updates. Low HOT can reflect page space or changes to indexed columns. It cannot quantify per-index write cost. Compare write throughput, WAL per transaction and read regressions in a controlled trial. See [heap-only updates](https://www.postgresql.org/docs/18/storage-hot.html).
4. **No scans observed here.** Show this fact even in a short session. Only suggest a review after an operator confirms coverage of the business cycle, batch jobs and read replicas. Protect unique, primary, exclusion, constraint-backed, replica identity, clustered and partition-attached indexes from removal suggestions. Check referencing-side [foreign key lookups](https://www.postgresql.org/docs/18/ddl-constraints.html#DDL-CONSTRAINTS-FK) separately. They may rely on an index without an explicit dependency.

### From a finding to an investigation

Use [the evidence map](evidence-map.md) for the next 28 cases. Each rule describes its minimum inputs, missing corroboration, relevant server role and how soon a signal can be observed. Evaluate only against compatible covered spans. Distinguish *no issue seen* from *unable to evaluate*. On a change of collection settings, preserve earlier findings with their original bounds. Mark them stale when required data stops. A finding may open a proposed F2 change for review. It cannot grant permissions or start extra polling on its own.

### Short-capture findings

Prioritize a current [blocking chain or replication wait](patterns.md) even when no statement has completed. Then check changes in update placement, child-side foreign key access, cleanup horizons and WAL image volume. Use plans and workload labels for findings about individual tenants, UPSERT conflicts and index-only scans. For a growing B-tree, [measure scatter and splits separately](btree.md). A structural risk can justify a small experiment before a latency regression has appeared. Report performance impact as unknown until measured.

### When several explanations fit

Use four explicit labels. **Observed** means a measured change with units and coverage. **Hypothesis** pairs it with supporting and conflicting evidence. **Test proposed** specifies the smallest comparison that distinguishes alternatives. **Validated in a test** requires matched measurements and records exactly which service budgets passed. Keep the evidence level independent from urgency. An OOM kill can be urgent even with an unknown cause.

Route rising per-row write cost to the [key locality and index set investigations](oltp.md). Route spills, cache churn, throttling or low utilization to the [resource decision table](resources.md). Group related symptoms in one finding with ranked alternatives. Show the observation that would overturn the leading explanation. Re-evaluate or retire findings at a workload release, index replacement or resource change. No numeric confidence score until the harness establishes how frequently the rules are wrong.

### Follow-up rules

* **Possible duplicate.** Compare same-table access method, ordered keys, included columns, operator classes and collations, sort options, uniqueness and null behavior, predicates and expressions. Compare sensitive definitions transiently. Suppress matches for unsupported semantics. A shared prefix is weak evidence. Check placement, storage options and dependencies before testing consolidation. See [pg_index](https://www.postgresql.org/docs/18/catalog-pg-index.html) and [pg_constraint](https://www.postgresql.org/docs/18/catalog-pg-constraint.html).
* **Persistent invalid index.** Recheck validity, readiness and liveness across inventory passes. Look for an [active build or reindex](https://www.postgresql.org/docs/18/progress-reporting.html#CREATE-INDEX-PROGRESS-REPORTING) and incomplete partition attachment before escalating. Ask the owner to inspect migration history. Verify that the intended indexes become valid.

For any plan-based test, use application-approved examples and representative parameters in an isolated environment. [EXPLAIN ANALYZE executes the statement](https://www.postgresql.org/docs/18/sql-explain.html). Keep the observer passive even when a plan would resolve uncertainty.
