# Rust collector and deployment design

[Plan](README.md) · [Interface](experience.md) · [Measurement rules](measurement.md) · [Validation](validation.md)

Use one Cargo package to start, with a thin `pgtb` binary over a library. Keep terminal, PostgreSQL and storage types at the edges. This lets a test feed recorded or synthetic observations into the same analysis used by both interfaces.

The [one-shot review](static-review.md) branches after the capability probe. A bounded catalog reader supplies typed facts to a pure Rust evaluator alongside optional resource assumptions and check preferences. The evaluator returns evidence, limitations and next steps to the same output and history components. It can finish without starting the interval scheduler. Keep the upstream calculator reference and rule versions in the result. No JavaScript runtime or external tuning service is needed.

```text
CLI / live TUI / mounted configuration
                |
         revision coordinator <--- temporary override / expiry
                |
         target + policy -----> read-only probe -----> capability snapshot
                |                                            |
                +-----------> scheduler <--------------------+
                                 |
            activity     counters     relations     sizes
                                 |
                 validate identity and coverage
                                 |
                   compute interval or gap
                                 |
                 single local history writer
                                 |
                  shared window aggregation
                    /          |          \
              live TUI    CLI summary   HTML / JSON

Explicit setup review --> separate admin connection --> re-probe as observer
```

## Component boundaries

