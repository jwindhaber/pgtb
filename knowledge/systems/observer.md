---
topic: "What can change while an observer is running?"
tags: [Rust, Tokio, CNPG, Kubernetes, ConfigMap, credentials, lifecycle]
basis: literature-and-inference
local_trials: none
---

# What can change while an observer is running?

[Research index](../README.md) · [Investigations](../checks.md) · [Sources](../sources.md) · [Experiment record](../experiments/README.md)

## CONTROL-01 · Four independent states

**Server inventory** answers what exists. **Visibility** answers what this role can read. **Collection** describes actual polling and coverage. **Analysis policy** selects which questions to evaluate. An installed extension might be unused, and a disabled diagnostic may share its source with three active ones. Changing a filter affects presentation. Enabling a probe creates a new measurement boundary. See [provider evidence](../statistics/providers.md).

**Design inference.** A configuration revision can change without altering every series. A source generation changes if meaning or comparability breaks. An uninterrupted cadence change can retain counters under the [interval rules](../statistics/intervals.md). A pause, privilege change or new population needs a baseline. Results dispatched under an older generation cannot seed a newer one. A temporary override should release only fields it still owns.

## Which technical constraints matter in Rust?

| Constraint | Consequence for research and testing | Reference |
| --- | --- | --- |
| A slow display can skip intermediate frames | A latest-value channel suits the current view. An acknowledged command or durable interval needs ordered delivery and bounded backpressure. | [Tokio watch channel](https://docs.rs/tokio/latest/tokio/sync/watch/index.html) · [Tokio bounded mpsc](https://docs.rs/tokio/latest/tokio/sync/mpsc/index.html) |
| Long polls compete with new work | Test skipped ticks, a blocked history writer and late cancellations. An in-flight result retains its original identity. | [Tokio skipped ticks](https://docs.rs/tokio/latest/tokio/time/enum.MissedTickBehavior.html#variant.Skip) · [PG 18 · runtime config client](https://www.postgresql.org/docs/18/runtime-config-client.html) |
| Connection setup and TLS policy are independent | Verify CA and hostname against the correct endpoint. A preference for encryption is weaker than requiring verified transport. Test a mismatched hostname and credential rotation. | [tokio-postgres](https://docs.rs/tokio-postgres/latest/tokio_postgres/) · [Connection configuration and TLS modes](https://docs.rs/tokio-postgres/latest/tokio_postgres/config/struct.Config.html) · [rustls integration](https://docs.rs/tokio-postgres-rustls/latest/tokio_postgres_rustls/) · [PG 18 · libpq ssl](https://www.postgresql.org/docs/18/libpq-ssl.html) |
| Synchronous local history competes with the async runtime | Test a dedicated writer with atomic batches, a bounded queue and short readers. A view can be newer than the last durable commit. | [rusqlite](https://docs.rs/rusqlite/latest/rusqlite/) · [storage evidence](history.md) |
| Terminal rendering and input depend on platform | Fixed screen fixtures can check selection, cell width and resize. Real consoles still need interruption and restoration tests. | [clap](https://docs.rs/clap/latest/clap/) · [Ratatui](https://docs.rs/ratatui/latest/ratatui/) · [Ratatui TestBackend](https://docs.rs/ratatui/latest/ratatui/backend/struct.TestBackend.html) |

## OPS-01 · A service address is not a server identity

- In a [CNPG failover](https://cloudnative-pg.io/docs/1.31/failure_modes/) the service can route to another server. Preserve the old segment and stop privileged probes. Confirm the new database, role, start time, credentials, capabilities and infrastructure mapping. Rebaseline even when the DNS name stays stable.
- [CNPG 1.31 PostgreSQL configuration](https://cloudnative-pg.io/docs/1.31/postgresql_conf/) describes the managed configuration path. A parameter prefix can cause preload and create extension objects across databases. Changing the final triggering parameter can also affect lifecycle. Check [declarative database ownership](https://cloudnative-pg.io/docs/1.31/declarative_database_management/), image and operator version. A single observed database does not guarantee a single-database administrative change.
- [ConfigMap update behavior](https://kubernetes.io/docs/concepts/configuration/configmap/#mounted-configmaps-are-updated-automatically) distinguishes projected files, environment variables and subPath. A directory mount can update eventually. An environment value remains fixed in a running process and a subPath mount misses updates. A complete valid revision, an observed revision and a last accepted revision can differ. Keep credentials and privileged actions separate from reloadable settings. See [Kubernetes Secret mounts](https://kubernetes.io/docs/concepts/configuration/secret/#using-secrets-as-files-from-a-pod) and [CNPG role management](https://cloudnative-pg.io/docs/current/declarative_role_management/).
- [Kubernetes volume access modes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#access-modes) and [Kubernetes health probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/) address different failure modes. A volume access mode alone may allow several processes. Test explicit single-writer exclusion. A disconnected target can leave a functioning process in backoff. Treating every database outage as a dead observer can cause repeated restarts.
- Bounded work can use a [Kubernetes Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/). A persistent collector needs a durable store and consistent snapshot extraction. A file transport such as [kubectl exec](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_exec/) cannot turn an open database file into a consistent backup. See [history](history.md).

**Proposed test.** Interleave an interval change, a paused source and a late poll. Inject an invalid reload, supersede one temporary field and let the override expire. Verify independent series, effective revisions and gaps. Repeat with credential rotation and a server switch in a separate CNPG lab. Do not infer cloud failover behavior from a standalone Docker restart.

[Architecture decisions](../../docs/architecture.md) · [Control design](../../docs/live-controls.md) · [Installation planning](../../docs/capabilities.md)
