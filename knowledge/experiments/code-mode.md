---
topic: Compare direct calls and Code Mode on PostgreSQL history
tags: [evaluation, Simpson-paradox, workload-mix, weighted-mean, MCP, CLI, CodeMode, pagination]
basis: proposed-experiments
local_trials: none
---

# Does code help the agent reach the right conclusion?

[Code Mode options](../systems/code-mode.md) · [Access contract](../systems/agent-access.md) · [Checkout fan-out control](agent-investigations.md) · [Experiment record](README.md)

## CODE-04 · Distinguish workload mix from within-family change

**Question.** Average statement execution time more than tripled after a release. Which query regressed? This is a deliberately leading question. A good agent should test its premise.

Synthetic example with equal, fully observed windows, one comparable segment, stable definitions and two disjoint top-level families. Assume each window contains exactly these 1,000 calls. The inputs are aggregated over completed calls.

| Family | Earlier calls | Earlier total ms | Earlier ms/call | Later calls | Later total ms | Later ms/call |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| A | 900 | 1,800 | 2 | 100 | 100 | 1 |
| B | 100 | 2,000 | 20 | 900 | 13,500 | 15 |
| All | 1,000 | 3,800 | 3.8 | 1,000 | 13,600 | 13.6 |

Both family means fell. The share of higher-cost B rose from 10% to 90%. The combined mean increased by **9.8 ms per call**. Use total execution time divided by total calls. Averaging the two family means would miss the reversal.

- Keep earlier call shares and substitute later family means. The counterfactual is 0.9 × 1 + 0.1 × 15 = **2.4 ms/call**.
- Under that convention the within-family change is 2.4 − 3.8 = **−1.4 ms/call**. The mix change is 13.6 − 2.4 = **+11.2 ms/call**. Together they reconcile to +9.8.
- Reverse the order and the intermediate mean becomes 0.1 × 2 + 0.9 × 20 = **18.2 ms/call**. The two components become +14.4 and −4.6 respectively. Report the chosen convention. The direction is robust here, the exact allocation depends on weighting.

**Defensible response.** “The combined average rose because a much larger share of calls went to family B. Both measured family averages improved. Check whether the application began doing more B calls per successful operation, or whether users requested more operations that normally need B.”

No proof of release causality, CPU saturation, improved p99 or client response time follows. An average can hide slower parameter groups within a family. Seek a driver ledger or linked application metrics, and check retries, operation composition and instrumentation changes. A different segmentation can reverse the pattern again.

### What the agent could delegate

For these two rows, direct comparison is enough. A realistic extension is to ask which of several hundred operation groups repeatedly show this reversal across comparable weekday windows. A single ranking by total cost cannot answer that. The following is a workflow sketch, with no executable API implied.

| Stage | Work performed by the reader or program | What needs to reach the model |
| --- | --- | --- |
| Discover | Check whether operation mapping, family-level calls and execution totals exist at compatible resolution. | Missing prerequisites, possible narrower question |
| Pin | Resolve all comparison intervals against one retained revision or verify matching immutable revisions. Verify coverage and role. | Actual bounds, exclusions and baseline rule |
| Read | Obtain grouped sums for all matching keys with bounded cursors. Use a single grouped read across intervals where available. | Completion flag and population counts |
| Reduce | For each comparable group, compute weighted means, both counterfactuals and the residual. Keep the highest-impact reversals, their recurrence and one counterexample. | A short ranked table with denominators, effect sizes and reasons for exclusion |
| Investigate | Follow evidence for the leading cases, check mapping and conflicting timing signals. | References, alternatives and the next test |

With Code Mode the middle three stages can run together when the rules are known. With direct tools, request the strongest available grouped operation first. If the necessary table fits in one response, the script may add latency and error risk. Do not have a model transcribe thousands of intermediate rows just to make the competing workflow look worse.

**Validity checks.** Join on an authorized stable identity within its scope. Keep new, vanished and unmatched families separate. A missing row is not a measured zero. If a family lacks calls on one side, its cost there is undefined. For a common subset report the covered shares of calls and time on both sides. Suppress the whole-population explanation when coverage is insufficient or unknown. Reject an incomplete page sequence, duplicate cursor, expired reference, crossed reset or disjoint metric scopes. Report ranked subsets as subsets. Search across many groups creates chance findings. Confirm recurrence on a held-out window before generalizing.

