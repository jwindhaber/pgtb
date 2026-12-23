# PGTB research wiki

Keep PostgreSQL mechanisms, hypotheses and reproducible evidence here. Use the notes to find the best available explanation and the experiment that could change it. Product behavior and acceptance criteria live in [the project plans](../docs/README.md).

**Evidence status at initial import.** PostgreSQL 18 is the main reference, with selected comparisons across 16–19. No local database experiment has run. Published behavior, hand calculations, project examples and hypotheses carry different weight. See [dated changes](log.md) and [experiment records](experiments/README.md) for subsequent evidence.

## Start here

| If you know… | Open |
| --- | --- |
| A symptom or check ID | [58 investigations and search terms](checks.md) |
| A PostgreSQL field, view, setting or privilege | [Field names, units and evidence](statistics/fields.md) |
| A claim ID or an assumption that might be wrong | [Claim and method directory with downstream checks](claims.md) |
| A broad question, such as why UUID inserts slow down | [Question routes and unresolved tests](open-questions.md) |
| An agent investigating retained observations | [CLI, MCP, private API and offline access](systems/agent-access.md) · [Worked example and evaluation](experiments/agent-investigations.md) |
| Access to a running collector from a laptop | [Remote CLI, TUI, reports, Kubernetes connections and agent reuse](systems/remote-access.md) |
| Code Mode, programmatic tool calling or CLI scripts | [Execution options and safeguards](systems/code-mode.md) · [Workload mix example and benchmark design](experiments/code-mode.md) |
| An agent inventing a new analysis over Parquet | [Monty, DuckDB, community evidence and a worked investigation](systems/monty.md) |
| Why choose Monty over a running Python kernel? | [MONTY-05 · latency methodology and suspension](systems/monty.md) |
| Full Python, DuckDB SQL, reusable recipes and replay | [Analytical freedom and reproducibility](systems/recipes.md) · [Product direction](../docs/agent-analysis.md) |
| Jupyter, marimo, native Python or another analysis framework | [Comparison, agent integrations and decision tests](systems/analysis-frameworks.md) |
| The topic of an earlier planning session | [All planning chapters mapped to research](corpus.md) |
| A source, project name, version or R number | [Source register](sources.md) |
| An assumption to verify or invalidate | [Test design](experiments/method.md) · [Run record](experiments/README.md) |
| A new source or correction to integrate | [Agent workflow and wiki design](maintenance.md) · [Log](log.md) |

**Lookup rule.** Open the smallest relevant section, follow a competing explanation, then inspect the upstream source or dated result for the applicable version. Search the exact claim ID for corrections. A check ID such as P04 names an investigation. HOT-01 names a testable proposition. R068 names an upstream reference.

## Shared research

| Evidence area | Read first | Use it to decide |
| --- | --- | --- |
| Collection | [Extensions and permissions](statistics/providers.md) · [Version matrix](statistics/compatibility.md) | What can this server and role measure? |
| Statistics | [Counter intervals](statistics/intervals.md) · [Statement outcomes](statistics/statement-counters.md) | Can these observations be combined? |
| Query plans | [Attribution and loops](statistics/plan-evidence.md) · [Query cases](investigations/plans.md) | What work did the plan actually do? |
| Index internals | [WAL records](internals/wal-evidence.md) · [Locality](internals/btree-locality.md) · [HOT](internals/heap-only-updates.md) | What can page evidence prove? |
| Index usage and space | [Search counts, table size, TOAST and tablespaces](statistics/index-usage.md) | What counts as a search and which bytes belong in the denominator? |
| Capacity | [PGTune](configuration/pgtune.md) · [Container evidence](systems/resource-evidence.md) | Which assumptions need operational measurements? |
| Observation | [Rust, Kubernetes and CNPG](systems/observer.md) · [Reading history](systems/reporting.md) | What changed, when and under which identity? |
| Headless access | [HTML reports, private access and scheduled delivery](systems/headless-reports.md) | How can I request a report or adjust sampling from outside the cluster? |
| Retention | [History sizing and storage](systems/history.md) | What data and resolution survive a long capture? |

## Find a question

| Research note | Where to start | Evidence that would settle it |
| --- | --- | --- |
| [PGTune and configuration baselines](configuration/pgtune.md) | How do workload, memory and connection assumptions change the answer? | Pinned calculator examples for arithmetic, controlled load for actual impact |
| [Catalog analysis](schema/catalog-analysis.md) | Which index paths overlap and what does a schema snapshot miss? | Independent fixture DDL, dependency checks and plans with one path varied at a time |
| [Statement counters and rollbacks](statistics/statement-counters.md) | Does a statement that completes before a rollback count as a call? | Client completion log, transaction outcome and independent counter snapshots |
| [B-tree locality](internals/btree-locality.md) | Can scattered inserts touch many leaf pages without causing splits? | Two readings of the same bounded WAL range and a matched control |
| [Heap-only updates](internals/heap-only-updates.md) | Can an included column change the cost of updates even when row versions stay on the same page? | Paired fixtures, physical row locations and update counters |

The [evidence map](../docs/evidence-map.md) and [diagnostic catalog](../docs/check-catalog.md) are starting points for further research. A catalog entry can depend on multiple claims. A claim can affect several checks. Keep technical findings in one place and link to them.

## Using and correcting the notes

1. **Find the precise claim.** Search by topic, PostgreSQL view or claim ID. Check the version, conditions and linked sources. A citation establishes what a source says. A hypothesis is a prediction to test.
2. **Before making a change**, select a small experiment with a control and a clear way to disprove the prediction. Recheck upstream references when versions or assumptions change. Use the [Docker lab plan](../docs/validation.md) for experiments involving a real database.
3. **Record two answers separately.** What did PostgreSQL actually do? Did the implementation accurately measure and explain it? Use the [experiment protocol and record](experiments/README.md). A domain experiment can precede any implementation.
4. **Update the claim when evidence changes it.** Link the dated result, state the tested conditions and explain why the conclusion changed. Mark a contradicted statement in place so search results cannot present it unqualified. Preserve the earlier wording and counterexample. If the explanation changes materially, assign the replacement its own ID.
5. **Follow the consequences.** Search for references to the affected ID or mechanism. Review related checks and add a regression case for any implementation error. Never adjust expected results solely to make a failing test pass.

## Evidence vocabulary

| Term | Meaning |
| --- | --- |
| Documented | A primary reference describes the mechanism. Record the version and link. |
| Hypothesis | An explicit prediction that still needs a test. |
| Supported in scope | Independent measurements agreed with the prediction under the recorded conditions. |
| Contradicted in scope | A valid counterexample conflicts with the claim as written. Retire that wording or narrow the scope. |
| Inconclusive | The condition was absent, the measurements were ambiguous or the trial lacked enough power. Keep competing explanations open. |
| Superseded | A more precise claim replaces this one. Link both directions and retain prior evidence. |

Keep **source basis** and **experiment outcome** separate. A documented claim can still encounter contradictory evidence. Preserve results for different PostgreSQL majors, extension builds and workloads separately. One counterexample can disprove an “always” claim. A noisy timing run rarely settles a performance trend.

## Adding material

Keep notes short and searchable. Use the existing topic files as examples. Include a stable claim ID, source basis, scope, prediction, alternative explanations, independent measurement, control, falsifier and links to results. Prefer primary references, summarize relevant details and keep raw database contents, credentials, SQL literals and WAL out of the repository. Record durable summaries and reproducible inputs instead.
