---
topic: Headless HTML report requests and delivery
tags: [AWR, HTML, kubectl, port-forward, SQLite, CronJob, S3, ConfigMap]
basis: design-alternatives
local_trials: none
---

# How can someone retrieve a report from a headless collector?

[Research index](../README.md) · [Report content](reporting.md) · [History](history.md) · [Observer state](observer.md)

For an agent that needs to explore the underlying observations before a report exists, see [agent access to historical evidence](agent-access.md).

For the combined human and agent design, see [remote clients, shared investigation references and service readiness](remote-access.md).

## REPORT-03 · Separate report requests from collection changes

**Research only, 2026-12-22.** Assume one PGTB Deployment per database and a private SQLite volume. PostgreSQL may run under CNPG in a different pod. The workstation needs access to a report delivery path. It need not connect to PostgreSQL. All command names, flags and API shapes below are illustrative.

[Oracle AWR](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/gathering-database-statistics.html) selects historical snapshots for an HTML or text report. [pg_profile](https://github.com/zubkov-andrei/pg_profile) offers a PostgreSQL precedent for investigating a period after an incident. The [CNPG 1.31 kubectl plugin](https://cloudnative-pg.io/docs/1.31/kubectl-plugin/) shows a useful user interaction for requesting a local file from a named cluster. Its troubleshooting ZIP has different contents from a workload report.

### A concrete incident

At 10:30 an operator investigates a slowdown between 09:00 and 09:20 UTC. Choose that exact window and optionally a matching healthy period. Resolve requested bounds to retained complete observations once and record the cutoff. Show the real coverage per source, pauses, resets, primary changes and available resolution. A request at 10:40 for the same bounds should not drift by ten minutes. Persisting the finished file protects it from later pruning.

Offer the same comparisons, workload rankings, waits, I/O, WAL, tables, indexes, resource evidence and findings as the [existing report research](reporting.md). Deliver portable, printable HTML with inline visuals, no external resources, escaped labels and redaction by default. Keep a versioned JSON alternative. A static file can show historical drill-downs. It cannot change a running collector or recover missed samples.

### Ways to trigger and retrieve the report

| Mechanism | Request and result | Main trade-off |
| --- | --- | --- |
| Operator command in the live PGTB pod | [kubectl exec](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_exec/) launches a separate report process against local history. Stream only the file on standard output without a TTY. Write diagnostics separately, check success and discard partial output. | Fewest deployment changes. Pod execution rights exceed what a report reader needs. [Kubernetes RBAC and subresources](https://kubernetes.io/docs/reference/access-authn-authz/rbac/) can scope subresources but does not turn arbitrary execution into an allowlisted report command. |
| Temporary private connection | [kubectl port-forward](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_port-forward/) connects a local client to an optional report-only HTTP listener. The client requests a bounded interval and downloads HTML. No public Ingress is necessary. | Forwarding requires cluster permission and ends with the selected pod. Authenticate and authorize requests independently. A tunnel can provide access to other pod ports. |
| Local Rust command or kubectl plugin | A proposed `pgtb report --remote shop --last 1h --out shop.html` resolves the intended target and uses an approved transport. A `kubectl pgtb` alias can follow [kubectl plugin conventions](https://kubernetes.io/docs/tasks/extend-kubectl/kubectl-plugins/). | One-command ergonomics can stay stable as transport changes. A wrapper cannot reduce the underlying permissions by itself. |
| Scheduled publication | A worker in the owning pod renders closed windows to a private artifact store. Readers retrieve a completed file through object permissions or [S3 presigned downloads](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html). | No interactive cluster access for readers. Bound retention. Treat temporary links as bearer credentials. Publishing reports alone does not require archiving the underlying samples or adding DuckDB. |
| Separate reporting Job | A [Kubernetes CronJob scheduling](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/) or a manual [kubectl create job](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_create/kubectl_create_job/) can request a report through a private endpoint or consume a sealed snapshot or archive. | Isolates heavy generation only when the Job actually performs the analysis. Deduplicate scheduled requests by target, bounds and options. Check for missed windows. [Kubernetes workload creation and access](https://kubernetes.io/docs/concepts/security/rbac-good-practices/) explains why permission to create arbitrary Jobs is broader than permission to read reports. |
| Offline investigation | Export an authorized, consistent history snapshot once, then rerun analyses locally with different parameters. | Exposes more historical data than a redacted report. Useful for repeated analysis on a disconnected machine. |

For a shared team without Kubernetes access, a private authenticated service can expose report creation, status and downloads to an authorized client. A minimal browser form is optional. A quick request can return the file immediately. For long work, [HTTP 202 Accepted](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.3.3) supports returning a request ID and status location. Require authorization on every artifact, including retries. Keep bounded windows, one heavy report per target initially, cancellation, expiry and an audit trail. Avoid arbitrary filesystem paths, queries, upload destinations and raw database credentials as request parameters.

### Where SQLite constrains the design

[SQLite WAL](https://www.sqlite.org/wal.html) supports simultaneous readers and a writer on a suitable local filesystem. A long read can delay checkpoints. Prefer a short consistent read that materializes the report model and closes before rendering or streaming. For costly scans consider a bounded snapshot using the [online backup API](https://www.sqlite.org/backup.html). A live main database file copied alone can omit committed WAL content.

With [ReadWriteOncePod](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#access-modes), a second live Job cannot mount the collector volume alongside its owner. A running sidecar shares the pod but still needs a compatible SQLite access model. A separate reader can take over after a bounded collector releases the volume. Publish the artifact before a short-lived collector exits if later retrieval must be independent of pod lifetime.

### Which parameters should change?

| Request | Scope | Example |
| --- | --- | --- |
| One report | Stored data, one invocation | UTC bounds, comparison period, top N, sections, redaction and file format |
| Recurring delivery | Persistent non-secret schedule and approved destination alias | Every morning, previous UTC day, one file per target and closed window |
| Collection policy | Future observations | Sampling cadence, enabled sources and check preferences. Record effective revision and changed coverage. |
| Privileged target changes | Separate owner workflow | Extension installation, server parameters, restarts or sensitive WAL inspection |

For persistent changes, [mounted ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/#mounted-configmaps-are-updated-automatically) update eventually. Environment values require pod replacement to change. A subPath mount does not receive projected updates. A running process must explicitly reopen and validate the file. Keep the last valid revision. ConfigMaps represent desired state poorly suited to one-shot requests needing acknowledgement. A temporary sampling change benefits from a separate authorized operation with expiry. A command in a second process cannot change the collector's in-memory settings without a communication channel.

**Proposed comparisons.** Generate a fixed-window report during ingestion, compare with the same retained observations offline, and measure writer delays, missed polls, memory and WAL growth. Interrupt a download and repeat a scheduled request. Verify deduplication, incomplete coverage, expiry and access denial. Compare an operator with exec access to a reader with artifact-only access. These options remain untested.
