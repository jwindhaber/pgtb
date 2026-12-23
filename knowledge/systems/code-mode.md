---
topic: Code Mode for agents investigating retained PostgreSQL observations
tags: [CodeMode, programmatic-tool-calling, PTC, MCP, CLI, JavaScript, Python, Codex, Rust, Monty, sandbox, CodeAct]
basis: design-alternatives
local_trials: none
---

# Should PGTB accept programs from agents?

[Research index](../README.md) · [Historical access and six operations](agent-access.md) · [Worked example and evaluation](../experiments/code-mode.md) · [Headless reports](headless-reports.md)

**Recommendation under investigation · 2026-12-22.** Make the history interface easy to program against. Prefer an agent host that can already compose typed calls. Keep the collector free of model-written code. Consider a separate, optional executor only if clients lack this ability and measurements justify operating it. The CLI remains useful by itself. None of these interfaces has been built or benchmarked here.

**Follow-up · 2026-12-23.** [Monty and DuckDB](monty.md) examines a reason to test a shared runner even when an agent has its own sandbox. The same reviewed analysis could run consistently across different clients without installing scientific Python packages in the agent environment.

**Product direction.** [The analytical plan](../../docs/agent-analysis.md) prioritizes programmable access and reusable cross-client investigations. See [recipes and replay](recipes.md) for the limits of saved code alone.

See [live analysis and clean replay](analysis-frameworks.md) for established ways to give different agents the same Python environment.

## CODE-01 · Discovery and execution solve different problems

With direct tool use the model might ask for a comparison, receive a page of results, decide which details to fetch, then interpret those details. Independent calls can already be batched. With **Code Mode**, the model writes a short program that makes the calls, branches on their results, reduces the data and returns selected evidence. The model still decides what to investigate and interprets the returned evidence. Dependent steps with mechanical decisions no longer need a model round trip each. A surprising result can still warrant another turn.

| Source of overhead | Cheapest useful remedy | When code helps |
| --- | --- | --- |
| Long list of tool definitions | Small stable interface, deferred lookup, focused schemas | Searching a very large or changing API |
| Large intermediate responses | Filter, group and compare at the history reader first | Repeated joins, transformations or custom tests across many returned groups |
| Many model decisions | Batch independent reads or supply a domain operation | Branches, bounded pagination or retries whose rules can be stated up front |
| Cost of scanning stored data | Appropriate rollups, query bounds and indexing | Little inherent benefit. A script can make this worse. |

MCP carries calls. Code Mode changes who sequences them. A CLI provides another way to reach the same operations. A model invoking a command and reading its entire output on each turn gets little of the execution benefit. A program invoking several structured CLI operations and emitting one small result can get that benefit without MCP. A conventional script can do the same for a known recurring question.

PGTB's [58 checks](../checks.md) are catalog entries, not 58 callable functions. The proposed six reads can stay visible. A more interesting discovery problem is finding which **measurements** exist on this capture, at what granularity, over what intervals and with which exclusions. Fetch details for relevant metrics or entities on demand. A short typed description of a numerator and denominator may save more mistakes here than suppressing another function name.

### What the implementations actually offer

