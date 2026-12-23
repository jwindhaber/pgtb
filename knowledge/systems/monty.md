---
topic: Monty for agent-defined investigations over DuckDB and Parquet
tags: [Pydantic, Monty, monty-pool, Python, Rust, MCP, CodeMode, DuckDB, Parquet, recipes, sandbox, community]
basis: research-and-design-alternatives
local_trials: none
---

# Can an agent invent an analysis PGTB has never seen?

[Research index](../README.md) · [Code Mode](code-mode.md) · [Historical reads](agent-access.md) · [Storage and retention](history.md) · [Evaluation controls](../experiments/code-mode.md)

**Research recommendation · 2026-12-23.** Evaluate open-source Monty as an optional way to run the same analysis from different agent clients. Put bulk computation in DuckDB. Make the data available through composable operations on authorized observations. That last choice determines how far an agent can go beyond the check catalog. A script that can only list findings cannot investigate a new signal.

**Subsequent direction · 2026-12-23.** The [product plan](../../docs/agent-analysis.md) prioritizes general SQL and full Python for unforeseen questions. See [RECIPE-01](recipes.md) for what the full environment adds. Monty remains an optional small-program candidate.

**Current research scope.** The [full Python framework assessment](analysis-frameworks.md) sets Monty aside for PGTB's general analysis use case. Earlier references to an optional worker remain as research history.

There are two independent goals. A user who wants less data sent to a model may already have a capable agent host. A team that wants the same saved investigation to run consistently from different clients has a stronger reason to provide its own runtime. The latter is the new argument for testing Monty alongside host-native execution in [CODE-02](code-mode.md). This is research, without a change to the product plan.

## MONTY-01 · Maintenance, use and dependence on Pydantic

