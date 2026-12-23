# PGTB · PostgreSQL performance toolbox

**Planning stage · Workload first TUI design agreed · no implementation yet**

PGTB should answer a practical question after a busy period in PostgreSQL. **Where did the work go, what is worth investigating first, and how would we know a change helped?** A developer should be able to watch a test run locally, leave the same collector running next to CloudNativePG, and later open a report without access to the database.

Start with a headless, read-only capture and a small reproducible workload. Make the first useful result a trustworthy top ten for the **observed interval**, even on a server that has been running for months. Build the terminal interface on those same results.

**Start here for implementation** · [First prototype scope and exit tests](prototype.md). Establish independent PG18 evidence in step 0, then implement the bounded CLI in step 1.

**Open-ended analysis is a core capability.** Plan the data contract with the first capture so people and agents can investigate unfamiliar problems using general SQL and Python. A useful [analysis can become a recipe](agent-analysis.md) that others can apply to another workload and propose for inclusion in PGTB.

**Analytical framework direction.** Use a Jupyter IPython kernel for interactive analysis and fresh Python processes or DuckDB SQL for recipe runs. Keep marimo optional for interactive presentations. See the [framework assessment](../knowledge/systems/analysis-frameworks.md). A [shared private API](architecture.md#remote-access) serves a local CLI, remote terminal and agents from the same headless deployment.

Use the [research notes](../knowledge/README.md) to identify assumptions behind each feature. During implementation, test those assumptions in the Docker lab and independently compare PGTB's measurements and conclusions with what occurred. Feed corrections back into the notes.

## What a successful session looks like

1. Connect to one database. See exactly which measurements work with the current role, what is missing and what each improvement costs.
   Choose [Review now](static-review.md) for a settings and schema report, even before the first transaction. Stop there or use the results to select a workload investigation.
2. Continue with the available features or review selected setup actions. Keep privileged changes separate from observation. Reopen these controls at any time during a local capture.
3. Choose a duration and sampling intervals. Take a baseline immediately. See active sessions right away and the first statement rates after two comparable samples.
4. Sort by total execution time, calls, mean time, reads, temporary traffic or WAL. Investigate blocked work, table access, index usage and space alongside those rankings. Use F2 to increase or reduce sampling, enable available sources or launch a bounded investigation. Keep collecting while reviewing the change.
5. Export a self-contained HTML report and its JSON data. Re-run the same workload after a change and compare two windows, including how much work each handled.
6. When the report cannot explain a symptom, open the same observations from an agent or CLI. Explore a new hypothesis, inspect the supporting rows and save a repeatable recipe. This also works without generating a report first.

For example, a 4 ms lookup called 100,000 times accounts for 400 seconds of execution. A dramatic 2 second statement called ten times accounts for 20 seconds. The first is a good starting point for reducing total work. The second may still be the latency problem a customer sees. Show both rankings and the evidence behind each.

## Decisions from the OLTP review

- Run **one collector per database**, each with its own local store or Kubernetes volume. Multiple databases use separate pods, even on the same PostgreSQL cluster.
- Start with **SQLite** for searchable history. Keep short-interval detail plus longer hourly summaries so last week's batch and an infrequently used index remain visible. Show the real coverage delivered by the storage budget.
- Diagnose **changes in workload cost** alongside absolute leaders. Make slow one-off reads visible, distinguish CPU from elapsed time, and compare write throughput against read latency budgets before suggesting index consolidation.
- Keep the system useful with a database login alone. Allow reviewed plans and externally supplied resource metrics to strengthen conclusions. A finding should say what PGTB observed, what might explain it, what evidence is missing and how to test the proposed improvement.

## What a short capture can tell us

Start with two distinct investigation paths. **A short capture can reveal a mechanism** such as one waiting migration stalling new readers, or scattered writes across many B-tree leaves. **A comparison establishes the impact** on service time, resource use and read/write trade-offs. Historical degradation is one signal. A reproducible short experiment can supply the comparison instead.

Use native data first. Where ordinary statistics cannot answer a question, show the smallest additional observation needed. A privileged WAL inspection belongs in a bounded, separately approved workflow. The normal collector never needs access to raw WAL.

## Terminal design decision

Use the **Workload first** layout in the [TUI specification and reference screen](experience.md). Open Queries after setup when statement ranking is available, otherwise start on Overview. A compact connection header and workload strip sit above one sortable table. Keep the nine workload views and **0 · Admin** visible and pair them with K9s-style commands, filtering, contextual shortcuts and breadcrumbs. Reserve charts for drill-downs and reports.

A representative path is **Queries → Reserve stock → Waits → F2 Collection**. The operator can inspect blocking, briefly increase sampling and return to exactly the same query, window and filter. Navigation alone never changes collection.

**[Admin](admin.md)** puts PostgreSQL inventory, actual collection and diagnostic checks side by side. Open it with 0 or `:admin`. Review installation in PostgreSQL, adjust sources in Collection and opt out of individual checks in Checks. F2 remains the quick route to collection settings. Findings shows what happened. Checks explains what PGTB looks for, even when no issue has been observed.

## Adjusting a running capture

- **Local TUI.** [F2 opens Collection](live-controls.md) from every live panel. Change the active sources and intervals for the remaining run or a limited time. Inspect prerequisites, preview cost, confirm a one-off investigation and return to normal sampling without losing history.
- **Headless.** Start with fixed flags, environment and configuration. Later support an opt-in mounted ConfigMap file for safe changes without replacing the pod. Use one validation path and record every effective revision.
- **Remote client.** Connect to a running collector with [a remote profile](experience.md#remote-clients). Browse and export history or hand off a pinned investigation. Collection settings and Admin are read-only over this connection.
- **Research priorities.** The [evidence map](evidence-map.md) ties 28 new OLTP cases to shared data sources. Collect inexpensive transient signals early. Ask for focused probes, plans or client data only where they resolve a real ambiguity.

## Planning documents

| Read this | To decide |
| --- | --- |
| [First prototype](prototype.md) | Scope, build order, independent reference, proposed CLI and pass conditions for steps 0 and 1 |
| [Terminal layout, commands and reports](experience.md) | The accepted Workload first wireframe, nine workload views plus Admin, keyboard behavior and report flow |
| [Admin section](admin.md) | Compare installed and usable features with real collection, review installations and configure checks |
| [Configuration and schema review](static-review.md) | What a single read-only snapshot can establish, which settings depend on assumptions and how to investigate overlapping indexes |
| [Diagnostic check catalog](check-catalog.md) | Browse 58 proposed checks, what can go wrong, which data helps and how to verify each one |
| [Open-ended analysis and recipes](agent-analysis.md) | How agents run new SQL and Python analyses, share methods across clients and feed validated discoveries into development |
| [Live controls and reload](live-controls.md) | How to adjust a capture, start a temporary probe or reload a mounted configuration safely |
| [Capabilities and setup](capabilities.md) | What PostgreSQL already provides, when to install an extension, and who should do it |
| [Measurement rules](measurement.md) | Which counters to sample, how to compute deltas and when to suppress them |
| [Diagnostics](diagnostics.md) | What makes an optimization candidate credible and how to verify it |
| [OLTP investigations](oltp.md) | How to investigate declining UUID insert performance, index consolidation and missing access paths |
| [Short B-tree investigation](btree.md) | What 100–1,000 inserts can reveal about page locality, split activity and logging overhead |
| [Nine additional OLTP patterns](patterns.md) | How to catch hidden blockers, lost HOT updates, foreign key scans, conditional UPSERT contention and other surprises |
| [Evidence map](evidence-map.md) | What to collect first and which missing evidence to request from a finding |
| [Ten query investigations](query-patterns.md) | How to distinguish inefficient filters, pagination, partition scans, worker contention and large replies |
| [Ten operational investigations](operations-patterns.md) | How to diagnose session churn, replication, archive pressure, vacuum and stale partition statistics |
| [Eight transaction investigations](transaction-patterns.md) | How to catch pool queues, retry loops, nested writes, invisible blockers and sequence exhaustion |
| [Resource sizing](resources.md) | How to distinguish query spills, cache pressure, storage, throttling and excess capacity |
| [Rust architecture and operations](architecture.md) | How the collector, storage, offline analysis and Kubernetes deployment fit together |
| [Storage design session](storage.md) | How much history a workload produces, when DuckDB helps, and how to use S3 with plain Parquet or Iceberg |
| [Validation plan](validation.md) | How to exercise the app from day one on Docker Desktop and measure its own cost |
| [Internal research wiki](../knowledge/README.md) | [Look up a check](../knowledge/checks.md), [trace a source](../knowledge/sources.md) or [find an unresolved experiment](../knowledge/open-questions.md) |

## Proposed scope

- **One Rust entry point, two ways to observe.** Headless collection and the local TUI use the same Rust collector. Capture and offline reporting work independently of the optional analytical workers. CLI and MCP clients can launch investigations over published evidence.
- **One database on one server at a time.** Default to the primary for CloudNativePG. Mark instance-wide activity separately. Reads served by other replicas need separate captures. Never extrapolate one instance into an entire cluster.
- **PostgreSQL 18 first.** Qualify 16, 17, 18 and 19 independently before advertising support. Version 16 gives a common starting point for [pg_stat_io](https://www.postgresql.org/docs/16/monitoring-stats.html#MONITORING-PG-STAT-IO-VIEW). Version 15 is still [supported upstream](https://www.postgresql.org/support/versioning/) but would need a reduced I/O path. Use actual view columns and permissions as well as versions.
- **Useful out of the box.** Native statistics cover activity, traffic, tables, indexes and much more. Recommend [pg_stat_statements](https://www.postgresql.org/docs/18/pgstatstatements.html) for historical statement rankings. Additional extensions are optional and should earn their installation through a specific feature.
- **No application instrumentation required.** This limits visibility. A counter cannot reconstruct individual calls, client latency percentiles, application request boundaries or execution plans. Host CPU, physical disk saturation and Kubernetes volume capacity belong to a complementary infrastructure view.
- **No automatic tuning.** No statistics resets, workload replay, index DDL, plan execution, server restarts or operator edits during observation. The only proposed mutation path is a separate, explicitly confirmed extension setup flow.

## Delivery sequence

Each milestone should leave a demonstrable result and extend the same [test harness](validation.md). The sequence reflects technical dependencies.

| Step | Build together | Demonstration required before moving on |
| --- | --- | --- |
| 0 · Establish ground truth | Small PG18 Docker fixture, observer and workload roles, known-count runner, synthetic counter pairs and capture format sketch | Record a controlled [statement counter experiment](../knowledge/statistics/statement-counters.md) with independent readings before building the collector. The fixture runs with and without statement statistics and reports its size. |
| 1 · First useful CLI | Connection and TLS, read-only probe, versioned collection settings, bounded capture, database rates, statement deltas, local SQLite history and a text/JSON summary | A ten-minute run ranks the new workload ahead of older noise. With the extension absent, the same run still reports throughput and explains the missing panel. `pgtb top queries --store run.db` reproduces the ranking offline. |
| 1a · Review without load | Read-only catalog snapshot, profile assumptions, initial check IDs and evidence, settings comparison and index relationships | Run the [review](static-review.md) on an idle database without extensions. Show a protected index, a prefix overlap and how changing connection assumptions affects the memory estimate. |
| 1b · Open the evidence | Versioned dataset catalog, pinned Parquet export and CLI discovery | Recompute an interval result for a statement outside the top ten without a new evaluator. |
| 2 · Explain the load | Sample activity, waits, I/O, WAL, checkpoints, tables, indexes, sizes and quality markers. Add per-source scheduling and baseline changes, lock chains, HOT decomposition, rare-call ranking, optional statement CPU and version adapters. | Detect a held lock, a scan-heavy table, a one-off join and a write burst. Recover from resets and disconnects without invented spikes. Run the version matrix. Run the separate bounded B-tree lab before using its results for index explanations. |
| 2a · Investigate a new question | DuckDB SQL and full Python over a closed slice, optional imports, named intermediate tables and plots | Use a new custom function for the [burst-recovery study](agent-analysis.md). Start with synthetic observations, a fixture mapping and a batch ledger. Explain when the available resolution is inadequate. |
| 3 · Produce a useful report | Versioned diagnostic catalog, per-check preferences, evidence rules, offline HTML/JSON, baseline comparison, workload labels, two-tier retention with adaptive and strict policies and overhead controls | Compare UUID locality and index sets, expose failed read budgets and distinguish observed zero scans from missing history. |
| 3a · Test explanations | Add reviewed plan and B-tree aggregate import, index dependency view, resource file import and capacity findings | Detect a selective join with missing access path, distinguish spilling from pressure and withhold a downsizing recommendation when peak data is absent. |
| 3b · Reuse the method | Branch, save, replay and apply recipes. Compare with built-in findings and review a candidate for the library. | A different analyst reproduces the evidence in a clean environment and identifies a counterexample on a second fixture. |
| 4 · Run unattended | Container, signal handling, health, rotating credentials, persistent volume, CNPG integration, optional Prometheus input and private history API with a remote CLI | Survive pod restart and primary switchover. Through a manual forward, retrieve the same HTML and JSON evidence as offline. Keep history reachable during a database outage. |
| 4a · Investigate unattended history | Shared CLI and MCP access to analytical jobs, remote status, cancellation and artifact retrieval. Use Jupyter for exploration and clean Python or SQL runs for replay. | Two independent clients run the same recipe over a pinned revision without collector changes or a pre-existing HTML report. |
| 5 · Make it interactive | Local Ratatui wizard, remote reader, Workload first table and navigation, Admin inventory, source usage, check details and switches, F2 live controls, temporary profiles and export | Navigate by number and command, follow a query into Waits, change cadence temporarily and return to the same selection. Show an installed but unused extension. Disable one check and verify shared data still flows. Reopen a pinned incident remotely with read-only Admin and match the CLI and agent results. |
| 5a · Operator diagnostics | Selective extension installation from Admin with separate authorization, import and optional one-off operator probes after lab qualification | Start a bounded B-tree check mid-run, cancel it and continue profiling. Demonstrate denial, restart-required and operator-managed paths. |
| 6 · Optional headless reload | Reuse the control path with a mounted ConfigMap file, effective revision and rejection status | Change polling without replacing the pod. Reject an invalid or privileged change and keep the last valid revision. |

The analytical track can proceed alongside built-in checks once the relevant measurements exist. Prototype Parquet exchange and DuckDB for investigations early. Decide durable archives, DuckDB reporting and Iceberg separately using the [storage experiment](storage.md). Offer archive mode only after verified publication and recovery pass. The local part of step 5 can proceed alongside step 4. Remote TUI acceptance depends on the step 4 API and step 4a for the agent comparison. Ship the read-only wizard before enabling setup writes.

## Questions for the next design sessions

| Decision | Working assumption | What could change it |
| --- | --- | --- |
| How do we recognize a query? | Store IDs by default. Allow an explicit live SQL preview or local aliases. | If offline identification is essential, specify redaction, access and retention before enabling SQL persistence. |
| How far back must the service look? | Test 24 h of detail plus 35 days of hourly summaries under a shared 1 GiB history target. Choose an explicit [retention policy](storage.md#retention-policy), initially adaptive. | High key counts may require more space. Quarter-end work needs a longer horizon or explicit exports. |
| Must long-term detail survive pod loss? | Keep the SQLite store on a private volume. Optionally publish completed Parquet windows to S3. | A strict recovery objective determines how much local buffering is needed and when an archive outage must stop collection. |
| What matters most to the application? | Let owners label critical operations and set acceptable read latency and error budgets. | Without those boundaries, compare alternatives and leave the final trade-off open. |
| Who manages extensions? | Assist local setup. Give CNPG operators a reviewable handoff. | A dedicated administrative workflow could support more environments later. |
| Where will operational evidence come from? | Start with imported plan and metrics files, then optional Prometheus queries. | Existing CNPG dashboards, exporter coverage and per-operation latency histograms determine which resource claims are supportable. |

Defer multi-target collection, remote administration of the collector, continuous log ingestion, automatic plan collection and live hypothetical index experiments. Historical analysis and control of analytical jobs are in scope. Review query visibility, read/write trade-offs and representative peak periods separately.
