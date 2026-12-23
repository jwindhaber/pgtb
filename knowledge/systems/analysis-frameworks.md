---
topic: Frameworks for agent-authored PostgreSQL analysis
tags: [Jupyter, IPython, ipykernel, CPython, marimo, nteract, runtimed, MCP, DuckDB, Python, Kubernetes, Jupytext, recipe]
basis: design-alternatives
local_trials: none
---

# Which framework should run an agent's investigation?

[Research index](../README.md) · [Analysis goals](../../docs/agent-analysis.md) · [Recipes and reproducibility](recipes.md) · [Historical access](agent-access.md) · [Code Mode](code-mode.md)

**Assessment for discussion · 2026-12-23.** Start by comparing a full CPython process per recipe with a persistent IPython kernel managed through Jupyter. Both can run the same Python modules and DuckDB SQL. The kernel adds a standard conversation with a running process. Keep the saved procedure runnable in a clean process without a specific editor, agent or chat history. Compare marimo if the user wants a live interactive document as a primary deliverable. Monty is outside the current shortlist. [MONTY-05](monty.md) retains the rationale.

**Direction selected · 2026-12-23.** The [analysis plan](../../docs/agent-analysis.md) adopts this division of responsibilities with marimo as an optional presentation choice. Adapter selection and runtime tests remain open.

**Decisive question.** Can a second agent reproduce an unforeseen analysis after the original kernel and chat disappear, with no change to the PGTB binary? A successful live demonstration answers only the first half of the problem. No candidate has been installed or benchmarked for this study.

## FRAME-01 · Separate the runtime, session, document and recipe

| Layer | Decision | Suggested first candidate |
| --- | --- | --- |
| Data | Which snapshot, units, joins, exclusions and evidence can the author see? | PGTB catalog and pinned observations in a local or cluster workspace |
| Computation | Can authors add arbitrary algorithms, libraries, SQL and custom functions? | CPython, DuckDB, Arrow and a user-defined environment |
| Session | Can they retain imports, variables and a temporary working table between calls? | IPython kernel for exploration, fresh process for a saved run |
| Document | What can a human inspect, edit and share? | Optional executed Jupyter notebook, plain report or marimo app |
| Procedure | What gets reviewed, parameterized, tested and applied elsewhere? | Readable source, input contract, environment, assertions and small fixtures |
| Access | What can another harness invoke? | The same PGTB requests over JSON CLI or MCP |

### Assessment against the same requirements

| Candidate | Freedom to invent an analysis | Repeated interaction | Reproduction risk | Best role |
| --- | --- | --- | --- | --- |
| Plain CPython subprocess | General Python and installed packages, arbitrary files and SQL within the workspace | A fresh process loses in-memory state. Reuse named intermediate files. | Undeclared inputs, changing libraries and nondeterminism still matter | Simplest batch runner and independent replay baseline |
| Custom long-lived Python interpreter | Same computational freedom | Retains a namespace, imports and open resources | PGTB owns message handling, cancellation, exceptions, output capture, routing and state lifetime | Use if the required interaction is unusually small and measured overhead warrants it |
| Jupyter with IPython kernel | Same computational freedom, plus interactive features and rich output | Mature request protocol, persistent state, can run headlessly | Out-of-order execution, hidden imports, kernel loss and notebook-only syntax | Leading candidate for live agent investigations |
| marimo | Full Python in a reactive document, SQL cells and interactive views | Dependency graph updates related cells, with lazy mode for expensive work | External changes and in-place mutations can remain invisible. Global name and cycle constraints affect exploration. | Strongest alternative when humans and agents collaborate on the document |
| nteract | Jupyter kernels with a shared live notebook model | Desktop, daemon, CLI and agent operate on the same document | Additional daemon, environment and document coupling | Evaluate for live visual collaboration, especially in a Rust ecosystem |
| OpenSandbox or E2B | Depends on the chosen environment and dependency support | Sandbox or context lifecycle provided by the platform | Platform availability, image and storage locality matter | Provisioning for many or heterogeneous workers |

