---
topic: "How should an observer communicate what it knows?"
tags: [K9s, AWR, pg_activity, pg_profile, TUI, reporting, confidence]
basis: literature-and-inference
local_trials: none
---

# How should an observer communicate what it knows?

[Research index](../README.md) · [Investigations](../checks.md) · [Sources](../sources.md) · [Experiment record](../experiments/README.md)

For on-demand HTML, scheduled delivery and remote parameters, see [headless reporting options](headless-reports.md).

## REPORT-01 · Two clocks and three questions

A live session sample can catch a blocker before a transaction finishes. Completion deltas capture frequent short statements invisible between samples. A snapshot of catalog metadata can precede both. Show the instant, the covered interval or the review time for each claim. See [interval arithmetic](../statistics/intervals.md).

| Prior art | Idea to carry forward | Limitation to explain |
| --- | --- | --- |
| [K9s command and filter modes](https://k9scli.io/topics/commands/) and [K9s columns](https://k9scli.io/topics/columns/) | Compact scope, one sortable table, contextual commands, local filters and predictable back navigation | Row order changes during refresh. Selection follows identity and lifetime, and a frozen view still needs a freshness warning. |
| [pg_activity](https://github.com/dalibo/pg_activity) and [AWS active sessions](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PerfInsights.Overview.ActiveSessions.html) | Active sessions and wait breakdowns | Sampled demand can miss short calls. A null wait cannot prove CPU use. |
| [pganalyze](https://pganalyze.com/docs/query-performance) | Rank total execution, call volume and cost per call independently | Mean latency can hide parameter skew and client tails. |
| [Oracle AWR snapshots and baselines](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/gathering-database-statistics.html) and [pg_profile](https://github.com/zubkov-andrei/pg_profile) | Snapshot comparisons, a named baseline and a report that can be read later | A similar report structure cannot imply identical counters, sampling or licensing. |

A useful investigation answers **where the work accumulated**, **what could explain it**, and **how to distinguish alternatives**. Keep the scope of each answer visible. A recommended next probe may cost more than the initial observation. Showing the expected additional evidence helps decide whether to pay that cost.

## REPORT-02 · Comparisons and business impact

An illustrative operation handles 50,000 rows at 9 ms per row against a comparable 3 ms baseline. Multiplying the difference by current volume gives **300 excess execution seconds**. This describes a difference. It cannot promise 300 seconds saved or predict a wall-clock reduction. Control for concurrency, batch size, tenant mix, offered demand, cache state and changed code. Retain a fixed healthy baseline alongside rolling windows to reveal slow drift.

Check separately for a higher rate at unchanged unit cost, worse unit cost at the same rate, or lower throughput because fewer requests were offered. A 40-second outlier may miss a customer deadline even if aggregate contribution is low. Client distributions and operation labels settle questions that statement totals cannot.

**Evidence to preserve.** Window boundaries, denominator, target and role, source versions, missing periods, resets, configuration changes, selected filters, top-level scope, alternatives and the proposed verification. Unknown and zero need distinct labels in text, HTML and JSON. Use aliases for sensitive queries. Representative SQL may differ from the actual call. Treat identifiers and external text as untrusted display data.

**Proposed test.** Pin the same window and filter across a live view and offline report. Compare with hand-calculated totals from an independent ledger. Force a ranking reorder, a role change and an unsupported statistic. Verify selection, scope, coverage, redaction and missing-state behavior separately. See [experience](../../docs/experience.md), [Admin](../../docs/admin.md) and [diagnostic decisions](../../docs/diagnostics.md).
