# Open-ended analysis and reusable recipes

[Roadmap](README.md) · [Rust components](architecture.md) · [Storage](storage.md) · [Validation](validation.md) · [Research on execution and replay](../knowledge/systems/recipes.md)

**Product direction · 2026-12-23.** An analyst or agent should be able to ask a question nobody anticipated when PGTB shipped, implement a method against the captured evidence, and save it for another investigation. Make this a core capability alongside the 58 proposed checks. Use Jupyter for interactive Python, plain Python and DuckDB SQL for repeatable runs, and optionally marimo for presentation. Client grammar, adapters and deployment details remain proposals. No bundled model is required.

**Acceptance test.** After the interfaces are frozen, give an agent a previously unseen question about a recorded workload. It must be possible to derive a new measure, combine different sources, try a counterexample, produce a chart and let a second user repeat the investigation without changing Rust, adding an MCP tool or rebuilding the collector. If the observations cannot answer the question, identify the smallest missing measurement. Distinguish that outcome from an inadequate analysis interface.

## A concrete investigation

> After a burst of inserts, do checkout reads stay slow even after the writes subside? Our five-minute reports look normal. I suspect this happens only after unusually large batches.

This example deliberately needs more than a ranking. The user suspects **delayed recovery**, so a comparison during the burst alone could miss the effect.

1. **Find suitable evidence.** Look up interval-level write activity, statement timing, application operation mapping, optional checkout timing and job events. Inspect resolution, collection changes, gaps, resets and clock alignment. If the capture only has five-minute summaries, stop short of a 30-second recovery claim.
2. **Build a local working table.** In DuckDB, align observations on comparable intervals and identity segments. Aggregate each input at its own grain first. Join batch events and checkout measures without multiplying a database-wide write counter by the number of statements. Preserve the unmatched events.
3. **Invent the measure.** Define the end of each burst from the job ledger, or label an inferred end as a proxy. Estimate recovery as the first of three consecutive eligible bins within a user-chosen margin of a matched quiet baseline. Identify bins with too few calls. Mark bursts without enough follow-up as censored. Do not silently drop them or assign zero recovery time.
4. **Try to disprove it.** Match quiet windows by time and load. Include pseudo-events and periods before the burst. Compare smaller and larger batches. Use full Python when useful for resampling whole events, sensitivity analysis or a time-to-recovery curve. Freeze the method before testing a different day. Report overlaps with checkpoints and competing jobs.
5. **Leave something usable.** Return a chart aligned to burst end, an event table including exclusions, the comparison, counterexamples and exact evidence links. A statement mean cannot establish client p99. Keep that distinction visible. Save the procedure with parameters for another workload.

The same facility should handle unrelated methods such as modeling the read/write trade-off for several index sets, finding an unexpected workload mix shift or correlating an external deployment timeline with changing statement costs. Avoid adding a backend method named after each hypothesis.

## What the agent can actually do

| Need | Planned capability |
| --- | --- |
| Discover unfamiliar data | Browse every retained dataset available for this investigation, including optional imports, entity definitions, time resolution, units, valid join keys, example rows, coverage and missing sources. Ask for details on demand. |
| Write new analytical SQL | Use general DuckDB SQL over the published snapshot. Permit CTEs, windows, recursive queries, subqueries, custom expressions, temporary tables, views, macros and reusable intermediate results in the job workspace. No fixed menu of expressions or mandatory translation through a PGTB query language. |
| Write a new algorithm | Run full CPython with declared libraries, local modules, parameterized scripts and user-defined functions. Support custom package environments beyond the starter scientific stack. Allow SQL and Python to alternate within a job. |
| Bring additional evidence | Add a versioned file such as a deployment log, job ledger, query mapping, application trace summary or resource series. Record its origin, clock, units, validity and join assumptions. Keep unverified links explicit. |
| Work interactively | Investigate in multiple steps. Name a derived table, inspect a sample, branch into two hypotheses, compare them and keep the useful branch. Return handles for large objects and support inspection, download and reuse. |
| Communicate the result | Author tables, charts, Markdown explanations, machine-readable findings, Parquet results and optional notebooks. Let a human inspect the calculation and source intervals without trusting a model's summary. |
| Carry a method forward | Search existing recipes by symptom, required evidence and output. Fork, parameterize, save, test, compare revisions, replay and nominate a method for inclusion in PGTB. |

**Scope of freedom.** Run analytical code against published observations, imported data and writable scratch space. Keep the original capture immutable. This gives programs freedom to create tables, install a declared scientific environment and experiment without changing the observed PostgreSQL instance. Missing historical signals remain missing. An agent may propose an additional future capture through the existing [collection controls](live-controls.md).

## Execution and deployment

```text
        Codex / Claude Code / Cursor / another agent / analyst
                         MCP or JSON CLI
                               │
                   Rust investigation service
                    ├─ evidence catalog and snapshots
                    ├─ job state, results and recipes
                    └─ execution options
                       ├─ DuckDB SQL
                       ├─ fresh CPython + DuckDB + Arrow
                       └─ Jupyter IPython kernel for exploration
                               │
              immutable input revision + job scratch space
                               ▲
             publish committed intervals and catalog facts
                               │
                headless or local SQLite collector
```

