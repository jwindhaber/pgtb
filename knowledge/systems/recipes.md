---
topic: Expressive analytical programs and reusable recipes
tags: [DuckDB, Arrow, Python, CPython, Monty, uv, UDF, recipe, replay, provenance, notebook]
basis: source-synthesis-and-hypotheses
local_trials: none
---

# Which analyses need full Python, and what makes them reproducible?

[Research index](../README.md) · [Monty assessment](monty.md) · [Agent execution choices](code-mode.md) · [Historical evidence](history.md) · [Product plan](../../docs/agent-analysis.md)

See the [framework assessment](analysis-frameworks.md) for Jupyter kernels, marimo, ordinary Python and testing a recipe after its authoring session disappears.

**Review · 2026-12-23.** The ability to ask an unforeseen question depends on measurement coverage, the operations available over those measurements and the ability to bring a new computational method. Assess each independently. No local execution experiments yet.

## RECIPE-01 · Expressiveness depends on the data and the runtime

A program can invent a test on captured evidence, even if the collection-time evaluators know nothing about it. Publishing only ranked statements or existing findings loses the population needed by novel tests. Publishing detail still does not restore absent client timings, earlier definitions or sub-interval event order. Begin with [interval semantics](../statistics/intervals.md) and [the retained evidence contract](agent-access.md).

| Question | Appropriate starting point | What would move it elsewhere? |
| --- | --- | --- |
| Which query families changed mix across windows? | Set-oriented DuckDB analysis | Small known comparison may fit direct calls. See [the reversal fixture](../experiments/code-mode.md). |
| Which follow-up should run after inspecting the result? | Agent host or restricted Monty program over named observations | A test depending on a specialized library exceeds [Monty's package model](https://pydantic.dev/docs/monty/limitations/). |
| Does recovery after a burst depend on its size, accounting for censored events? | General Python with a suitable statistical library and DuckDB for alignment | Simple, fully observed cases may fit SQL. Correlation with an unrelated periodic job remains an alternative. |
| Does a new algorithm need all individual values? | Keep them in the data worker and use batches or an algorithm with explicit memory requirements | A small model response does not imply a small computation. Some algorithms genuinely need global state. |

### How to cross the Python boundary

- [DuckDB 2.0 · lazy relations](https://duckdb.org/docs/2.0/clients/python/relational_api.html) describes lazy SELECT relations. Reusing an expression can repeat work. Compare repeated evaluation with temporary materialization for a common intermediate. A named handle alone does not establish that a scan was cached.
- [DuckDB 2.0 · Arrow result streaming](https://duckdb.org/docs/2.0/guides/python/export_arrow.html) distinguishes a relation reader from a reader called after connection execution. In the reviewed version the latter can copy the entire result first. A partly consumed relation reader occupies its connection. Test peak memory and cancellation on the exact build. A stream of output batches cannot eliminate a blocking sort or join inside the engine.
- [DuckDB 2.0 · Python and Arrow functions](https://duckdb.org/docs/2.0/clients/python/function.html) supports user functions over scalar values and Arrow batches. Batch boundaries can split a time series. A recovery test must carry state across boundaries or partition the work correctly. Check null handling, exceptions and assumptions about deterministic values. Compare with plain SQL and a hand-computed fixture.
- [DuckDB's execution model](https://duckdb.org/security) gives submitted SQL the authority of the engine process. The [Monty trust model](https://pydantic.dev/docs/monty/concepts/security/threat-model/) places host callbacks outside its protections. The combined SQL and CPython environment belongs in a dedicated analytical worker with a scoped input snapshot. This permits general computation without sharing the live collector's credentials or failure domain.

**Discriminating test.** Ask one team to prepare a workload and a second to devise a new question after the dataset is fixed. Give SQL, restricted Python and full Python the same inputs. Count required changes to PGTB, dependencies added, evidence moved, peak space, correctness and time to a reproducible answer. Include a question no available data can support. Correct abstention is a positive control for evidentiary limits.

## RECIPE-02 · Saving source and reproducing a finding are separate tests

[Workflow Run RO-Crate · process and execution records](https://www.researchobject.org/workflow-run-crate/profiles/process_run_crate/) separates the procedure from the record of its execution. A practical interpretation is to keep portable source, parameters and prerequisites separate from a run's input revision, actual environment, branch choices, artifacts and conclusions. A signed-off method may still have an inconclusive run. A saved investigation need not adopt the entire metadata standard.

**Authoring and dependencies.** [Papermill · parameterized notebook runs](https://papermill.readthedocs.io/en/latest/usage-execute.html) separates an input notebook, parameters and executed output. [marimo · notebook as a script](https://docs.marimo.io/guides/scripts/) shows how an editable notebook can also run without an editor. A notebook is one authoring option. Plain SQL and Python files are sufficient for many analyses. For a single-file study, [uv · script dependencies and locking](https://docs.astral.sh/uv/guides/scripts/) supports inline metadata and script locking. For multiple modules, [uv · project layout and lockfiles](https://docs.astral.sh/uv/concepts/projects/layout/) and [uv · locking and syncing](https://docs.astral.sh/uv/concepts/projects/sync/) describe resolved dependencies and checking the lock without automatically updating it. Choose one dependency authority. Inline script metadata can bypass project dependencies.

**Reproducibility limits.** A lockfile alone does not preserve the input, operating system, native libraries, interpreter, database engine or order of rows. [DuckDB 2.0 · nondeterminism](https://duckdb.org/docs/2.0/operations_manual/non-deterministic_behavior.html) covers unstable order and floating-point effects. [NumPy · random stream compatibility](https://numpy.org/doc/stable/reference/random/compatibility.html) explains the conditions for repeating pseudorandom streams. Store the environment identity, exact inputs where retained, library versions, algorithm, seed, stable tie-breaks and expected tolerances. An input fingerprint can detect a mismatch but cannot recreate deleted data.

| Test | Expected evidence |
| --- | --- |
| Repeat from empty scratch with the same inputs | Identical keys, counts and exclusions. Compare floating results against documented tolerances. Compare chart data separately from rendered bytes. |
| Run with different chunk sizes and input order | Same mathematical result where order should be immaterial. Declare explicit ordering for sequence-sensitive algorithms. |
| Drop a hidden temporary view or remove an undeclared package | A clear missing dependency or successful rebuild from declared earlier steps. |
| Substitute a later workload | A distinct run and compatibility report. Test whether the explanation generalizes independently of technical replay. |
| Replace the method with a built-in check | Compare with an independent driver ledger, prior recipe and failing counterexamples. Agreement between two implementations alone cannot establish database behavior. |

**Status.** All tests proposed. Record results through the [experiment protocol](../experiments/README.md).