**Native Python has two meanings.** [Python · subprocess execution](https://docs.python.org/3/library/subprocess.html) is enough to run a saved program and collect files, outputs and exit status. [Python · interactive interpreter](https://docs.python.org/3/library/code.html) supplies a namespace and interactive execution building blocks. Building a persistent cross-process session also means handling late output, cancellation, crashes and reconnects. A proof that batch execution works does not establish that a custom interactive server is a good investment.

### Jupyter in a Rust product

[Jupyter Client · the kernel model](https://jupyter-client.readthedocs.io/en/stable/kernels.html) describes how a kernel runs and inspects code. In this design the worker has ordinary CPython plus `ipykernel`, DuckDB and the desired scientific environment. JupyterLab is an optional UI. An `.ipynb` document is optional too. [nbformat · cells and outputs](https://nbformat.readthedocs.io/en/latest/format_description.html) stores cell source and outputs, and [IPython · rich output](https://ipython.readthedocs.io/en/stable/interactive/plotting.html) covers display formats. The notebook file does not contain a running Python process or its DuckDB connection.

| Integration route | What it buys | What to verify |
| --- | --- | --- |
| Python worker using [Jupyter Client · kernel provisioning](https://jupyter-client.readthedocs.io/en/stable/provisioning.html) and [Jupyter Client · asynchronous execution](https://jupyter-client.readthedocs.io/en/stable/api/jupyter_client.asynchronous.html) | Official machinery for local process provisioning, readiness, execution and outputs. A thin worker can communicate with Rust over structured messages. | Additional manager process, packaging, output limits, interrupt and cleanup on Windows and Linux |
| Direct Rust using [runtimed · Jupyter protocol and Rust clients](https://github.com/runtimed/runtimed) | Message types, native ZeroMQ and WebSocket clients and notebook support. Python remains the analysis runtime. | Lifecycle coverage, protocol compatibility, rich output, restart behavior and maintenance. Prefer the current named crates over the deprecated compatibility shim. |
| Existing Jupyter deployment | [Jupyter Server · REST API](https://jupyter-server.readthedocs.io/en/latest/developers/rest-api.html) manages sessions and kernels. [Jupyter Server · WebSocket kernel messages](https://jupyter-server.readthedocs.io/en/stable/developers/websocket-protocols.html) covers channel traffic. [Jupyter Kernel Gateway · headless API](https://jupyter-kernel-gateway.readthedocs.io/en/latest/) offers a headless server option. | Reachability, storage locality, reconnect handling and single ownership of session state. REST lifecycle calls alone are insufficient for interactive execution. |

First compare against the Python reference client. A Rust implementation can own the session if it passes equivalent tests and simplifies deployment. The Rust collector never needs to know which kernel client runs a recipe.

**Protocol details that affect correctness.** The [Jupyter messaging specification](https://jupyter-client.readthedocs.io/en/stable/messaging.html) separates replies from published output. Correlate by request and kernel generation. Wait for the matching execution result and associated idle transition. Output from background work can arrive later. Disable interactive stdin in unattended runs. Serialize mutating requests into each namespace, reject stale writes from a second attached client and keep unrelated investigations separate. A failed cell can leave partial changes. A client timeout gives no proof the kernel stopped. On uncertainty, interrupt, confirm or replace the worker and replay from a known step.

**Community signal.** [Project Jupyter · governance](https://jupyter.org/governance/overview/) and [Jupyter · Software Steering Council](https://jupyter.org/governance/software-steering-council/) document how technical decisions span subprojects. Multiple clients and notebook tools implement the same protocols. This offers a practical exit path if one client stops meeting requirements. It does not confer the same support or stability on any third-party MCP bridge or Rust crate.

## FRAME-02 · Existing agent and notebook integrations

### marimo deserves a separate trial

[marimo · Python notebook project](https://github.com/marimo-team/marimo) uses editable Python source. [marimo pair · working with coding agents](https://docs.marimo.io/guides/generate_with_ai/marimo_pair/) lets an agent inspect variables, experiment in a scratchpad and edit the same live document as the human. The separate [marimo · experimental MCP features](https://docs.marimo.io/guides/editor_features/mcp/) are marked experimental. Test the desired host explicitly. [marimo · programmatic notebook execution](https://docs.marimo.io/api/app/) can run a notebook from Python and substitute definitions, and the [script guide](https://docs.marimo.io/guides/scripts/) describes execution without the editor.

[marimo · SQL and native DuckDB relations](https://docs.marimo.io/guides/working_with_data/sql/) can keep a native lazy DuckDB relation and avoid turning the full result into Python data. This suits an interactive chart where a user changes the recovery margin. [marimo · reactivity, lazy execution and mutations](https://docs.marimo.io/guides/reactivity/) explains why Python variable references drive updates. A database table modified through an unchanged connection is the sort of hidden dependency to test. Expose a snapshot revision or a new derived relation explicitly. For expensive scans use lazy execution, cache the per-event table and recompute only the small downstream view. Reactive execution cannot by itself reproduce a changed external dataset.

**When marimo wins.** If the accepted deliverable is an editable analysis with sliders, linked charts and visible recalculation, give marimo the first UI trial. If agents spend most of their time executing arbitrary statements without maintaining a document, Jupyter's kernel interface matches that interaction more directly. An optional marimo document can call the same ordinary Python modules as a batch run.

### Reuse opportunities before writing an adapter

| Existing work | Useful experiment | Remaining boundary |
| --- | --- | --- |
| [Datalayer · Jupyter MCP tools](https://jupyter-mcp-server.datalayer.tech/mcp) | Execute scratch code without saving it, then insert selected cells and restart the notebook | Useful for a quick agent workflow trial. Unsaved scratch state must be caught on clean replay. |
| [Jupyter AI contributors · Jupyter Server MCP extension](https://github.com/jupyter-ai-contrib/jupyter-server-mcp) and [Jupyter AI · agent integration in JupyterLab](https://github.com/jupyterlab/jupyter-ai) | Attach external clients to Jupyter Server, or bring agents into JupyterLab | Different directions of integration. Verify installed toolkits, permissions and headless behavior. |
| [Jupyter Blog · experimental nb-cli](https://blog.jupyter.org/posts/2026/nb-cli-a-command-line-interface-for-ai-agents-and/) | Try Rust-based notebook automation in a shell without a running Jupyter Server | The cited introduction describes experimental software. Validate current releases before depending on it. |
| [nteract · shared notebooks and MCP](https://github.com/nteract/nteract) and [nteract · Python bindings and release caveat](https://github.com/nteract/nteract/blob/main/python/runtimed/README.md) | Test shared cells, dependency management and watching an agent work in real time | The reviewed binding documentation flags its changing API. Verify the supported desktop and headless combinations. |
| [Jupytext · paired Python and notebook files](https://github.com/jupytext/jupytext) | Review notebook source in Git and keep the output-bearing file separately | Choose one authoritative source and test pair synchronization. Text representation alone does not remove interactive dependencies. |

These interfaces can handle code and document mechanics. PGTB still has to identify the observation revision, state what was measurable, capture actual inputs and check evidence references. A client-specific bridge should be replaceable without revising every stored recipe.

## FRAME-03 · One investigation from exploration to clean replay

Consider [recovery after a write burst](../../docs/agent-analysis.md). The analyst wants to try many definitions of recovery. The team later wants to apply the best one after every release.

```text
Agent or human → PGTB CLI or MCP → choose one evidence revision
                                       │
                  ┌────────────────────┴────────────────────┐
          Explore in a kernel                       Run a saved recipe
          warm Python and DuckDB                    fresh Python process
                  │                                         │
                  └── same SQL, functions, inputs, tests ───┘
                                       │
                   evidence table, plot, exclusions, run record
                                       │
                   optional notebook, app or diagnostic review
```

1. **Prepare once.** DuckDB scans selected columns and time partitions. Build a per-event table with relative bin, observed calls, summed time, baseline and exclusions. Discover unmatched events. Keep large objects in the worker. Use a digest of inputs and transformation as part of the key for materialized artifacts.
2. **Explore live.** Run several candidate definitions in the same Python session, plot the recovery curve and inspect exceptions. Try a previously unknown library in a declared environment. If the environment changes, recreate the kernel and replay dependencies to avoid mixing loaded versions. Record which statements created the temporary state.
3. **Make the handoff explicit.** Save ordinary functions, SQL, declared inputs, parameters, package lock and output expectations. A notebook can call these functions. Avoid requiring a separate copy of the numerical method in a notebook and script. Keep an exploratory notebook if useful, including negative results. Never assume a Python text export containing notebook magics is a standalone program.
4. **Restart from zero.** Apply the saved method in a new interpreter with no existing scratch tables, imports or output cache. For a notebook-first contribution, [NBClient · executing notebooks](https://nbclient.readthedocs.io/en/latest/client.html) can execute the document independently, while [Papermill](https://papermill.readthedocs.io/en/latest/usage-execute.html) handles parameters and a distinct output notebook. Check named tables, figures' underlying series, exclusions, units and exact counts or floating tolerances. Treat replay success and statistical validity separately.
5. **Apply elsewhere.** Run against a second day or a controlled fixture and retain the independent verdict. Link the recipe and counterexample to the [development cycle](../../docs/agent-analysis.md). A reusable method can stay in Python unless a built-in diagnostic is justified.

**Failure boundaries.** A disconnected agent may reattach to a live worker using a run ID. If the worker died, its variables and temporary database objects are gone. Recreate them from source or retained intermediate products. Persist job status and artifacts outside the kernel. A saved chart or a surviving notebook is insufficient to reconstruct the analysis. If the source evidence expired, make that limitation explicit.

### Other frameworks by operational need

| Requirement | Framework to investigate | Reason to wait |
| --- | --- | --- |
| Reusable analysis graph across many projects | [Kedro · nodes, pipelines and data catalog](https://docs.kedro.org/en/stable/getting-started/kedro_concepts/) wraps Python functions with named inputs and outputs, plus a data catalog | A small recipe with a few functions already has a natural execution order. Multiple catalogs need a clear owner for dataset identity. |
| Recurring, retryable, expensive runs | [Prefect · tasks](https://docs.prefect.io/v3/concepts/tasks) and [Prefect · result caching](https://docs.prefect.io/v3/concepts/caching) | Add when orchestration becomes a problem. Include the evidence revision, environment, parameters and code in cache identity. Do not retry arbitrary state-changing cells automatically. |
| One interactive server per human or many remote kernels | [JupyterHub · multiple users](https://jupyterhub.readthedocs.io/en/stable/) and [Jupyter Enterprise Gateway · remote kernels](https://jupyter-enterprise-gateway.readthedocs.io/en/latest/) | One investigation worker near a single capture needs neither a multi-user portal nor a kernel fleet. Verify release and cluster compatibility separately. |
| Provision different runtime images per investigation | [OpenSandbox · local and Kubernetes runtimes](https://github.com/opensandbox-group/OpenSandbox) and [OpenSandbox · Python interpreter contexts](https://github.com/opensandbox-group/OpenSandbox/blob/main/sdks/code-interpreter/python/README.md) offer Docker and Kubernetes deployment with execution contexts | A useful local-to-cluster option once dependencies or concurrency vary materially. Evaluate data staging and control-plane overhead. |
| Managed execution without running a worker service | [E2B · cloud sandboxes](https://docs.e2b.dev/) | Check data locality, transfer time, availability, pricing and environment portability before moving a large private history. |

A plain [Kubernetes Job](https://kubernetes.io/docs/concepts/workloads/controllers/job/) is an adequate candidate for clean batch execution. A live investigation additionally needs a routable, leased session and ownership of the worker lifecycle. Prefer a local Docker Desktop evaluation and a worker close to published data in Kubernetes. Neither deployment needs to give analysis code a live connection to the observed database.

## FRAME-04 · Which candidate earns its operational cost?

**Proposed evaluation, no results.** Keep one frozen capture, the same Python libraries and versions, the same analytical method, equal CPU and memory, the same client tasks and the same output contract. Give the CLI, kernel and marimo access to identical persisted intermediates. Distinguish warm reuse from reduced database work. Do not compare a cold container per command with a warm kernel.

| Trial | Pass condition or discriminating observation |
| --- | --- |
| Unseen question | A second author introduces a new estimator and third-party library without changing PGTB. A separate control with inadequate time resolution yields uncertainty. |
| Cold, warm and idle | Record process start, first imports, scan time, ten follow-ups, peak and idle memory and worker startup after inactivity. Count scans and bytes moved. Include a plain Python process reading the same cached small relation. |
| Joint editing | Change a threshold, then change the source table without rebinding the connection. Look for stale outputs and unexpected scans. Verify the chart matches a fresh calculation. |
| Scratch state | Deliberately omit a helper from the saved recipe. Fresh replay must catch the dependency. Then restore it and reproduce the same results through an unrelated agent client. |
| Interrupted work | Disconnect, interrupt an active query, terminate a kernel and restart the pod in separate trials. Distinguish reattachment, cancellation, lost state and reconstruction. Check a late output cannot corrupt another run. |
| Evidence portability | Change the snapshot revision with the same filenames. Verify cache invalidation, new provenance and no substitution for earlier evidence. Verify against the independent workload ledger. |

**Recommendation changes if** the batch path with materialized intermediates is equally convenient for most investigations. In that case retain ordinary CPython as the only managed execution path and offer notebook export. Prefer marimo for collaboration if interactive editing and dependency-aware charts are the dominant experience. Prefer Jupyter for multi-turn investigations if retaining state saves substantial rework and clients can reliably recover. A benchmark alone cannot decide which authoring experience users prefer.

**Local status.** Literature and interface review only. No installation, runtime or interoperability trial. Record outcomes in the [experiment protocol](../experiments/README.md) before committing to a framework.