| Area | Responsibility and candidate Rust libraries |
| --- | --- |
| Entry points | [clap](https://docs.rs/clap/latest/clap/) for commands, Serde for typed configuration and versioned exports. Validate durations, target, limits and mutually exclusive options before connecting. |
| Connection and discovery | [tokio-postgres](https://docs.rs/tokio-postgres/latest/tokio_postgres/) with [rustls integration](https://docs.rs/tokio-postgres-rustls/latest/tokio_postgres_rustls/). Own the connection task and propagate failures. Probe once per connection, then periodically recheck relevant settings. |
| Admin | Join three independent records by stable IDs. Inventory reflects server facts. The scheduler reports actual collection. The analysis engine owns check preferences, evidence readiness and evaluation results. Use the same records in the wizard, [Admin](admin.md), F2, headless status and offline reports. |
| Live controls | One [coordinator](live-controls.md) validates commands, acknowledges revisions, tracks per-source generation and expiry and publishes effective state. Run explicitly authorized diagnostics in a separate, bounded operator session. |
| Sources | Give each source a capability predicate, cadence, scope, cost budget, versioned column list and decoder. Use explicit projections and bound parameters. Discover the extension schema, validate membership and quote identifiers. No user-provided SQL in a profile. |
| Measurement | Pure Rust values for target, segment, sample, interval, dimensions, units and quality. Keep counters, gauges, sampled observations and catalog metadata distinct. Convert exact decimal counts without routing them through floating point. |
| History | [rusqlite](https://docs.rs/rusqlite/latest/rusqlite/) behind a bounded queue and dedicated blocking thread. One writer, transactional interval commits, separate short report reads. |
| Analysis | One deterministic aggregation and rule engine. Inputs are a time range, filters, source coverage and rule version. Produce a common view model with evidence links and reasons for missing values. |
| Open-ended analysis | [Investigation service](agent-analysis.md) over stable published observations. Separate SQL and Python workers, job state, artifacts and recipe revisions. The collector does not embed an agent runtime. |
| Presentation | [Ratatui](https://docs.rs/ratatui/latest/ratatui/) with Crossterm for Windows/Linux, plus plain text, HTML and JSON renderers. A [Tokio watch channel](https://docs.rs/tokio/latest/tokio/sync/watch/index.html) can deliver the latest view even when the terminal is slow. Never use a latest-value channel for durable records. |

Choose compatible crate versions and commit a lockfile during implementation. Verify Windows builds, TLS provider features and the actual SQLite library version in CI. Keep setup privileges out of the collector's configuration and connection types.

## Terminal navigation state

Implement the [Workload first interface](experience.md) as a local consumer of the same analysis model used by reports. Keep three responsibilities separate.

- **Commands and help.** Define the nine workload views and Admin, numeric keys, aliases, available actions and shortcuts once. Use that definition for the header, `?`, command completion and input handling. Route keystrokes to the focused prompt or overlay before the view. Map optional mouse actions to the same commands.
- **Navigation history.** Keep a bounded stack of view state with scope, time selection, filters, sort, selected identity and scroll position. Derive breadcrumbs from the stack. On refresh match a statement by its full key and segment, a relation by object identity and lifetime, or a backend by PID and start time within its segment. Never use row position as identity. Preserve a pinned historical window. A rolling window continues to advance while navigating.
- **Rendering and control.** Recalculate the local view on incoming snapshots, input or resize. Use terminal cell widths for truncation and escape untrusted control sequences. Freeze holds the display at its current revision while health and revision messages continue. Only explicit collection actions go through the [coordinator](live-controls.md). A column or sort preference cannot change the collector's SQL or restart its baselines.

## Collection lifecycle

1. **Validate and connect.** Acquire exclusive writer ownership of the store. Use a direct PostgreSQL connection with a dedicated role, application name and read-only session defaults. Require TLS with CA and hostname verification. [The driver defaults to preferring TLS](https://docs.rs/tokio-postgres/latest/tokio_postgres/config/struct.Config.html), so require transport encryption and configure certificate verification in rustls. Support a deliberately selected local Docker plaintext profile. Never downgrade on certificate failure.
2. **Probe and baseline.** Save a sanitized capability snapshot, server start time, database OID, recovery state, version, block size, observer identity and available endpoint evidence. Start one segment per connection. A client through a transaction pooler may change backends between transactions. Prefer a direct service and warn or decline continuous attribution when identity is unstable.
3. **Schedule.** Begin with one persistent session, serialize small reads and stagger expensive groups. Prioritize activity. Use monotonic deadlines with [missed ticks skipped](https://docs.rs/tokio/latest/tokio/time/enum.MissedTickBehavior.html#variant.Skip). Initial budgets to test are 5 s for connect, 2 s per statement, 200 ms for lock acquisition and a client deadline for each group. Set [timeouts](https://www.postgresql.org/docs/18/runtime-config-client.html) for the observer session only. Roll back failed groups and reconnect if cancellation cannot be confirmed.
4. **Bound work.** Stream counters without SQL text. Measure fetched rows, duration, queue depth, stored bytes, missed deadlines and query errors by source. Limit relation size work to small batches, initially 50 objects per pass through the scheduler. Yield between batches. Increase intervals or suspend expensive sources on repeated budget overruns and announce the change. Never replace a complete statement scan with a lifetime top ten. If even a streamed scan exceeds the row or memory budget, mark that source incomplete and suggest a narrower scope.
5. **Commit and publish.** Keep the previous complete counter sample per source in memory. Persist a whole interval and its quality atomically before showing it as saved. A blocked writer must back off polling and mark missed intervals. If local persistence fails, stop accepting data, report the cause and preserve the last committed range.
6. **Reconnect or stop.** On lost connectivity, show stale data with its age, close the segment and retry with jittered exponential backoff capped at 60 s. Re-resolve DNS and reread secrets. Never calculate a delta across reconnects. A fixed run ends on its original deadline. On Ctrl+C or SIGTERM, stop scheduling, attempt a bounded last sample, drain the writer, close the run and restore the terminal. Recognize an interrupted run at next startup.

## Local history and costs

**Decision for the first release.** Bind one process, one target database and one private store together. A second database gets its own pod and PVC. Reject multi-target configuration and accidental reuse of a store for a different configured target. Keep a stable user-assigned target ID across promotions and separate observed server segments. Sharing a server does not make its instance metrics additive. Stagger collectors and account for their cumulative polling cost. Where several pods share an instance, allow instance polling to be disabled on all but one.

| Option | Useful for | Decision |
| --- | --- | --- |
| Rotated JSON Lines or compact binary files | Sequential replay, fixtures and export | A range query, deduplication, crash recovery, concurrent reporting and pruning would need custom machinery. Keep as an interchange option. |
| [SQLite](https://www.sqlite.org/whentouse.html) on local storage or a private volume | A single writer committing small batches, indexed time windows, joins and portable offline analysis | Default. One writer matches the collection model. Benchmark retention deletes, long readers and high key counts. |
| [Parquet](https://parquet.apache.org/docs/overview/) files with an analytical reader such as DuckDB | Compressed historical archives and scans over selected columns | Export sealed windows if durable S3 storage or long-range reporting justifies it. See the [DuckDB, S3 and Iceberg comparison](storage.md). |
| Separate PostgreSQL or metrics service | Shared history, many targets, central backup and access control | Revisit when cross-target analysis is required. Avoid operating a second service for a local investigation. Keep fingerprints out of Prometheus labels. |

Use a versioned SQLite file on the user's machine or a private filesystem volume in the pod. No schema, background worker or history database is required on the observed server. A single-file capture supports disconnected analysis. For a live store use SQLite's [online backup API](https://www.sqlite.org/backup.html) for a consistent copy or render a report directly. Never copy just an open database file with outstanding WAL.

| Stored record | Minimum contents |
| --- | --- |
| Run and segment | Format version, target alias, connection epoch, UTC bounds, end reason, policy, sanitized capabilities and configuration changes |
| Configuration history | Sanitized revision diff, origin, wall-clock and monotonic boundary, requested vs effective polling, override expiry and new source generations. Retain a checkpoint of effective settings at each pruning boundary. |
| Check history | Versioned definitions and effective policy by ID, applicability, coverage and evaluation results with evidence windows. Mark prior results as historical on opt-out. Reproducing saved results never requires querying the live server. |
| Source interval | Source, generation, start/end revisions and scope, start/end timestamps, monotonic duration, collection cost, success/gap/reset reason, completeness and eviction evidence |
| Measurements | Nonzero counter deltas by key, compact presence or continuity information, point gauges and sampled activity counts. Keep coverage even on idle ticks. |
| Object dictionary | Versioned relation and index identities, names, definitions needed for safe rules in sanitized form, tablespaces, partitions, constraints and size timestamps |
| Bookmarks | Named ranges, aliases, exclusions and comparison settings. Store report and rule versions with exports. |
| Workload evidence | Fingerprint-to-operation labels, provenance, reviewed plan variants, index references with validity periods, protected read budgets and experiment conditions |
| Resource data | Source, mapped pod identity, effective limits, sample timestamps, value, units, validity and evidence of gaps |
| Summaries | Bucket, segment, scope, key, aggregation inputs, observed duration, missing samples, capabilities and reset boundaries |
| Optional exports | Stable interval and batch IDs, schema and fact family, pending byte count, publish watermark, manifest reference and verification status |
| Optional B-tree evidence | Scope, source version, sample count, original page count, concentration, splits, record bytes and coverage. Keep the aggregate separate from regular counters. |

**Physical layout to prototype.** Use typed tables for statement, relation, index, sampled activity and resource facts with compact dictionary keys. A unique source interval ID plus dimension key prevents duplicate contributions. Store timestamps and durations as integers with explicit units. Preserve large exact values using checked integer arithmetic in Rust and an exact encoding for overflow. SQLite [floating-point values are approximate](https://www.sqlite.org/floatingpoint.html) and [integer sums can overflow](https://www.sqlite.org/lang_aggfunc.html). Measure two primary access paths, a time-range scan grouped by identity for rankings and an identity-range scan for one query's history. Compare query plans before adding a second index to every fact table.

Retain the inputs to recompute rankings across arbitrary **complete** intervals. Slow, infrequent statements must survive even when they never reach a particular interval's top ten. Start a new baseline after a crash. Keep explicit visibility and lifecycle information so suppression of unchanged rows does not invent zeroes.

**Sizing exercise.** With 500 changed statement keys every 30 s, a day has 1.44 million statement rows. At a hypothetical 200 bytes per row including indexes that is about 275 MiB/day before other sources. At 5,000 changed keys it is about 2.7 GiB/day. Measure the actual cost in the harness and show an estimated retention horizon after warm-up.

### Retention must fit the question

For continuous mode, test **24 hours of detail and 35 days of hourly summaries** under an initial 1 GiB history target. Treat both durations as goals. A 35-day history can include a monthly job and weekday peaks. It cannot certify coverage of quarter-end or traffic handled elsewhere. Keep completed local captures separate from service pruning.

- Roll up by key and segment, retaining additive counters, denominators, active sample sums and counts plus duration-weighted active and wait totals and covered seconds, gauge minima/maxima/last values with timestamps, protection and object lifetimes, settings changes, gaps and reset evidence. Include last observed scans and visible intervals for unchanged indexes. Preserve brief pressure events and the worst measured peaks. Keep known queries outside the top ten. Use only mergeable histograms for combined percentiles.
- Summarize closed intervals exactly once. Align buckets to UTC, assign whole intervals by end time and retain actual bounds. Split at incompatible changes. In one transaction publish summaries with a source watermark before old detail becomes eligible for deletion. Retry idempotently after interruption. Choose either detail or summary for each covered span. Show the effective resolution and exclude incomplete edges when finer history is gone.
- Estimate the cost before promising coverage. At 500 active fingerprints per hour, 840 hours × 500 × 200 bytes is about 80 MiB for statement summaries alone. At 5,000 active keys it is about 801 MiB. A large catalog and churn can dominate even these estimates. Report measured growth by family and forecast the effective horizon.
- Apply the [configured retention policy](storage.md#retention-policy) to continuous history. Protect summaries, publish them before pruning detail, and preserve unacknowledged exports when archival is required. Record lost coverage and affected bookmarks. Suppress absence-based index findings and downsizing advice when the required horizon no longer exists.
- Prune in small batches. Track logical retained bytes separately from physical free space, journal size, scratch space and export needs. [SQLite reuses freed pages](https://www.sqlite.org/pragma.html#pragma_auto_vacuum) and may retain its previous file size. Stop safely before disk exhaustion. Leave headroom beyond the retention budget and use a filesystem quota where a hard ceiling is required.

For simultaneous reporting, use [SQLite WAL](https://www.sqlite.org/wal.html) on a local or single-host block-backed filesystem with working locks. Budget for checkpoints, bound read transactions and use a release with the documented WAL-reset fix. Avoid shared network filesystems.

**Analysis boundary.** Give the report engine a window reader that declares available time ranges, resolutions, source identity, schema version and quality. Implement SQLite first. A future DuckDB reader can aggregate sealed Parquet in the reporting process. Use identical semantic fixtures across both paths. Keep export, remote credential handling and analytical scans independent of the polling loop.

**Analysis access.** Publish committed detail and quality metadata alongside deterministic views. Pin an investigation without holding a SQLite transaction open. Both CLI and MCP can submit analytical programs to separate workers over this revision. Use a Jupyter IPython kernel for exploration and clean Python or DuckDB SQL execution for saved recipes. Keep durable source separate from job scratch and versioned results. Collection and built-in reports need none of the interactive infrastructure.

## Remote access

**Decision.** Offer one optional, private, versioned HTTPS API for history, reports and analytical jobs. Run the initial reader in the process owning the store. A local CLI, remote TUI and MCP adapter call the same Rust operations and use the same result schemas, ranking rules, coverage and authorization checks. Local capture and offline readers can call the library directly. See [REMOTE-01 to REMOTE-04](../knowledge/systems/remote-access.md) for alternatives and failure cases.

- **Connect.** Use a private Kubernetes ClusterIP Service. Start with an operator-managed loopback port forward or a private HTTPS route. Verify the service identity even through a tunnel, authenticate the caller and check the returned target. A later built-in forward uses the same protocol. The client never needs the database password, pod execution or a mounted history volume.
- **Browse.** Return JSON for discovery, status, summaries and paged evidence. Poll the visible view conditionally. Show service connectivity, sample age and gaps separately. Resolve live relative windows against server time, offline ones against the last retained sample. Return exact UTC bounds. After a disconnect, mark the display stale and verify target and revision before resuming. Never start a collector from a remote reader.
- **Permissions.** Authorize reads, detailed downloads and job execution separately on every request. IDs confer no permissions. Admin and F2 are read-only remotely. Keep extension installation and collection changes outside this API. A report reader needs no analytical runtime.
- **Deliver.** Bound concurrency and read transactions. Materialize the requested revision before expensive work. Render HTML and JSON from one report model. Persist long-running job status with a caller-bound request ID, reject conflicting reuse, and support reconnect, cancellation and artifact download. Stream to a temporary file, validate length and digest and rename only after success. Run optional [analytical workers](agent-analysis.md) separately.

### Freeze, pin and save

| Action | Lifetime and guarantee |
| --- | --- |
| Freeze display | Hold the displayed selection at a single revision. Continue sampling and health updates. Unfreeze to follow again. No storage reservation. |
| Pin evidence | Bind target, segments, UTC bounds, filters, baseline, source watermarks, schema and check versions to an immutable investigation ID. Materialize under a separate quota with an explicit expiry. If that revision is no longer available, offer a deliberate refresh. |
| Save investigation | Persist the selection, notes, method and evidence references. Show expiry for each dependency. For durable replay, explicitly preserve the input bundle and recipe with their versions. Saving a reference alone cannot extend retention. |

Apply the same rules locally and remotely. Export and agent handoff require an exact pin, acquired on demand if needed. If a pin expires, never substitute newer data. Pinned bundles must survive normal history pruning until expiry without holding a SQLite transaction open. Reject new pins if the separate budget is exhausted.

## Kubernetes and CloudNativePG

- **Topology.** Run a separate single-replica Deployment with a recreate strategy and a dedicated PVC. Prefer [ReadWriteOncePod](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#access-modes) where supported and retain an application writer lock. Use a [Job](https://kubernetes.io/docs/concepts/workloads/controllers/job/) with separate output storage for a bounded investigation. Do not place a collector inside each operator-managed database pod.
- **Connection.** Use the primary service, for example `shop-rw.data.svc`, with a matching certificate name. CloudNativePG [moves the service on failover](https://cloudnative-pg.io/docs/1.31/failure_modes/). On reconnect or promotion, re-probe, check the intended role and start a fresh segment. For a primary-only profile wait while connected to a standby. Use a stable per-instance endpoint for any future replica capture.
- **Configuration.** Mount a ConfigMap with target, database, observer, role expectation, durations, intervals, limits, retention, output paths and required features. Mount credentials and server CA as read-only [Secret volumes](https://kubernetes.io/docs/concepts/configuration/secret/#using-secrets-as-files-from-a-pod), avoiding `subPath` for updates. Support [CNPG-managed role credentials](https://cloudnative-pg.io/docs/current/declarative_role_management/). Reopen changed files on a controlled reconnect. Keep secrets out of logs, process arguments and reports. Read headless settings once initially. The later [ConfigMap reload option](live-controls.md) reopens a mounted document, validates it and changes only permitted sources and soft limits. Track configuration health separately from credential rotation and remote reachability.
- **Inputs beyond PostgreSQL.** Support a bounded resource import and later a read-only Prometheus source with an explicit target mapping, TLS, separate credentials, allowlisted series and request limits. Run it independently of PostgreSQL sampling. A missing feed disables [sizing conclusions](resources.md) without blocking native collection.
- **Isolation.** Non-root container, read-only image, writable history path only plus bounded scratch if needed, explicit resource limits, no Kubernetes API token requirement. Allow only necessary routes to PostgreSQL, DNS and configured monitoring, archive or worker services. Enable private API ingress only for authorized clients when configured. Treat captures as sensitive, including names and activity metadata. Enforce file permissions or Windows ACLs and rely on approved encrypted storage.
- **Health.** [Liveness](https://kubernetes.io/docs/concepts/workloads/pods/probes/) checks local scheduler and writer progress while allowing for intentional pauses. Avoid restart loops for a remote outage. For a collection-only deployment, readiness reports fresh required observations and writable storage. With the API enabled, readiness follows the ability to serve committed history. Expose degraded capture health and last successful sample separately during a database outage. See the [outage and recovery scenarios](../knowledge/systems/remote-access.md). Publish low-cardinality self-metrics only. Leave existing [CNPG Prometheus metrics](https://cloudnative-pg.io/docs/1.31/monitoring/) in place. Put individual query IDs and names in reports.
- **Report retrieval.** Prefer the [remote CLI](experience.md#remote-clients) over the private API. When the API is disabled, an authorized operator can use [kubectl exec](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_exec/) to invoke the local report command and stream HTML or JSON to their workstation without a TTY. For a completed Job, release the volume and mount it in an authorized reader pod. No public dashboard or database credentials on the workstation are needed.
- **Interactive analysis of a headless capture.** Publish evidence to a dedicated analysis service or export an offline bundle. A local adapter or approved private endpoint submits jobs and returns references, summaries and requested artifacts while collection continues. The agent needs no terminal in the collector pod.