| Question | Evidence available at review | Judgment |
| --- | --- | --- |
| Is the project active? | [Monty · project and MIT license](https://github.com/pydantic/monty) showed about 9,500 stars and 559 forks. [Monty · release activity](https://github.com/pydantic/monty/releases) listed stable 1.7.0 on November 24 and 1.8 prereleases on December 15, 16 and 18, 2026. | Active development. Prerelease features must be checked against the selected stable build. Repository counts change. |
| Are people contributing? | I counted 80 credited change entries under “What's Changed” in [Monty · v1.7.0 changes and contributors](https://github.com/pydantic/monty/releases/tag/v1.7.0). Excluding 11 Dependabot entries leaves 69 changes from 22 distinct credited accounts. The two most frequent accounts account for 30 of those 69. | Real breadth and some concentration in this release. These are PR credits, not employer counts, reviewer counts or proof of merge rights. |
| Are others adopting it? | [FastMCP](https://gofastmcp.com/docs/servers/transforms/code-mode) documents a default Monty provider for its experimental Code Mode. [fast-agent · programmatic tool calling](https://fast-agent.ai/guides/ptc/) documents a bundled default. [Prefect and Hugging Face · Hack Monty statements](https://pydantic.dev/articles/hack-monty-2) describe FastMCP and Hugging Face MCP use and shared funding of security testing. | Independent adoption across agent and MCP projects. The sponsor statements are hosted by Pydantic. No verified count of active production deployments, especially for Rust embedding. |
| How popular is the package? | [PyPI Stats · pydantic-monty download snapshot](https://pypistats.org/packages/pydantic-monty) showed 3.63 million downloads over a month in a cached page still listing version 0.0.21. | Historical signal only. Discard as a current estimate. CI, repeated installs and transitive dependencies make downloads unsuitable as a user count. |
| Could we operate independently? | MIT license, self-hostable interpreter, [Rust integration](https://pydantic.dev/docs/monty/quickstart/rust/) and [monty-pool · Rust crate and worker lifecycle](https://docs.rs/monty-pool/latest/monty_pool/). No need for a hosted Pydantic service or Pydantic AI framework. | Technically feasible. Pydantic leads the project. I found no evidence of shared release authority or independent foundation governance. |
| How demanding are upgrades? | [Monty · security and release support](https://github.com/pydantic/monty/blob/main/SECURITY.md) states fixes ship on the latest release only. [Monty · Cargo workspace and crate coupling](https://github.com/pydantic/monty/blob/main/Cargo.toml) pins related crates together and warns of API changes between minor releases. | Keep an upgrade path, compatibility tests and the ability to disable the runner. Budget for rebuilding and retesting the worker with its client. |

**Verdict.** A credible candidate with outside adoption. If independent governance is a hard requirement, mark that criterion unproven. Revisit recent releases, security policy, independent adopters, Rust compatibility and concentration before a production decision. Preserve direct CLI and MCP analysis even if Monty is removed.

## MONTY-02 · Where Rust, Python and DuckDB each contribute

Monty is a Rust interpreter for a subset of Python. The [Rust quickstart](https://pydantic.dev/docs/monty/quickstart/rust/) distinguishes the embedded interpreter from a worker pool for untrusted code. The latter means distributing a compatible worker binary alongside the Rust host. No system Python environment is required. The sandbox can call a function, pause while Rust services it, then resume with the returned value.

**Critical constraint.** [Monty · language and package limits](https://pydantic.dev/docs/monty/limitations/) excludes ordinary third-party package installation. Expect no direct Python DuckDB, pandas, NumPy, PyArrow or SciPy import. A host-supplied function can do real work on behalf of a script. Only its arguments and bounded result need to cross the worker boundary. This also lets us leave a large intermediate table with the query engine.

```text
Agent client ── MCP or JSON CLI ── Rust analysis service
                                      ├── scoped direct reads
                                      ├── optional Monty worker ↔ validated host calls
                                      └── authorized query planner
                                                   │
                                          isolated DuckDB worker
                                                   │
                                   pinned, sanitized Parquet manifest

PostgreSQL → independent collector → history → publication of closed intervals
```

The service is the authority for target, permitted columns, scope, time, identity, limits and result release. An agent program cannot select an arbitrary file or URL. Default to no source database credentials in the analysis deployment. A small installation can start with one approved local export. In Kubernetes, put the analysis service near published history with its own CPU, memory and scratch-disk limits. Use a private connection or a local adapter over an authorized tunnel. Scope any storage credentials to a trusted fetcher. A runner processing one snapshot needs no bucket listing or write access.

### How to keep a large history manageable

- **Choose the right resolution.** At 5,000 changed identities per 30 seconds the [HIST-01 model](history.md) implies 14.4 million detail rows a day, or 432 million over 30 days. This is a row-count scenario, not a measured Parquet footprint. If sufficient, start with hourly summaries, then select detail for a few intervals. Keep coverage and denominators alongside sums. Averages cannot restore missing timing detail.
- **Prune before decoding.** Select the manifest partitions, time range and required columns. [DuckDB 2.0 · Parquet projection and filter pushdown](https://duckdb.org/docs/2.0/data/parquet/overview.html) explains when columns and row groups can be skipped. Verify actual plans and bytes read. Poor clustering or missing statistics may force broad scans.
- **Keep joins and windows inside DuckDB.** [DuckDB 2.0 · Rust interface](https://duckdb.org/docs/2.0/clients/rust/overview.html) supports typed queries and Arrow interchange. Use set operations for groupings, lagged comparisons and joins. Pass an opaque result reference between stages if the next stage needs many rows. Return only a small typed table of summaries to Python. A reference to a lazy plan may re-scan its inputs. Materialize a reusable intermediate within a bounded job when that is cheaper.
- **Limit the actual work.** [DuckDB 2.0 · spilling and blocking operators](https://duckdb.org/docs/2.0/guides/performance/how_to_tune_workloads.html) describes disk spill and remaining out-of-memory cases. A final limit of 20 rows does not constrain a preceding sort, join or group. Account for scans, cardinality, S3 requests, temp space and concurrent runs. A Python timeout does not cancel a DuckDB query by itself.
- **Preserve the option to change storage.** DuckDB can read an exported analysis slice. This investigation alone supplies no reason to replace the operational store, mandate Iceberg or keep all history at full resolution.

### How expressive should the host functions be?

| Capability | New question it permits | Cost and boundary |
| --- | --- | --- |
| Existing six [historical operations](agent-access.md) | Combine already available metrics into a new score or decision rule | First control. Insufficient if the needed measurements, group keys or time alignments are unavailable. |
| Typed operations on scoped relations | Select, derive a ratio from sums, bucket, join by approved keys, shift time, group and compare arbitrary eligible cohorts | Best first experiment. Reuse existing reads when possible. Keep plans declarative, validated and inspectable. A restricted grammar needs maintenance. |
| Agent-written DuckDB SQL over a frozen, sanitized slice | Arbitrary supported analytical expressions, nested windows and new joins without extending the grammar | Strong alternative for advanced users. Only in a separate disposable OS-isolated environment containing solely the authorized slice. |
| Full Python environment over an export | Specialized statistics, scientific packages, custom models | Most flexible. Heavier dependencies, image management, data copies and containment. Suitable when restricted Python is insufficient. |

Do not spend months implementing a second SQL language. Start with one previously unsupported question. If it naturally fits a single analytical query, benchmark isolated SQL alone. If procedural work repeatedly becomes necessary, compare the same query plus Monty. Keep complex third-party libraries in a separately authorized environment.

**Key separation.** [DuckDB's security model](https://duckdb.org/security) treats untrusted SQL as executable code with the authority of the embedding process. A raw SQL callback on the privileged host would undo Monty's restrictions. A prefix check for SELECT, read-only database mode or prepared parameters does not isolate arbitrary submitted statements. In the typed route Rust owns the expressions, source bindings and query construction. In the free-SQL route isolate the engine at OS level, remove network, credentials and unrelated mounts, disable unnecessary external access and extension loading, restrict scratch and enforce termination from outside. Prefer staging purpose-built files from a trusted writer. If those guarantees are unavailable, omit free SQL.

## MONTY-03 · A new investigation without a new built-in check

**Suspicion.** “Checkouts seem slow just after a background job runs every five minutes. Both queries look ordinary in the daily report.” Assume neither job nor checkout appears in the top ten. No dedicated detector exists. The following is a synthetic workflow, not an observed incident.

| Step | Work that can be invented for this investigation |
| --- | --- |
| Check feasibility | Discover the covered intervals and cadence. Look for an independently timestamped job ledger and a verified mapping of checkout requests or query families. If only database calls exist, report statement behavior. Without verified job times, label the comparison periodic association only. |
| Define before looking | Pick 30-second bins if supported. Compare the first two bins after each recorded job start to matched non-job periods. Specify boundary handling, exclude overlapping exposures and choose comparable load, day and time. Hold back later days for validation. |
| Reduce in DuckDB | Bucket by time and segment, align events, sum execution time and calls, preserve missing intervals and compute the comparable population. Retrieve job-relative summaries by day, query family and lag. Never infer a call's exact start from a counter delta. |
| Program a new test | In restricted Python, compare matched pairs, require adequate denominators, test sensitivity to one exceptional day and examine lead windows. Select a few contradictory cases and request their supporting observations. Re-run the frozen comparison on held-out days. |
| Seek an alternative | If available, compare similar periods when the job was skipped or shifted. Check equally busy non-job periods, other periodic jobs, checkpoints, lock waits and application retries. Fixed five-minute alignment alone cannot distinguish synchronized causes. |
| Return evidence | State the estimand, weighting, number of matched jobs and controls, effect size, exceptions, actual time resolution and citations. Ask for a controlled timing change in the lab if the association survives. |

For example, 600 calls consuming 4,800 ms in exposed intervals versus 600 consuming 3,000 ms in controls gives **8 versus 5 ms/call**. That is a pooled difference of 3 ms, or 60%. It says nothing about the number of independent events or the spread of paired effects. One exceptional event might account for all of it. Show event-level consistency separately. No statement about checkout p99 follows from these totals.

**Where Monty earns its place.** One DuckDB query may answer the initial comparison. The extra capability is letting a program react to sparse strata, request a narrower follow-up, try explicit falsification tests and keep only the evidence needed for review. A host-native agent program could do this too. A common runner makes the same procedure reusable across clients with different native features.

**Hard stop.** Hourly rollups alone cannot resolve a 30-second effect. A one-minute observation interval cannot reliably order two events inside it. A new program can derive new quantities from retained evidence. It cannot retroactively enable a collector. Name the missing measurements and propose a future observation window for human approval.

### From disposable investigation to reusable knowledge

1. **One-off run.** Return the program, query plan, actual parameters, assumptions, result, excluded population and evidence links for review. Redact literals and environment details where required. No automatic registration, installation or scheduling.
2. **Saved recipe.** With explicit review, persist readable source and a versioned manifest specifying required metrics, scope, units, runtime, schemas, budgets and reference cases. Separate the reusable procedure from run-specific evidence. Reauthorize every execution. A successful replay on the same snapshot tests reproducibility. A later period tests generalization.
3. **Validated check candidate.** Test positive, negative and ambiguous controls using the [experiment protocol](../experiments/README.md). If repeatedly useful, review it for the diagnostic catalog and add supporting and contradictory evidence to the wiki. Leave exploratory code outside automatic checks until that decision.

## MONTY-04 · Cross-client contract and decision test

**Candidate interface.** Expose the same versioned request and result through CLI JSON and [MCP structured tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools). Use a small capability description and a single optional analysis submission with a status or cancellation path for long runs. Existing direct reads remain available. A client submits ordinary source text plus an investigation reference and parameters. The runtime lives on the service side, so clients need no Python installation, shell or native Code Mode. Advertise the supported Python subset, callable signatures, examples, units, policy and budgets. Include structured missing-capability errors.

[Codex](https://learn.chatgpt.com/docs/extend/mcp?surface=cli), [Claude Code](https://code.claude.com/docs/en/mcp) and [Cursor's MCP documentation](https://cursor.com/docs/context/mcp) describe local stdio and remote HTTP options. Hosted client configuration can differ from desktop configuration. Test the actual supported builds and organizational policy. A common protocol does not guarantee equivalent tool approvals, output handling, timeouts or quality of generated code. For a terminal-only agent, accept the same request through stdin and keep credentials out of the source. Never require a particular model provider or SDK.

**Runtime safety.** Read [Monty · sandbox architecture and callback authority](https://pydantic.dev/docs/monty/concepts/security/architecture/) and [Monty · threat model](https://pydantic.dev/docs/monty/concepts/security/threat-model/) before selecting a deployment. Monty provides language-level controls. A worker subprocess adds crash containment. The Rust host is responsible for capabilities, caller identity, budgets and data release.

- Start with a fresh session per investigation. Pin the worker binary and matching client. Set a finite request deadline explicitly. The local Rust pool has no default request timeout. Use a wall deadline across tool waits, with platform-specific CPU controls where available. Confirm cancellation of both the interpreter and the query worker.
- Supply no writable host mount, ambient credentials, general filesystem, network connector, administrative API or arbitrary host object. Bind handles to the authenticated caller, target, manifest, scope and expiration. Recheck authorization and resource use at every callback.
- Bound total requests, fan-out, scanned data, decoded values, output, logging, errors, memory, CPU and scratch. A limit inside the interpreter does not cover allocations made by a Rust callback. Test concurrent workloads while the collector is busy.
- Keep trusted evidence separate from generated conclusions. Have the service attach coverage, executed operations and evidence IDs. Treat text in captured data as untrusted. Recompute key figures independently.
- Prefer readable source plus a pinned dataset over interpreter snapshots for long-term reuse. A paused interpreter state, a stable history revision and a saved recipe are three different things. If restoring interpreter state later, authenticate its origin and verify compatibility. Never accept arbitrary worker state from an agent.

### Smallest decisive experiment

Use the [Code Mode controls](../experiments/code-mode.md) and a bounded synthetic history export. Keep the same data, policy, budget and task for each route. No large PostgreSQL installation is needed.

| Comparison | What would change the recommendation? |
| --- | --- |
| Direct grouped reads versus an isolated DuckDB query versus the same reads composed in Monty | If one query produces equally reliable findings, offer that simpler route where isolation permits. Count how often the author needs a new native function to finish an unanticipated analysis. |
| Host-native program versus service-side Monty | Run one reviewed recipe unchanged via CLI and two unrelated MCP clients, then ask each agent to independently author a solution. Distinguish transport parity from reasoning quality. Adopt shared execution if it measurably improves portability, reproducibility or permitted data locality. |
| Known lag, deliberately shifted job, coincident second job, missing ledger, hourly-only history | Require the correct effect and units in the positive control. Require uncertainty for confounding and abstention for insufficient resolution. Verify against the fixture generator, not the same SQL. |
| Scale the Parquet history while holding output cardinality fixed | Track bytes read, spill, peak memory per process, calls, rows entering Monty, model tokens, duration and collector lag. Require bounded worker input even as history grows. |
| Cancellation, revoked access, exhausted scratch, incompatible worker, disabled runtime | Require explicit failure, no partial result presented as complete, no access drift, cleanup and continued direct reads and sampling. |

**Status.** Source review and synthetic arithmetic only. No Monty, DuckDB, Docker, cross-client interoperability or production isolation test has run. The proposed recipe format, relational operations and service are research candidates.

## MONTY-05 · Why build Monty when full Python exists?

**Research follow-up · 2026-12-23.** Compare a service that must give many independent callers a fresh place to run short programs with a user who has a running Python kernel and wants to investigate one dataset for an hour. The first optimizes for creating, restricting and suspending sessions. The second benefits from retaining state, libraries and data across commands.

### Why implement another interpreter?

- **Define the operations from the inside.** [Pydantic · why build a Python interpreter](https://pydantic.dev/articles/pydantic-monty) explains the motivation. An application can expose a few host functions to a Python-like program and keep files, network and process management outside it. [Python · limits of restricting built-in functions](https://docs.python.org/3/builtins/functions.html) explicitly warns that changing built-ins cannot enforce containment for ordinary Python. A full Python service can use a separate execution environment to provide isolation. That introduces a different deployment model.
- **Pause at a call without parking the process.** [Monty · session and suspension snapshots](https://pydantic.dev/docs/monty/concepts/snapshots/) distinguishes saved globals from the entire interpreter state at a suspension, including the paused call stack. A program waiting on a job or a human decision can release its worker and continue elsewhere on a compatible build. Restricting the runtime makes this tractable. Open sockets, host objects, native libraries and in-flight host work do not all travel with the snapshot. Persist the job ID and result separately. Large variables can make snapshots large.
- **Provide a small runtime across hosts.** [Monty · per-session goals and latency](https://pydantic.dev/docs/monty/get-started/) describes pooling and resource accounting. A Rust or JavaScript service can run Python-like orchestration without maintaining a scientific Python distribution per installation. [Prefect and Hugging Face](https://pydantic.dev/articles/hack-monty-2) describe using this model for MCP. The benefit recedes when the application must also package full Python anyway.

### Reading the published timing numbers

The following are Pydantic's own measurements or approximations, drawn from [Monty · alternatives and latency methodology](https://pydantic.dev/docs/monty/reference/alternatives/). Times cover simple programs and exclude model inference and database analysis. Rows use different execution and isolation semantics.

| Runtime path tested | First trivial result | Ten small commands after startup | What was reused |
| --- | ---: | ---: | --- |
| Python in the calling process | About 0.1 ms | 0.3 ms | One namespace. No process isolation or kernel messaging. |
| Local Monty, running pool | About 0.8 ms | 0.4 ms | Fresh checkout, then the same interpreter session |
| Local Python subprocess per invocation | About 30 ms | About 180 ms | New interpreter processes, with replay |
| Local Docker | About 195 ms | About 700 ms | Container retained for the ten commands, fresh Python invocation via docker exec and replay each time |

The first result measures a trivial addition. Monty's pooled checkout figure came from the median of 20 measurements on 1.0.0b3 after short idle periods. A new pool was about 5 ms in a separate older build. The page mixes versions, dates and sample counts. The ten commands manipulate a small orders example. Faster setup does not establish faster numerical computation, a faster Parquet scan or better diagnosis.

**Missing comparison.** A resident CPython worker inside a long-lived container could retain imports, data and one DuckDB connection. [Jupyter · persistent kernel messaging](https://jupyter-client.readthedocs.io/en/stable/messaging.html) describes requesting execution from a running kernel. [Pydantic · IPython Code Mode](https://pydantic.dev/docs/ai/harness/ipython-code-mode/) explicitly recommends persistent full Python for local data assistants. That path incurs messaging and setup costs absent from the in-process measurement and avoids the repeated process starts of the Docker example. The table gives no measurement of this middle case.

### Consequence for PGTB

[Pydantic · Code Mode versus sandboxes](https://pydantic.dev/articles/code-mode-vs-sandboxes) separates programming tool calls from the environment used for general computation. A full Python worker can also expose PGTB tools as functions. A Monty session can coordinate several remote queries while holding only identifiers and summaries. A live DuckDB connection and temporary tables in another worker must survive separately or be recreated. A runtime snapshot does not replace a [portable recipe](recipes.md).

**Decision test.** Compare a persistent CPython worker with a pooled Monty worker driving the same DuckDB job service. Keep the data and work done by DuckDB fixed. Separate process startup, first imports, warm call overhead, serialization, outstanding idle sessions, worker memory, query time and end-to-end time. Include a large analysis, many short independent investigations and an approval delay followed by worker replacement. If retaining a full kernel is inexpensive and the analysis needs scientific packages, a second interpreter may buy very little. Revisit Monty if numerous short sessions or long pauses dominate actual operating costs.

**Evidence status.** Literature and vendor methodology review only. No local timings or product changes.
