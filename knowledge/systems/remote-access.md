---
topic: Human and agent access to a PGTB service running in Kubernetes
tags: [remote, CLI, Ratatui, TUI, headless, kubectl, port-forward, kube, ClusterIP, CNPG, HTTP, MCP, reporting, recipes]
basis: design-alternatives
local_trials: none
---

# How should I connect to an existing PGTB collector from my laptop?

[Research index](../README.md) · [Report delivery](headless-reports.md) · [Agent operations](agent-access.md) · [Workload first TUI](../../docs/experience.md) · [Analytical recipes](../../docs/agent-analysis.md)

**Design research · 2026-12-23.** The [product plan](../../docs/architecture.md#remote-access) adopts the shared service. Run PGTB locally as a client. Give a local terminal, a script and an agent the same view of the history already collected in Kubernetes. One private, versioned service can serve the three. Keep interactive analysis optional. A report reader needs neither an AI model, a Python runtime, a connection to PostgreSQL nor permission to execute commands inside a pod. No commands or endpoints on this page exist yet.

## REMOTE-01 · The ordinary operator experience

Assume a PostgreSQL database managed by CloudNativePG and an independently deployed PGTB collector for that database. The example uses a saved remote named `shop`. The client may know many profiles while each collector still follows one database. Do not mix this profile with the local PostgreSQL connection profile used to start a new capture.

### Two common paths

**I want to look around.** An operator selects the cluster and PGTB Service once. A possible CLI grammar follows. The Kubernetes context is explicit. The profile stores a credential reference and expected service identity, with authentication configured separately.

```text
pgtb remote add shop --kube-context prod-eu --namespace observability --service pgtb-shop
pgtb --remote shop status
pgtb --remote shop tui
```

The proposed built-in forwarding transport opens and closes with each invocation. For an existing private endpoint the profile could instead take `--url https://shop.pgtb.internal`. Support an operator-managed forward before automating it. The direct URL takes the same client path after connecting. Borrow explicit selection from [Docker · named contexts](https://docs.docker.com/engine/manage-resources/contexts/) and automatic forwarding from [Argo CD · CLI port forwarding](https://argo-cd.readthedocs.io/en/stable/user-guide/commands/argocd_login/). Prefer an explicit remote over a global mutable production default.

```text
REMOTE  shop  ·  prod-eu / observability  ·  shop-db  ·  viewer
Queries    Last 15 min   Data through 10:29:30 UTC   Follow   DB connected
1 Overview    2 Queries    …    0 Admin        w Window   f Freeze   E Export
```

Illustrative header only. Keep the agreed [Workload first navigation](../../docs/experience.md), filters, drill-downs and keyboard behavior. Bypass the database wizard. Check the actual target ID and server capabilities, then show the latest committed observations. Do not start a parallel sampler. Refresh the visible page and summary only when relevant data changes. Opening a table cannot cause a live database query.

- **Follow** advances the selected rolling window. Show observation age separately from connection status. If the PostgreSQL connection fails while the history service is up, show the last good sample plus the growing gap.
- **Freeze** holds the displayed selection at one revision while collection continues. **Pin** requests that exact revision for export or handoff. If it is gone, explain the loss and offer a deliberate refresh. **Save** records the investigation and its references. See [retention and replay](../../docs/architecture.md#remote-access).
- **Export** offers a selection or full report, optional baseline, sections, top N, HTML or JSON and a local destination. Show the difference between a filtered view and the full eligible population. The client owns the output path.
- **Admin and F2** show PostgreSQL capabilities, sources actually collected, cadence and enabled checks. Show read-only state and why changes are unavailable. Closing the TUI ends the client session only.

**I just want the file.** The same remote works from PowerShell or unattended automation. No interactive UI needs to run. This example first requests a rolling report and then preserves the precise evidence of an incident.

```text
pgtb --remote shop top queries --last 1h --by total-time --limit 10
pgtb --remote shop report --last 1h --format html --out shop.html
pgtb --remote shop investigation open --from 2026-12-22T09:00:00Z --to 2026-12-22T09:20:00Z
```

Suppose the last command returns `inv_42`. The following are independent ways to use that same evidence. The recipe is an example of a previously saved and installed procedure.

```text
pgtb --remote shop tui --investigation inv_42
pgtb --remote shop report --investigation inv_42 --format json --out incident.json
pgtb --remote shop report --investigation inv_42 --format html --out incident.html
pgtb --remote shop recipe apply burst-recovery --investigation inv_42
```

Even a reader with no coding experience can use a reviewed recipe if authorized. Present its explanation, required measurements, parameters and outputs first. An expired or missing recipe version is explicit. Do not silently run the latest version. An agent can receive the same investigation reference and return a run ID. The operator can reopen the result with a different client. References identify evidence and carry no access rights.

**No client installed.** For a recurring morning report, publish a private completed HTML artifact for download. If on-demand access from a browser is important, a small server-rendered form can request a window and retrieve a finished report through the same job path. A static HTML report remains usable offline. No need to rebuild the TUI as a dashboard to support this use case.

## REMOTE-02 · One application service behind several clients

```text
Local CLI or TUI ───┐
                    ├─ Rust client ── HTTPS ── PGTB history and jobs API
Agent → MCP adapter ┘              via tunnel        │
                                   or private route  ├─ current views and reports
                                                     ├─ jobs and completed files
CNPG → PGTB collector → committed SQLite history ─────┘
                                │
                      pinned evidence export
                                │
                   optional analytical workers
                Jupyter kernel or Python / DuckDB
```

**Share behavior at the Rust application layer.** One set of typed requests, permissions, measurement rules, quality flags and result models should back the local CLI/TUI, remote API, offline reader and MCP adapter. Local tools can call the library directly. Remote tools use a client implementing the same read operations. MCP adapts the existing operations to agent tools. A conventional client does not need to implement MCP. A hosted agent with its own remote adapter still needs a route and an authorized identity.

| Human action | Corresponding agent operation or extension | Shared behavior |
| --- | --- | --- |
| Status, available panels, Admin inventory | `describe_capture` plus server capabilities | Include target and segment, visibility, resolutions, server time, data freshness, permissions and installed runtimes. Distinguish an unavailable source from an unavailable permission. |
| Pin an incident or comparison | `open_investigation` | Bind exact UTC bounds, filters, baseline, source watermarks, segment IDs, schema and check versions. Return coverage and expiry. |
| Top queries, table sizes, waits or comparison | `query_metrics`, `compare_windows` | Aggregate on the server over all eligible identities before ranking. Return totals, tie-break order, cursor and missing contribution where known. |
| Select query, index, wait or finding | `inspect_entity`, `get_evidence` | Resolve historical metadata as of the selected time. Include evidence IDs that are usable across clients. |
| Export HTML/JSON, download bundle | Shared report and artifact operations | Use a common report model and renderer. Run built-in reports without loading a notebook or kernel. More detailed exports need distinct authorization. |
| Run a reviewed recipe or custom analysis | Shared job and result operations | Pin recipe version and evidence. Run reusable SQL/Python in a clean worker. Interactive code can use a leased IPython kernel. marimo is optional for an interactive view. |

**Example handoff.** A DBA freezes a spike, pins the selection, generates a report and sends the investigation ID to an analyst. An agent investigates statements outside the top ten. The DBA opens the resulting evidence and chart from the terminal. The agent can only see authorized underlying detail. An ID is preferable to scraping HTML or sending a full volume. If two readers have different permissions, preserve the same revision and explain any differences in coverage, labels or visible results.

### Transport choices

| Approach | Judgment for PGTB |
| --- | --- |
| Versioned HTTP with JSON, separate streamed files | First choice. Ordinary CLI clients, MCP adapters, a possible browser form and automation can share it. Publish schemas through [OpenAPI · machine-readable HTTP contracts](https://spec.openapis.org/oas/latest.html). [axum · Rust HTTP routing](https://docs.rs/axum/latest/axum/) and [reqwest · endpoint resolution options](https://docs.rs/reqwest/latest/reqwest/struct.ClientBuilder.html) are Rust candidates. |
| gRPC | Attractive for generated bindings or sustained server streams. [gRPC · RPC patterns and streaming](https://grpc.io/docs/what-is-grpc/core-concepts/) documents ordering within an RPC. Add only if actual concurrency, throughput or latency warrants another transport. |
| MCP as the only protocol | Would tie terminal clients to tool discovery and agent conventions. Keep MCP as a thin adapter while sharing the same application semantics. |
| Pod execution or a remote shell | Existing operator fallback for an installation with no API. Poor fit for frequent reads, constrained report-only permissions or resuming a detached job. |
| Download once, work locally | Good when offline use is required. Artifact-only readers may need HTML alone. Interactive offline investigation needs a consistent authorized bundle and its own retention policy. |

Start with three families of operations. First, discovery, current views and immutable investigations. Second, submission, inspection and cancellation of jobs. Third, metadata and streaming for completed artifacts. Use structured success responses with units and warnings, taking inspiration from [Prometheus · HTTP queries and partial warnings](https://prometheus.io/docs/prometheus/latest/querying/api/). Return [HTTP problem details](https://www.rfc-editor.org/rfc/rfc9457.html) for errors. Expose API major version, supported features and minimum client requirements. An older client can hide an unsupported panel. An incompatible major must fail clearly.

**Live views.** Start with conditional polling using a lightweight change token or ETag scoped to target, authorized representation and filters. [RFC 9110 · HTTP semantics and validators](https://www.rfc-editor.org/rfc/rfc9110.html) covers validators and accepted requests. Only use a validator for an unchanged representation. A rolling time bound, age or collection status may change without a new sample. Compute age from timestamps and probe health separately. Refresh all visible panels against the same cutoff. Do not create a durable investigation at every repaint. If client counts grow, consider a single change notification stream per client plus normal queries. Resync from a fresh summary after a missed revision, analogous to [Kubernetes · watches and expired resource versions](https://kubernetes.io/docs/reference/using-api/api-concepts/). No assumption of continuous message delivery.

**Reports and recipes.** Keep one-command ergonomics for both quick and expensive requests. For longer jobs, return HTTP 202 with a stable job ID and status location. A foreground CLI waits and downloads. A detached invocation prints the ID for later inspection. Persist the request, job state and completed result outside the terminal session. Deduplicate ambiguous retries using caller, target, request ID and canonical parameters. Reject ID reuse with a different payload. On disconnect let the job continue unless explicitly cancelled. On process loss reconcile from durable state or mark interrupted. Never silently rerun arbitrary programs.

Stream a completed file to a temporary local path, verify length and digest and rename only after success. Re-fetch the same artifact if interrupted. Provide a structured status indicating retained, expired, unauthorized, incomplete or cancelled without revealing other users' resources. A snapshot reference does not guarantee permanent retention. Give separate expiry times for investigations, sessions, results and archived reports.

## REMOTE-03 · Reaching a collector inside Kubernetes

**Default proposal.** Interpret headless as a workload with no interactive UI. Use an ordinary private ClusterIP [Kubernetes Service](https://kubernetes.io/docs/concepts/services-networking/service/) for the optional PGTB API. Kubernetes also uses the specific term *headless Service* for a Service with no cluster IP. The use case does not require that setting. Target PGTB in the observation namespace, never the CNPG database Service, the PostgreSQL port or a Jupyter connection file.

| Access route | When to use it | Cost and limits |
| --- | --- | --- |
| Operator-managed port forward | First prototype, incident response, no inbound cluster route | For an illustrative Service exposing TLS on 8443, `kubectl --context prod-eu -n observability port-forward --address 127.0.0.1 service/pgtb-shop 18443:8443`. Use a profile with a loopback dial override and the actual service certificate identity. The selected pod's termination ends the forward. |
| Built-in Kubernetes transport | Best one-command operator experience | Select the expected cluster and namespace, discover the PGTB pod and forward the API port. Recheck identity on reconnect. Keep this optional for clients without Kubernetes. |
| Direct private HTTPS | Shared, frequent use by analysts without Kubernetes permissions | Publish a private route through the organization's network or gateway. Use named endpoints and application identity. A ClusterIP alone is usually unreachable from a laptop. |
| [Kubernetes service proxy](https://kubernetes.io/docs/tasks/access-application-cluster/access-cluster-services/) | Possible when an organization already exposes access through the API server | Test URL rewriting, authorization, file size and timeout behavior. Avoid tying every client to an additional Kubernetes authorization convention. |
| Scheduled artifact or offline bundle | Readers need no live cluster access | Simplest for email-free self-service downloads or restricted networks. No live updates. See [delivery options](headless-reports.md). |

**Automatic forwarding detail.** [kubectl port-forward](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_port-forward/) can select one pod through a Service. The Rust [kube client](https://docs.rs/kube/latest/kube/api/struct.Api.html) forwards to a named pod. Service and ready endpoint resolution, mapping the service port to the pod's target port, target verification and retry remain client work. Use [kube · explicit context selection](https://docs.rs/kube/latest/kube/config/struct.KubeConfigOptions.html) to avoid binding to whichever context happens to be current. Validate the selected endpoint against the configured collector identity. A forwarded [kube stream](https://docs.rs/kube/latest/kube/api/struct.Portforwarder.html) may be consumed directly by a transport adapter. Do not equate taking one stream with a multi-connection proxy. Test cancellation, concurrent downloads, reconnection and stream recreation. A loopback-only random listener or a managed kubectl subprocess is an alternative. Close owned listeners and child processes on exit. Never alter global kubeconfig state.

**Identity and authorization.** Kubernetes permissions grant a network path. [Kubernetes · port forwarding permissions](https://kubernetes.io/docs/tasks/access-application-cluster/port-forward-access-application-cluster/) and [kubectl · authorization checks](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_auth/kubectl_auth_can-i/) explain checking access, including the portforward subresource. Service resolution may require further reads of Services, Pods or EndpointSlices. Verify exact verbs with the chosen client and cluster version. Port forwarding can reach more than the report endpoint. Prefer a private HTTPS endpoint for ordinary readers who should have no Kubernetes rights. A local agent adapter can use a pre-established connection without receiving a kubeconfig.

Keep the TLS reference name from the profile while dialing loopback through a tunnel, consistent with [RFC 9525 · TLS service identity](https://www.rfc-editor.org/rfc/rfc9525.html). A certificate for the Service normally cannot authenticate the name localhost. Test hostname verification with the configured CA, and check the returned immutable target ID separately. For initial deployments a mounted client certificate or short-lived scoped credential may fit. For team sign-in, evaluate external-browser authorization with PKCE under [RFC 8252 · OAuth for native applications](https://www.rfc-editor.org/rfc/rfc8252.html) and [RFC 9700 · OAuth security best practice](https://www.rfc-editor.org/rfc/rfc9700.html). Keep credentials outside command arguments, shareable profiles and logs. A local MCP process should not automatically inherit an operator's administrative privileges.

### Reuse without coupling all permissions

- **Viewer.** Read authorized summaries and details and generate the same redacted HTML or JSON. Require separate rights for a richer data export.
- **Recipe user.** Run a reviewed, fixed recipe revision with validated parameters. Arbitrary code submission or modifying a recipe requires additional analysis rights. Both a person and an agent can use the appropriate route.
- **Analyst.** Use optional interactive or batch workers on an authorized snapshot. Jobs write their own artifacts and scratch. They do not inherit PostgreSQL credentials.
- **Operator.** Keep future collection changes separate from report parameters. A later temporary override could reuse the [live-control coordinator](../../docs/live-controls.md) with preview, expected revision, acknowledgement, expiry and audit. Use the existing mounted ConfigMap path for persistent policy. Reducing the TUI refresh rate does not alter sampling. Installing extensions or changing PostgreSQL stays in the explicit independent setup workflow.

## REMOTE-04 · Failure modes and the smallest useful trial

**Prototype deployment.** One PGTB workload per database with a private opt-in reader in the owning process. Use short read transactions, a concurrency budget and no long-lived reads behind network requests. Cache inexpensive common summaries. Materialize a report model or publish a consistent slice before slow rendering, downloads and agent work. The collector can continue to operate with remote access disabled. For teams requiring independent availability, use a separate reader over published immutable snapshots, show publication lag and allow lagging coverage. Do not hand a second pod the live SQLite WAL volume. [SQLite WAL](https://www.sqlite.org/wal.html) and the [backup API](https://www.sqlite.org/backup.html) explain the reader and snapshot constraints.

**Important interaction with the existing health plan.** [Kubernetes probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/) and [Kubernetes · EndpointSlice readiness](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/) connect Pod readiness to normal Service routing. If collector readiness fails whenever PostgreSQL is unreachable, readers can lose exactly the historical data they want during an outage. When the API shares a pod, route on whether the service can safely authenticate and return history. Independently expose sampling health, last successful commit and per-source lag in metrics and the header. Check readiness of every container contributing to the pod. Start the reader against previously committed history even if the first database reconnect fails. Keep the existing collection-only readiness policy for installations without a reader. If both readiness policies are mandatory, give the reader a separate Deployment over published data. A second port or Service on the same pod does not independently control pod readiness.

| Failure or trial | Expected result |
| --- | --- |
| One incident, many readers | Compare local history, remote JSON, TUI, HTML and MCP over the same pinned revision, with the same permissions. Verify total calls, weighted times, exclusions and baseline against the workload ledger. Include late observations and source-specific gaps. |
| Database goes offline while PGTB is healthy | Service remains available for history. Status reports degraded sampling and exact data age. A requested recent period shows gaps. Never quietly slide it backwards to the last good interval. |
| Client loses its forward or pod rolls | Mark last display stale. Restore connection with backoff and recheck identity. If the selection survives, reattach. If history or job state is gone, explain it. Never start a second collector. |
| CNPG changes primary | Start a new source segment using existing measurement rules. Preserve pre-failover evidence. Do not subtract counters across instances. Distinguish this from reconnecting the terminal. |
| Client retries after a report acknowledgement was lost | Recover the original job by caller-bound request ID. Simulate an interrupted stream. Leave no final partial file. Expired artifacts get an explicit answer. |
| Reader-only deployment | With no Python, model, MCP server or notebook installed, verify browsing and HTML export. Confirm a denied raw bundle, arbitrary program, collection change and setup attempt. |
| Client load increases | Compare baseline ingestion with several dashboards, a slow download and an analytical job. Record missed intervals, commit lag, WAL growth, peak memory, response size and total requests per poll. Test conditional refresh and cancellation. |

**Suggested sequence.** Prove the same report locally and through a manual forward. Then test the local TUI as a remote reader and shared access from a CLI and MCP adapter. Add one-command forwarding and durable job retrieval. Test a private team route before adding a browser form or remote collection changes. The first experiment can use existing synthetic fixtures. A real Kubernetes trial must still verify identity, RBAC, readiness, port-forward interruption and CNPG behavior.

**Status.** The shared access model is selected. Transport details and failure experiments remain unverified. No cluster, tunnel, implementation or integration test was run.
