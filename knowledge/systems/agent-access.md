---
topic: Agent access to historical PostgreSQL observations
tags: [MCP, Codex, rmcp, Rust, CLI, JSON, API, Kubernetes, Parquet, DuckDB]
basis: design-alternatives
local_trials: none
---

# How can an agent investigate an existing capture?

[Research index](../README.md) · [Headless report delivery](headless-reports.md) · [Worked investigation and tests](../experiments/agent-investigations.md) · [All checks](../checks.md)

For agents that can write programs, see [Code Mode and execution placement](code-mode.md) and [the workload mix comparison](../experiments/code-mode.md).

For one procedure that different agent clients can run, see [Monty and cross-client analysis](monty.md).

The [open-ended investigation plan](../../docs/agent-analysis.md) adds a separate program submission path over published inputs. The six historical reads remain useful directly. See [RECIPE-01](recipes.md) for analyses beyond those reads.

**Research recommendation, 2026-12-22.** Give the agent a way to ask follow-up questions of PGTB's committed history. No HTML needs to exist. An analyst can later request a report for the same evidence. The ideas below are candidates for evaluation. No interface or benchmark has been implemented.

## AGENT-01 · One historical query model, several clients

Three decisions often get conflated. The **data** is a versioned set of observations. The **questions** are bounded operations such as grouping, comparing, looking up context or following links. The **transport** carries those questions between processes. Keep the same definitions, filters, permissions and missing-data rules across clients.

```text
PostgreSQL  →  existing collector  →  committed local history
                                              │
                               read-only analysis in Rust
                                  ├─ report model → HTML / JSON
                                  ├─ CLI / TUI
                                  ├─ private query API ← local MCP adapter ← agent
                                  └─ approved evidence export → isolated analysis
```

Restrict the analysis path to retained observations and previously approved imports. Keep database connection capabilities in the collector. No request should cause a fresh PostgreSQL query, installation, new sampling or administrative action. Test the separation under failure as well as success. The private API can be a component of the existing process for a small deployment. A dedicated reader with a separate identity and no database credentials gives stronger isolation when serving teams. Feed a separate pod with completed snapshots or archives, respecting the [live volume constraint](headless-reports.md).

### Precedents and design choices

