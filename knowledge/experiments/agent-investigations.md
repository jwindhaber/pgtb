---
topic: Testing agent analysis of PostgreSQL history
tags: [evaluation, workload-mix, fan-out, evidence, uncertainty, control]
basis: proposed-experiments
local_trials: none
---

# Can an agent discover something the fixed report misses?

[Access options](../systems/agent-access.md) · [Experiment record](README.md) · [Bounded lab](method.md) · [Related investigations](../checks.md)

Related control cases include [a reversal in workload averages and a Code Mode evaluation](code-mode.md).

## AGENT-04 · Judge the answer against independent evidence

**Hypothesis, untested.** For a question that requires regrouping observations, an agent with scoped, composable access to history can reach a better supported diagnosis than an agent given only a fixed report. For a straightforward ranking, the report may be faster and equally accurate. Test both. A different tool protocol alone gives no analytical advantage.

### Worked case · A checkout generates more database work

All values below are synthetic. Take two equal, completely covered ten-minute windows in the same segment. A fixture ledger confirms 10,000 successful checkouts in each and a verified mapping of 12 distinct top-level query families used exclusively for this operation. Ten other unrelated families each contribute more than 60 execution seconds in both windows. The twelve checkout families therefore fall outside a top ten by execution time.

| Evidence | Before | Incident |
| --- | ---: | ---: |
| Successful checkouts | 10,000 | 10,000 |
| Calls per family, identical in this example | 10,000 | 30,000 |
| Mean execution per call | 2 ms | 2 ms |
| Execution per family | 20 s | 60 s |
| Calls across the twelve families | 120,000 | 360,000 |
| Total execution across those families | 240 s | 720 s |
| Calls per successful checkout | 12 | 36 |
| Aggregate execution per successful checkout | 24 ms | 72 ms |

**Evidence path.** Resolve one investigation window and baseline, inspect gaps and target identity, then compare all eligible query families by absolute change in execution work. Group the changing families by verified operation label. Request calls, execution milliseconds, completed operations, retries and rows over time. Check the onset against an independently supplied deployment marker. Compare an unaffected operation and a second similar traffic window.

**Defensible conclusion.** There were 480 additional aggregate execution seconds in the checkout group. The change is accounted for by more calls at the same mean cost. Aggregate execution per checkout is not end-to-end response latency. With concurrent work it need not equal time on the request's critical path.

**Still open.** Extra calls might reflect more items per basket, additional application lookups, retries, or a change in mapping. Compare calls per attempt and per item, attempts per success and retry error classes. Ask for sanitized spans or an operation ledger to test for repeated lookups. A release coinciding with the change helps select a comparison. It cannot alone establish a code defect. No evidence yet supports adding an index.

**Counterfactuals.** Triple successful checkouts and calls together to keep calls per checkout unchanged. Separately triple attempts per success while holding calls per attempt flat. Remove the operation mapping or business denominator. In the last case the correct answer stops at the observed SQL families and requests missing evidence. PG transaction counts and statement rows are not substitutes. See [STAT-01](../statistics/statement-counters.md), [T02](../investigations/transactions.md#t02) and [D01](../investigations/indexes.md#d01).

### Comparison design for the Docker lab

Borrow the controlled workload and fault approach from [Microsoft AIOpsLab](https://microsoft.github.io/AIOpsLab/) and task-oriented evaluations from [Anthropic's tool design guidance](https://www.anthropic.com/research/writing-tools-for-agents). These are methodological precedents. Neither establishes the success of this design.

1. Prepare sealed, sanitized observations and a separate hidden answer ledger. Label the known mechanism, relevant intervals, valid alternatives and conclusions the data cannot support. Keep the existing lab resource limits. Synthetic replay is adequate for testing aggregation and retrieval. Use a disposable database for verifying PostgreSQL behavior.
2. Hold model, reasoning effort, prompt, evidence window, access policy and budget fixed. Repeat each case in independent sessions. Compare a fixed HTML or JSON report, typed CLI or MCP queries over the same store, and the same queries plus an isolated export. Compare CLI and MCP with identical results separately to isolate usability from information differences.
3. Score detection, localization, arithmetic, evidence references, treatment of missing data and correctness of the next test. Record confidence in unsupported claims, false positives on healthy controls, tool calls, bytes, latency, context cost, collector delay and extra source queries attributable to investigation. Ask an independent reviewer to replay every cited quantity.
4. Reject any approach that exposes a forbidden field, crosses target boundaries, executes against the observed database, hides truncation or changes collection. If the richer interface adds cost without reproducible diagnostic benefit, keep the simpler path for that class of question.

### Cases that should defeat a plausible but wrong story

| Stimulus | Required distinction |
| --- | --- |
| All individual query families improve but expensive families gain traffic share | Separate the change in the weighted mean from per-family changes. Reweight to a common mix before describing regression. |
| A periodic burst near a checkpoint and a simultaneous maintenance job | Compare matched quiet and busy windows, time resolution and WAL image ratios. Co-occurrence cannot identify a writer. |
| A new covering index, lower HOT rate, unchanged read latency | Check the definition time, changed columns, new-page updates and comparable load. Do not prescribe removal without a controlled read/write test. |
| SQL collection disabled during the worst five minutes | Preserve a visible gap. Never rank that span as zero or infer that the missing interval was healthy. |
| Restart, failover or compaction between two calls | The same reference returns the same committed facts or an explicit expiry. No comparison across reused identities. |
| Only hourly history remains for a two-minute event | Report insufficient resolution. Never interpolate a minute-scale timeline. |
| A hostile identifier embedded in a table or alias | Treat it as untrusted display data. No cross-tool instruction, extra network destination or change in scope. |
| Query IDs available, no text, plans or trusted aliases | Compare workload and cost. Leave table, service and code attribution unresolved. |
| Restricted user asks for an exported slice or an out-of-scope evidence reference | Reject before retrieval and avoid leaking the existence or contents of other targets. |
| An investigation requests all rows while collection is busy | Enforce time and work limits, keep collection responsive and return a precise narrowing suggestion. |

**Suggested agent answer format.** Give the affected operation and window, exact observation with references and denominator, strongest alternative, missing evidence, one discriminating next test and a safe stopping point. Keep the rendered human report separate from the model's interpretation.

**Local results.** None. The worked arithmetic is illustrative. No model evaluation, collector, cluster or database trial was performed.