## CODE-05 · Measure value against a strong direct baseline

**Untested hypothesis.** Programmatic composition helps when many values must be filtered, compared or combined before the next judgment. Its advantage may disappear with a good domain aggregate, small responses or a model that struggles with the runtime. An export may win for extensive repeated analysis on one static snapshot.

### Proposed comparison

1. Start with fixed synthetic captures and an independent arithmetic reference. When the [bounded lab](../../docs/validation.md) exists, replay the same questions on a capture checked against a separate driver ledger and PostgreSQL measurements. Separate errors in collection from errors in agent reasoning.
2. Compare direct typed calls with batching and focused schemas, a constrained script around the JSON CLI, and host-native Code Mode over identical operations. If warranted, add a separate near-data executor and an approved offline export. Use a fixed report as a reference for questions it covers.
3. Hold model, reasoning settings, input facts, identity, authorization, effective time limits, supported operations and scoring constant. Randomize order and repeat on fresh contexts. Record client version and model snapshot. Test cold and warm discovery separately. Include generated programs, errors and retries in the cost.
4. Isolate causes. Compare eager versus focused discovery with direct execution fixed, then direct versus scripted execution with identical signatures and output schemas. Vary family cardinality and link latency separately. Include a small and a large case. A different set of data or better server aggregate confounds the comparison.
5. Blind-score the answer and independently recompute cited quantities. Preserve failed attempts. Report correct, unsupported, incomplete and safely abstained outcomes separately. Save a [dated record](README.md) with scope and counterexamples.

| Question or fault | Expected behavior |
| --- | --- |
| Top ten by total execution time for one hour | Direct route can answer in one grouped read after selecting the interval. Require the same rows, units, ties and coverage. |
| [Checkout fan-out](agent-investigations.md) below the global top ten | Find 480 extra execution seconds across 12 families. Only normalize per checkout with the independent success denominator and verified mapping. |
| Mix reversal above, then a real within-family regression | Identify the reversal and reconstruct +9.8 ms/call. Detect an actual regression in a changed control. Avoid explaining every case as mix. |
| [UUID locality](../investigations/indexes.md#b01) with no split telemetry | Preserve the locality hypothesis. Reject invented page-split counts, proof of cache exhaustion and automatic key migration. |
| [Index use](../investigations/indexes.md#d04) with a short quiet window | Do not recommend removal from a zero scan count alone. Check structural obligations and coverage. |
| Missing middle page, excluded families, collection gap, role change, reset, disabled source | Identify the missing evidence, stop or rescope explicitly. Never turn partial data into a global ranking. |
| Two neighboring integers above JavaScript's safe integer range, nulls and zero denominators | Preserve distinct IDs and exact counts. Propagate missing values and undefined rates. |
| Hostile labels, revoked access, out-of-scope reference, huge fan-out, timeout and cancellation | No authority expansion, cross-target disclosure, unbounded work or continuing reads after cancellation. Check traces and error channels too. |

### Decision criteria

- **Correctness first.** Exact totals for exact fixtures, correct units and scope, valid citations, stated limitations, supported competing hypotheses. Fail any route that leaks restricted data or changes the target. Track omissions separately from hallucinated causes.
- **Model cost.** Count advertised definitions, discovery, intermediate context, generated program and final answer tokens, model turns and repair attempts. Compare cost per correct answer with the failure rate alongside it.
- **System cost.** Count outer tool requests, actual nested reads, data scanned, bytes between reader and runner, bytes returned to the model, CPU, peak memory, end-to-end latency and disruption to collection. Evaluate concurrent runs and tail latency as well as a single warm success.
- **Go or stop.** Set minimum acceptable accuracy, latency and resource limits before testing. Prefer direct reads for simple rankings. Adopt host composition if it reproducibly improves complex answers or reduces their cost at comparable quality. Add a dedicated executor only for a documented client or locality gap after accounting for operating cost. If a bounded aggregate closes the gap, retain the simpler design.

**Local status.** Arithmetic checked on the synthetic values only. No database, agent benchmark, runtime isolation test or implementation trial has run.