| Evidence | Implication |
| --- | --- |
| [pganalyze · PostgreSQL MCP tools in preview](https://pganalyze.com/docs/mcp) separates server, query, table, time series, plan and system tools. Live workbook actions have additional requirements. | A database-specific investigation can begin with retained state. Leave execution tools out of the analysis service. |
| [Grafana MCP · summaries and permissions](https://grafana.com/docs/grafana/latest/ai-tools/mcp/introduction/) recommends smaller summaries and [Grafana MCP · tool restrictions](https://grafana.com/docs/grafana/latest/ai-tools/mcp/configure/command-line-flags/) documents query restrictions. | Start small, expose discovery and limit both permissions and query cost. A generic read label alone is insufficient. |
| [Codex · MCP connections and tool filters](https://learn.chatgpt.com/docs/extend/mcp?surface=cli) documents stdio, Streamable HTTP, OAuth and tool filters. [OpenAI · hosted and runtime connections](https://developers.openai.com/api/docs/guides/agents/integrations-observability) distinguishes provider-hosted and client-managed connections. | Choose the connection according to where the tool process runs. A hosted client has no inherent route to a laptop tunnel or cluster-local DNS. Confirm the selected host, network and workspace policy. |
| [MCP · tools and structured results](https://modelcontextprotocol.io/specification/2026-07-28/server/tools) supports input and output schemas and structured results. [MCP · transports](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports) defines the bindings. Rust is listed among [MCP · official SDKs](https://modelcontextprotocol.io/docs/2026-07-28/sdk) and [Rust rmcp transport features](https://docs.rs/rmcp/latest/rmcp/) includes both transports. | Model the operations as typed Rust requests and results. Use an optional protocol adapter. Check the actual SDK and client versions together before choosing a supported protocol revision. |
| [Anthropic · filtering before model context](https://www.anthropic.com/research/code-execution-with-mcp) discusses filtering large data outside the model. | Put arithmetic, selection and grouping close to the data. Use a separate artifact for large, novel calculations. |

### Which path fits each environment?

| Path | Best use | Limitation or condition |
| --- | --- | --- |
| Existing HTML or fixed JSON report | Human review, a quick explanation, an incident attachment | Selected sections and top lists already discarded possible leads. JSON formatting alone does not restore them. |
| Local CLI with structured JSON | First agent with authorized shell access, repeatable tests, offline analysis | Discoverability and argument validation need help and schemas. Remote access still needs a transport. An agent should not need arbitrary pod execution. |
| Local MCP over stdio | A local coding agent starts an optional PGTB adapter. It reads a sanitized bundle or calls a preconfigured private API. | The adapter runs where the client starts it. Restrict its file and network access. Avoid handing it broad Kubernetes credentials. |
| Remote MCP over authenticated Streamable HTTP | Shared service for enrolled agents with a route into the environment | Requires identity, authorization, TLS, request limits, revocation and operation across client versions. A public endpoint is optional. |
| Private typed HTTP API | Common backend for a remote CLI, TUI, local MCP bridge or scheduled analysis | A private network address alone provides no user authorization. Avoid duplicating business logic between HTTP and MCP. |
| Scoped export to an isolated workspace | Custom statistics, deeper joins, reproducible handoff or disconnected use | A copy has its own lifecycle. Limit scope and redact before release. Encryption, deletion and processor policy apply after transfer. |

**Suggested first remote path.** An operator establishes an approved private route to the one database's collector, for example [temporary local forwarding](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_port-forward/). A local CLI or client-launched stdio adapter uses a target-bound profile and short-lived read identity. Use the same backend for both. The agent need not run kubectl, see kubeconfig, mount a PVC or receive Postgres credentials. If there is no private route, a scoped offline bundle can support the same queries. An embedded authenticated remote MCP endpoint can replace the adapter where clients can reach it. Deploying two network APIs is unnecessary just to serve one client.

See [one history service for remote CLI, TUI and MCP](remote-access.md) for the corresponding operator workflow, Kubernetes routes and outage tests.

## AGENT-02 · Questions beyond the diagnostic catalog

**The decisive storage requirement** is retaining all comparable changed keys within declared coverage, including those outside any top list. Preserve quiet intervals and missing observations distinctly. See [retention](history.md), [scope and deltas](../statistics/intervals.md) and [plan attribution](../statistics/plan-evidence.md). The 58 checks are useful leads. Allow investigations to proceed even if they find nothing or are disabled. Keep disabled findings distinct from unavailable underlying observations.

A small proposed tool surface follows. The names are examples. A CLI, private API or MCP adapter could all express them.

| Operation | Inputs and returned evidence |
| --- | --- |
| `describe_capture` | Authorized target alias. Return available time spans, last committed observation, source scopes and resolutions, metric definitions, dimensions, allowed comparisons, visibility and limits. Include missing sources. |
| `open_investigation` | Exact UTC window or relative period with optional baseline. Resolve relative time once. Return an opaque reference, target segment IDs, known gaps, actual covered bounds, revisions, expiry and an initial summary. This is a read of retained facts. |
| `query_metrics` | Reference, metric names, typed filters, group keys, optional bucket size, order, bounded page size and cursor. Evaluate across all eligible matching keys before limiting output. Include totals, excluded count, remaining contribution where additive and truncation reason. |
| `compare_windows` | Two compatible windows, grouping and metric. Return unit costs, volume, absolute contribution, comparable population, new or missing keys and coverage. Permit grouping by a verified application alias, not just individual query ID. |
| `inspect_entity` | Scoped statement, table, index, wait chain, configuration or event reference as of the selected time. Include relationships and how they were established. Report unavailable historical definitions explicitly. |
| `get_evidence` | Resolve a returned evidence ID to a bounded, sanitized slice with measure definitions, timestamps, inputs and limitations. Allow the same reference to be followed by a human. |

A tool result should fit the smallest next decision. Begin with a few aggregate rows and a short list of anomalies or coverage problems. Expand by cursor, group or time. Avoid thousands of raw samples and one round trip per fingerprint. Support wide screening with server-side reduction and targeted high resolution. A request for a finer step than the retained data should report available resolution. See the [Prometheus range query model](https://prometheus.io/docs/prometheus/latest/querying/api/#range-queries) for explicit bounds and step. Preserve actual source intervals.

**Useful flexibility without unrestricted SQL.** Offer a metric dictionary with valid dimensions, units, scope, source, type, aggregation, denominator and compatible joins. Permit equality, bounded sets, time filters, minimum activity, top or bottom, sum, weighted ratio, change, grouped time series and correlation candidates over aligned observations. Validate expressions against a closed grammar. Distinct scopes may be plotted together without attributing instance-wide writes to a statement. Invalid requests should return a reason and a narrower supported alternative. Never expose a SQL string, filesystem path or arbitrary destination as a tool argument.

### Keep the evidence stable across calls

1. Resolve the visible target, immutable interval IDs, definition versions, source generations, observation boundaries, catalog revisions and comparable data resolution once. A wall-clock cutoff alone cannot prevent late arrivals, corrections or compaction from changing the result.
2. Use a bounded manifest of immutable batches with a short retention lease, or materialize a scoped snapshot. A token alone does not preserve data. Never hold a SQLite transaction open while a model is thinking. Long readers can impede [WAL checkpoints](https://www.sqlite.org/wal.html). Check storage pressure and fail explicitly if the snapshot expires.
3. Return a result ID, normalized request, actual window, scope, covered seconds, missing reasons, precise units and denominator, sample count, definitions and source references. Stable ordering and a tie breaker make pagination reproducible. Represent large identifiers as strings. Restrict every lookup to the same authorized target and principal. Recheck access after revocation.
4. Distinguish an explicit refresh from continuing the same inquiry. Later data opens a new reference. Split failover segments and record changed visibility. Preserve new or unmatched entries. [PostgreSQL query IDs](https://www.postgresql.org/docs/18/pgstatstatements.html) have limited stability. Never join arbitrary captures by number alone.
5. Produce a portable human report from those same references if requested. Keep the measured facts, built-in findings, agent hypotheses and recommended validation steps in separate sections. Preserve a redacted evidence bundle before expiry when exact replay matters.

### When the metric interface is insufficient

An **optional, separately authorized export** can include only the selected dimensions, interval facts, source coverage, pseudonymous relationship keys, definition versions, manifests and integrity metadata. Include additive components and original observation resolution where retained. Use small JSON or NDJSON for modest extracts, Parquet for larger slices. A local agent can do change-point detection, compare cohorts, test lagged relationships or recompute alternative groupings without passing every row through the model.

A copy of the live SQLite main file can miss committed work. A [consistent backup](https://www.sqlite.org/backup.html) still contains data beyond a narrow request. Prefer a filtered export for delegation. Per [DuckDB · security and isolation](https://duckdb.org/security), even analytical SQL can access files, networks or extensions. Use a separate resource-limited environment with only approved input, no cluster credentials, no ambient network and no write access to the source. Never execute agent code in the collector. This path is optional and has a higher disclosure cost.

## AGENT-03 · Authority and uncertainty

| Boundary | Recommended treatment |
| --- | --- |
| Access | Grant an analyst only the authorized target, time spans, fields and allowed historical queries. Separate aggregate reading, sensitive detail, bulk export, report publication, collection controls and database administration. Deny by default. Keep the last three outside the agent interface. |
| Transport | Follow [MCP · Streamable HTTP](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http) and [MCP · authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) for authenticated remote MCP. Validate origins, audiences and scopes. Avoid credential forwarding. For a local bridge use a separate credential valid for the private API. Restrict the underlying account even when a client filters tools. |
| Disclosure | Prefer target-scoped opaque IDs and operator-approved aliases. Redact before response, logging, export or model transmission. Treat normalized SQL, names, expressions, plans, errors and tiny cohorts as potentially sensitive. [OpenTelemetry · database client span attributes](https://opentelemetry.io/docs/specs/semconv/db/database-spans/) distinguishes query text, query summaries and parameter values. PGTB can choose a stricter default. |
| Untrusted input | [OpenAI · MCP risks and data protection](https://developers.openai.com/api/docs/guides/tools-connectors-mcp) describes prompt injection and data-sharing risks. Treat identifiers, comments, logs and other tool output as data. Use structured projections, bounded strings, fixed destinations, no automatic link following and no write tools. Constrain the agent runtime too. A read-only MCP tool cannot restrict the agent's unrelated shell or network access. |
| Load | Limit scan work, duration, concurrent reads, output size and calls per target and identity. Support cancellation and backoff. Preserve collector deadlines under pressure. A small response limit alone cannot bound query cost. |
| Accountability | Log the actor, target, request digest, evidence IDs, counts, timing and decision without raw prompts, credentials or sensitive payloads. Treat agent findings as proposals, never as new verified facts or automatic changes. |

The most valuable follow-up when evidence is missing may be a precise request for a future sample. Describe the missing signal, proposed duration and cost. An operator can decide separately whether to change collection. Existing snapshots cannot answer a question about observations that were never made.
