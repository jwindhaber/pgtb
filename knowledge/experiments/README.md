# Experiment protocol and result record

[Research index](../README.md) · [Bounded Docker lab](../../docs/validation.md)

[Choosing an experiment](method.md) · [Unresolved claims](../open-questions.md) · [Research changes](../log.md)

**No completed runs yet.** This is a protocol and blank record. Create a separate dated Markdown result when an experiment is performed. Use one result per materially distinct environment or comparison. Link it from the relevant claim and from the test or fixture description.

## Before the first run

- Write down the claim and scope, the expected observation, a counterexample and the decision rule. For exact counts specify what qualifies and require exact agreement. For timing effects choose a meaningful change, repeats and noise tolerance in advance. Keep the original prediction even if the outcome is surprising.
- Pick an independent reference. A driver ledger can establish completed operations. A separate database client can read counters. A native inspection utility can cross-check a decoder. Record any common dependence, such as two tools reading the same WAL. Comparing a TUI and a report that share an aggregation engine checks consistency only.
- Make the experiment repeatable from a clean, disposable fixture. Use the project's lab size and resource guards. Keep measurement windows, identities and resets aligned. Change one factor, include a negative control and check that the intended condition actually occurred.
- Where timing or contention matters, run with monitoring absent and present, leaving instrumentation otherwise unchanged. Alternate order, repeat and report spread. Separate instrumentation cost from client polling cost.

## How to interpret a disagreement

| Independent database evidence | Implementation comparison | Action |
| --- | --- | --- |
| Supports the scoped claim | Agrees | Record the conditions, coverage and remaining limits. |
| Supports the scoped claim | Disagrees | Investigate collection, aggregation, units or explanation. Keep the evidence and add a regression test. |
| Contradicts the claim | Accurately reports the unexpected result | Correct the research note. Review callers that still depend on the old conclusion. |
| Contradicts the claim | Repeats the old prediction or misreports the data | Correct the claim and fix the implementation independently. Preserve the counterexample as a regression fixture. |
| Control failed, measurement window differs or signal is too weak | Any result | Mark the research inconclusive. Repair the fixture or narrow the question. Evaluate only the implementation properties that still have valid reference data. |

A faithful counter value and a misleading recommendation can coexist. Evaluate the metric and its interpretation separately. Distinguish an unavailable optional extension from a measured zero. Synthetic replay is useful for arithmetic and error handling. It cannot establish behavior on a live PostgreSQL server.

## Result template

Use a filename such as `YYYY-MM-DD-claim-id-run-id.md`. Replace the placeholders only with observed facts. Use *not run* for a missing comparison.

| Field | Record |
| --- | --- |
| Identity | Run ID, UTC time, linked claim ID and exact wording or revision under test |
| Environment | Server version and image digest, extensions and versions, observer visibility, relevant settings, CPU, memory, storage and host limitations |
| Reproduction | Fixture revision, sanitized invocation, schema and seed, workload mix, clients, warm-up, sample bounds, repetitions and cleanup |
| Prediction | Expected direction or exact value, decision rule and what would disprove it |
| Control and validity | Control result, evidence that the stimulus occurred, resets, evictions, scope, missing data and observer cost |
| Independent observations | Source and method, raw counts or summarized values with units, denominators, per-run variability and supporting artifact references |
| Database verdict | Supported in scope, contradicted in scope or inconclusive. Explain the scope and alternative explanations. |
| Implementation verdict | Tested revision, inputs, independent expected values, actual output, measurement and interpretation verdicts. Use pass, fail, inconclusive or not run. |
| Follow-up | Which claim changed, replacement ID if needed, affected decisions, regression test and link to any rerun |

## Worked decision, hypothetical only

Suppose a valid write batch touches many original B-tree leaf pages with zero splits. This would refute a claim that scattered writes **always** cause splits in that batch. It would leave the separate question of whether the writes were slower unanswered. If an observer reported zero splits but declared the keys well localized solely from that zero, its counting would pass and its interpretation would fail. See [the locality experiment](../internals/btree-locality.md).