| Evidence reviewed | Mechanism | Consequence for PGTB |
| --- | --- | --- |
| [Cloudflare · original Code Mode design](https://blog.cloudflare.com/code-mode/) and [Cloudflare · entire API in 1,000 tokens](https://blog.cloudflare.com/code-mode-mcp/) | The Cloudflare API server offers `search` over API descriptions and `execute` for JavaScript that chains requests. Cloudflare estimates about 1,000 initial tokens versus 1.17 million to describe the full API up front. | The widely quoted 99.9% is about a particular large schema comparison. It gives no estimate of savings per PGTB investigation. |
| [Cloudflare · choosing Code Mode](https://developers.cloudflare.com/agents/tools/codemode/), [Cloudflare · connectors and durable execution](https://developers.cloudflare.com/agents/tools/codemode/how-it-works/) and [Cloudflare · server-side Code Mode over MCP](https://developers.cloudflare.com/agents/model-context-protocol/guides/build-codemode-mcp-server/) | The experimental SDK can expose a single outer tool. Inside, search finds paths and describe returns focused type information. Connectors mediate calls. An isolated Worker can provide this capability to clients without a runner. Durable runs and saved snippets are separate choices. | The two-tool product is one packaging choice. Six stable functions with explicit result types may need neither a search tool nor persisted executable snippets. |
| [Anthropic · code execution with MCP](https://www.anthropic.com/research/code-execution-with-mcp) and [Anthropic · programmatic tool calling](https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling) | Wrappers can expose MCP operations as functions. In programmatic tool calling, Python calls application tools, with intermediate results going back to the program. Caller preferences alone cannot enforce permission. | Confirm that the actual host exposes these tools to its runtime. A generic MCP connection alone does not establish that. |
| [Docker Agent · Code Mode and permission behavior](https://docs.docker.com/ai/docker-agent/features/code-mode/) | Selected toolsets can be invoked from one JavaScript program. Inner calls do not get a fresh interactive approval in this implementation. | Grant only the intended analysis capabilities to the whole run. Enforce every access at the reader. |
| [Mux · local server and sandbox location](https://www.mux.com/docs/integrations/installing-mcp-server-locally) | Documentation search plus TypeScript against an SDK. Even the local MCP server defaults to hosted code execution, with a local option. | Record the location of execution separately from the location of the adapter and model. |
| [FastMCP · experimental CodeMode transform](https://gofastmcp.com/docs/servers/transforms/code-mode), [Pydantic AI · Code Mode runtimes](https://pydantic.dev/docs/ai/harness/code-mode/) | A server transform or agent framework can supply Python composition. Restricted Monty and a persistent full Python environment have different permissions and library support. FastMCP distinguishes interpreter duration from time waiting on tools. | An integration experiment can live outside Rust. Bound total wall time including slow reads. Avoid persistent shared variables between investigations. |
| [Codex · feature definitions at 88ccf79](https://github.com/openai/codex/blob/88ccf793758a11de06c4b1f62fe1297a8159e42e/codex-rs/features/src/lib.rs), [Codex · tool exposure at 88ccf79](https://github.com/openai/codex/blob/88ccf793758a11de06c4b1f62fe1297a8159e42e/codex-rs/tools/src/tool_executor.rs) and [Codex · MCP selection at 88ccf79](https://github.com/openai/codex/blob/88ccf793758a11de06c4b1f62fe1297a8159e42e/codex-rs/core/src/tools/spec_plan.rs) | This open-source snapshot distinguishes direct, deferred and code-eligible tool exposure. Selection depends on runtime configuration and tool eligibility. | Test with the specific client and version. [Codex MCP configuration](https://learn.chatgpt.com/docs/extend/mcp?surface=cli) describes connectivity and filters. It does not guarantee every connected tool will enter Code Mode. |
| [Cloudflare · CLI discovery for Codex](https://developers.cloudflare.com/agent-setup/codex/) | A separate CLI workflow offers command search and schema lookup. | Machine-readable discovery also pays off for terminal agents that never use MCP. |

### How much confidence to put in the research

- [CodeAct · executable code actions](https://arxiv.org/abs/2402.01030) predates this product terminology. Executable actions allow control flow and intermediate state. That broader paradigm also includes environments with considerably more authority than a restricted connector.
- [The Bitter Lesson of Tool Calling · BFCL v4](https://arxiv.org/abs/2608.06370) reports matching or improving JSON tool calling for 11 of 14 evaluated models. The variation by model matters for a model-independent toolbox.
- [Beyond Plain MCP · catalog and return types](https://arxiv.org/abs/2611.19123) reports 70–90% token reductions in its setting with up to 1,958 distractors. Providing return-shape hints changed success by up to 39.5 percentage points for weaker agents. Its extra routing layer did not establish a clear advantage. Include result schemas in the comparison.
- [From Tool Orchestration to Code Execution · MCP-Bench](https://arxiv.org/abs/2602.15945) reports reduced tokens and latency across its MCP-Bench study while identifying additional execution risks. Treat it as motivation to test containment and failures alongside speed.

These are study-specific results from preprints. Neither their tasks nor the vendor examples measure correct attribution of PostgreSQL performance changes. A client with deferred tools, cached definitions, parallel reads and an effective comparison method is a stronger baseline than one that blindly loads everything.

## CODE-02 · Where the program should run

**Preferred path for a laptop investigating a Kubernetes service.** The operator selects one authorized target through a preconfigured connection. The agent connects to a local analysis adapter over stdio. The adapter uses a private, authenticated history endpoint via the operator's approved path. A host that supports code composition can present those reads to its own sandbox as typed functions. Another client can call exactly the same reads directly. The already-running collector continues to sample independently.

```text
Analyst asks a question
       │
Agent host ── direct calls or isolated program ──┐
       ▲                                         ▼
       └── selected facts and references ── read-only adapter
                                                 │ scoped requests
                                   private history reader, one target
                                                 │
                                       committed observations
                                          ▲              ▲
                                    collector writes   report reads
```

The program receives data through the adapter. The model sees whatever the host puts back into its context. Inspect the host's actual transcript, traces and error handling to verify this separation. No HTML generation, live SQL, pod exec or Kubernetes credentials should be required by the agent. If the deployment has no reachable reader, a separately authorized export is a viable first route.

| Choice | Strength | Cost or limitation | Use when |
| --- | --- | --- | --- |
| Direct CLI JSON or typed MCP | Smallest deployment, explicit actions, easy to audit and reproduce | Intermediate results can crowd context in multi-step searches | Top ten, one entity, one comparison, fallback for every client |
| Agent-written script around CLI JSON | Works in coding environments without MCP, convenient for offline captures | Process startup, parsing and shell privileges. A general terminal may have extensive unrelated authority. | Trusted operator workspace with suitably isolated access and a scoped profile |
| Host-native Code Mode over the same reads | No PGTB interpreter to operate. Convenient loops and local reductions. | Host-specific support, approval semantics and data location. Multiple reads still traverse the connection. | First compositional route to test |
| Dedicated Code Mode adapter | Standard MCP clients can submit a program to a controlled environment. Near-data placement can reduce network traffic. | Sandbox operations, patching, concurrency, quotas, audit and another language surface | Only if a measured need persists for clients without suitable execution or for data locality |
| Scoped export plus offline analysis | Disconnected use, reproducible snapshot, statistical libraries and custom joins | Copies sensitive data, can become stale, revocation after delivery is limited | Long exploratory studies on approved sanitized datasets |
| Interpreter in the collecting process | Short path to the data | A failure can interfere with sampling and put live credentials in the same failure domain | Exclude from the proposed architecture |

**Where bytes go.** A local program reading 40 pages of 50 KiB still transfers about 1.95 MiB from reader to host, even if it emits 2 KiB to the model. A reader-side grouping returning 2 KiB wins on both links when it can answer the question. A hosted sandbox may receive the entire 1.95 MiB. Check the policy for that destination independently of the model provider. A sandbox near the reader changes the network boundary, while the history scans and compute still cost resources. These numbers illustrate a data path, not a measured saving.

### A program-friendly CLI and MCP contract

Use the [AGENT-01 operations](agent-access.md) as the common vocabulary. These are candidate conventions, not commands available today.

1. **Discover.** A schema request describes versioned input and output types, short examples, enums, units, page rules and errors. `describe_capture` adds actual availability, scope, coverage, retention and cardinality limits. Emit typed results directly through MCP and a single structured document on CLI stdout, diagnostics on stderr. Keep the text UI separate.
2. **Pin.** `open_investigation` resolves relative windows once. Return an opaque caller-bound reference to a stable dataset revision with expiry, source segments and a baseline where requested. Pin logical data or issue a bounded snapshot. Avoid holding a live SQLite read transaction open while the model thinks. Reject expired references and changed revisions explicitly.
3. **Reduce at source.** `query_metrics` and `compare_windows` compute known semantics before pagination. Include sufficient statistics such as summed execution time and calls, units, coverage and excluded populations. A stable cursor binds ordering with a tie-breaker, query, revision and scope. No arbitrary SQL, file paths or URLs in requests.
4. **Compose.** Provide a small typed wrapper for the host if necessary. Use structured arguments via stdin or a fixed library binding. Never interpolate returned values into shell commands. Let the program select groups, loop over bounded pages and branch on missing data. Read `inspect_entity` for context and `get_evidence` for only the relevant slices.
5. **Return.** Include evidence references, actual windows, method, population, exclusions, uncertainty and a proposed discriminating test. Keep raw SQL text out by default. Allow humans to open the same references from a CLI or report while retained. If the host only supports direct calls, the same result types must still work.

In particular, preserve opaque IDs, counters and high-precision values across languages. Use strings for identifiers and an explicit exact representation for large integers, with documented conversion and rounding. JavaScript numbers cannot represent all 64-bit integers exactly. Distinguish missing, redacted, reset, censored, observed zero and zero denominator. Avoid treating statement execution time as CPU or end-to-end response latency. These rules should be tested across CLI and MCP serialization.

### What changes if PGTB eventually provides the sandbox?

Offer a separate opt-in adapter profile to clients that need it. A compact interface could expose a read-only schema lookup and a bounded execution request. With six operations the model may simply receive all six signatures. Supply a single connector tied to the selected investigation. Use the same validated reader and errors as direct calls. Avoid stacking a host-generated program around another generated program. A second runtime complicates budgets, audit and failures with little benefit.

- **JavaScript** fits the Cloudflare-style model. Generate TypeScript descriptions for the author and validate values at runtime. A hosted Worker would introduce a service dependency, additional data handling and connectivity to private history. It is not a prerequisite.
- **Restricted Python** may suit analytical work. [Monty · Rust workers and in-process execution](https://pydantic.dev/docs/monty/quickstart/rust/) documents Rust integration and subprocess workers for untrusted programs. Evaluate platform support, cancellation, limits and supported syntax with the actual workloads. Scientific Python libraries cannot be assumed in a restricted interpreter.
- **Full Python or DuckDB** belongs in a controlled environment with an authorized snapshot for more ambitious analysis. Follow [DuckDB's security guidance](https://duckdb.org/security). Keep host files, extensions, network and secrets out of reach. A read-only dataset alone does not make arbitrary code safe.

The strongest reason to add another runner would be evidence that useful, frequently repeated investigations cannot be served by deployed hosts or acceptable data transfer limits. If the same analysis recurs with stable semantics, first consider promoting it to a reviewed history operation or reusable analytical recipe.

## CODE-03 · What a script may see and do

A single approved program can issue many reads. Treat all generated code and all database-derived strings as untrusted. A constrained runner only covers its own capabilities. If the same agent can use a general shell, other credentials or unrelated outbound tools, evaluate that larger environment separately.

| Risk | Proposed control and failure behavior |
| --- | --- |
| Broad delegation | Authenticate outside the program. Recheck principal, target, allowed metrics, time span, effective redaction and evidence access on **each** inner call. Scope handles and cursors to their owner. Deny cross-target reuse, expired or revoked scope. |
| Administrative side effects | Provide no route to live PostgreSQL, analysis-triggered sampling, extension installation, configuration changes, pod control, secret reads or report publication. A request for missing telemetry returns a gap. Let a human separately decide on future collection. |
| Resource exhaustion | Meter total scanned work, pages, rows, calls, bytes, concurrency, memory, CPU and wall time per run and caller across retries. Stop outstanding reads on cancellation. Enforce service limits even for direct calls. Protect collector health under pressure. |
| Untrusted program | For an owned runner use disposable isolated workers, minimal connector RPC, no ambient credentials, host mounts, unrestricted network, shell or package installation. Separate worker, broker and reader identities. Treat isolation as an independently tested dependency. |
| Disclosure or misleading instructions | Sanitize before data reaches the program. Treat query comments, labels, errors and plan text as data. Bound results, logs, traces and exception text. Reducing what the model sees is no guarantee of privacy. Approve only datasets permitted at the execution destination. |
| Plausible but wrong arithmetic | Preserve denominators, coverage and evidence. Recompute important numbers independently from trusted aggregates. The program's verdict is an interpretation. A source reference alone does not validate its derivation. |
| Replay and stale evidence | Record authorized run metadata, program digest, runtime and schema versions, normalized read trace, revision, truncation and returned evidence IDs. For exact replay retain the reviewed program and an authorized immutable dataset separately under retention policy. A digest alone cannot replay a run. |

If a budget expires, return an explicit partial result with what remains unknown. Do not silently use the first page as the full population. Never retry a failed restricted call using a more privileged tool. For the [proposed control cases](../experiments/code-mode.md), a correct refusal to infer a cause counts as a successful result.