**Start with the most expressive route.** Prototype SQL files and full Python with DuckDB in the same analytical environment. Allow Python programs to register Arrow-backed functions, use libraries such as NumPy, SciPy, statsmodels and Polars, and write custom plots. Offer a ready-to-run environment and a way to declare extra dependencies or supply a versioned environment. A fixed library list would recreate the limitation at another layer.

**Interactive and repeatable execution.** A leased Jupyter kernel keeps variables and temporary relations across steps. A saved recipe runs in a fresh Python process or DuckDB session with declared inputs. Share the method between them. A lost kernel requires reconciliation and reconstruction of its state. Journal successful steps, mark partially executed steps and require clean replay before publishing a recipe. A notebook can document the work. An optional marimo app can present its results interactively without owning the core calculation. Neither a browser nor a kernel is required for a routine report.

The [framework assessment](../knowledge/systems/analysis-frameworks.md) compares Rust kernel clients with the Python reference client. The [shared history and jobs API](architecture.md#remote-access) gives conventional clients and agents access to the same pinned revision. Saving a method preserves its input references. Preserve the underlying bundle separately for durable replay.

**Local use.** Support analysis directly from a completed capture or exported directory on Docker Desktop. The Rust executable orchestrates optional analytical dependencies. Local capture, ordinary checks and reports still work without them.

**Kubernetes use.** An authorized analysis service reads published revisions beside the data. Use a worker process or Job for the requested runtime. Keep scratch, resource accounting and failure handling independent of collection. A local CLI or MCP adapter can connect to that service. Large datasets can remain near the cluster while a client receives summaries and requested artifacts. An offline bundle provides the same logical tables when a connection is unavailable. No pre-generated HTML report is needed.

## The evidence contract

Publish a versioned catalog of logical tables over actual retained data. Avoid making physical SQLite tables or S3 paths the public API. Provide both underlying observations where retained and convenient views with PGTB's [measurement semantics](measurement.md). Analysts can inspect, recompute or challenge built-in formulas.

| Logical family | Required context |
| --- | --- |
| Capture, intervals and coverage | Target and segment, source, UTC bounds, actual elapsed time, sample type, collection revision, visibility, resets, known gaps and resolution |
| Statement and database measures | Stable scoped identifiers, additive components including calls and time, units, unranked populations, exclusions, deallocation or truncation indicators |
| Activity, waits and job events | Sample versus event, clock, cadence, duration if known, source identity and mapping confidence |
| Relations, indexes and configuration | Effective-time definitions, structural links and validity bounds. Include uncertainty between inventory passes. |
| Imported observations | Dataset version, source scope, dimensions, clock offset, mappings, cardinality assumptions and unmatched records |
| Derived observations and findings | Parent datasets, recipe revision, producing step, parameters, supporting intervals and declared limitations |

Show a dataset's grain in words, for example “one statement identity per observed interval and source generation”. Publish supported joins, their expected cardinality and a way to inspect unmatched rows. Permit novel joins. Flag ambiguous mappings and unexpected multiplication in the result. Distinguish retained detail from rollups, and missing rows from measured zero.

Resolve relative windows once. Pin a manifest with exact inputs, schema revisions, source segments, watermarks and coverage. Optionally publish a fresh revision while sampling continues. Refresh explicitly into another run so a result cannot change under an existing investigation. Pinning a reference alone does not preserve expired inputs. Offer an explicit retained bundle for long-term replay.

For large histories, keep intermediate relations near the data. Filter partitions and columns early where possible. Use Arrow batches for Python algorithms that can stream, and materialize reusable intermediates when repeated scans cost more. The agent may deliberately inspect all rows. Paginate or return an artifact instead of truncating the population used by the calculation. Record scans, spill, peak memory, bytes transferred and actual returned rows.

## Client contract and investigation state

Use one public request and result model across [CLI and MCP](../knowledge/systems/agent-access.md). Preserve direct ranking, comparison and evidence operations. Add a few general operations for programs. The names below illustrate the contract.

| Action | Request | Result |
| --- | --- | --- |
| Discover and open | Target alias, window and optional baseline or saved bundle | Investigation reference, available tables and runtimes, policy, evidence coverage, expiry |
| Submit a step | Investigation, named parent steps, runtime, source text or recipe revision, parameters, inputs and environment | Run and step IDs, resolved versions, validation feedback and status |
| Monitor or cancel | Run reference | Progress, warnings, work counters, cancellation outcome and errors |
| Inspect or export | Result reference, optional projection, range or desired artifact | Typed schema, small preview, complete row count when known, provenance and retrievable artifacts |
| Save or branch | Selected steps and dependencies, purpose, parameter schema and checks | Editable recipe revision or a fork linked to its parent |
| Replay or apply | Saved revision plus original inputs or an explicit replacement capture | Fresh run, compatibility report and comparable outputs or specific missing prerequisites |

A step may include a whole multi-file program. No need for the model to submit a separate tool call per statement. Accept source through structured arguments, stdin or a bundle. Keep the interface useful for a client with no shell or native Code Mode. Long jobs return a reference that survives a client disconnect. A lost acknowledgement must be recoverable without starting duplicate work.

Allow an interactive scratch session, including temporary views and variables. Keep a journal of successful source steps and explicit dependencies. Branches reference immutable outputs or reproduce their prerequisites. Before saving, replay the selected steps from an empty environment. Surface hidden state, undeclared imports, manual edits and dependencies on expired objects. Keep a failed replay as a draft with an explanation.

## Recipes and the development cycle

A **recipe** is a reusable analytical procedure. A **run** records one application to particular evidence. A **finding** is an interpretation backed by one or more runs. A **runbook** can describe when to use a recipe and how a person should follow up.

Use an ordinary directory suitable for Git. Keep private captures and outputs separate from reusable source. A recipe can be SQL only, Python only or a sequence of typed inputs and outputs connecting multiple files. Use the same format for a personal method and a shared library.

| Proposed contents | Purpose |
| --- | --- |
| `recipe.toml` | Stable ID, version, purpose, symptoms, supported runtime, entry point, input contracts, parameters, expected output schema and compatibility |
| `README.md` | Hypothesis, assumptions, alternatives, interpretation, limits and recommended next test |
| `steps/` | Editable SQL, Python modules, optional notebook and named dependencies |
| `environment/` | Python and DuckDB versions, dependency lock, extensions and optional image digest |
| `tests/` | Small synthetic fixtures, expected outputs, counterexamples, tolerances and missing-data behavior |
| Separate run directory | Resolved manifest, source revision, parameters, method, outputs, execution log, evidence references, costs and verdict |

**Replay** uses the original revision, inputs and environment. **Apply** uses the same procedure against a different window or database capture with an explicit compatibility check. **Fork** changes the procedure while preserving its parent. Record a fresh run for each. Never present an application to newer evidence as reproduction of an older result. Keep anonymous one-off analysis possible without writing a manifest first.

### When a recipe becomes part of PGTB

1. **Explore.** Keep useful failures and counterexamples. The agent can propose a recipe from any successful branch. Record the original question and the distinction between an observation and a causal explanation.
2. **Save and share.** Re-run from clean state. Extract parameters and replace production identifiers with bindings. Add a positive case, a counterexample and a case that must remain inconclusive. Another client should discover and execute it without the original chat.
3. **Validate.** Use the [Docker lab](validation.md) and an independent reference. Test a second workload, incompatible versions, incomplete inputs, runtime cost and sensitivity to thresholds. Record what was confirmed and what failed in the [research wiki](../knowledge/experiments/README.md).
4. **Review the right destination.** Keep a specialized recipe in the library. Ship a broadly useful recipe as a supported, on-demand diagnostic if appropriate. Promote a repeatedly needed calculation to a shared analytical primitive. For a common, reliable, inexpensive finding, consider a built-in check. A missing measurement may instead justify a new collector source.
5. **Close the loop.** Link the original recipe revision, sanitized fixtures, independent evidence, knowledge claim, catalog entry and regression test. If rewritten in Rust, compare results against both the recipe and the independent reference, including counterexamples. A new built-in check gains the normal Admin description, switch, evidence requirements and report rendering. Supersede or retract misleading recipes without overwriting old run history.

Saving a recipe does not activate a new automatic check. Keep exploratory findings identifiable in the TUI and reports. Let users compare them with the built-in result when they disagree.

## Delivery and proof

| Stage | What to demonstrate |
| --- | --- |
| Step 1 · First capture | Preserve all eligible statement deltas, identities, units and gaps in SQLite so later analysis can inspect a query outside the top ten. |
| Step 1b · Published evidence | Open the evidence catalog from a tiny fixture. Derive a nonleader result from time and call totals. Verify missing-source behavior. |
| Step 2a · Interval analysis | Run the burst-recovery investigation in SQL and full Python on a frozen export. Add a new library or custom function without a Rust change. Compare against an independently generated ledger. |
| Step 3b · Recipe replay | Save only the useful investigation branch. Start clean on another machine and reproduce its table and chart data. Apply it to a held-out day and display uncertainty. |
| Step 4a · Remote jobs | Submit through an ordinary MCP client, reconnect from the CLI, cancel a heavy job and retrieve results while the next capture interval commits. Compare a second MCP client. Test both a surviving kernel and a lost one. |
| With diagnostic review | Take one useful recipe through review including a failing counterexample. Demonstrate either a supported recipe or a check with regression coverage and traceable evidence. |

The decisive metric is how often a **new answerable question requires a PGTB implementation change**. Record why each attempt failed. Separate absent evidence, inadequate analytical operations, runtime incompatibility, excessive resource use and incorrect reasoning. A confident conclusion drawn from insufficient evidence fails the test.
