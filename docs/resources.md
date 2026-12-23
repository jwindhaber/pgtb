# Should this PostgreSQL instance be bigger or smaller?

[Plan](README.md) · [Measurement](measurement.md) · [OLTP investigations](oltp.md) · [Validation](validation.md)

Make **insufficient evidence** a useful outcome. An operator with just a database login can identify spill-heavy statements or rising PostgreSQL buffer misses. Recommending a change to the database container's resources needs information about the container and representative demand.

## Two levels of visibility

Before collecting a time series, offer the [configuration comparison](static-review.md). G01–G06 use current settings and declared budgets. They can identify a worker ceiling or model operation memory on an idle database. C01–C04 below address observed demand and sizing. A profile difference alone never supports a capacity finding.

**SQL only.** Read allowlisted settings such as `shared_buffers`, `work_mem`, `hash_mem_multiplier`, `maintenance_work_mem`, `effective_cache_size`, connection and parallelism limits. Record session overrides as unknown for other roles. The [planner's effective_cache_size](https://www.postgresql.org/docs/18/runtime-config-query.html#GUC-EFFECTIVE-CACHE-SIZE) is an estimate, with no memory allocation of its own. Combine database, statement and instance counters, waits and checkpoint activity. Report which extra evidence would distinguish memory pressure from slow storage.

**Optional infrastructure data.** Accept a timestamped offline metrics file first, then an explicitly configured read-only [Prometheus range query](https://prometheus.io/docs/prometheus/latest/querying/api/#range-queries) integration. Store selected observations with the capture so reports work offline. Prefer existing exporters. A separate PGTB pod cannot infer the database's limits from its own container. Do not mount the host filesystem or assume access to Kubernetes APIs.

| Scope | Capture if available | Interpret with care |
| --- | --- | --- |
| PostgreSQL container | CPU seconds, quota, throttled periods and time, memory current, working set, anonymous and file-backed memory, requests, limits, restarts and OOM events | Compute cores used as change in CPU seconds divided by elapsed seconds. A request informs scheduling. Compare consumption to effective limits where present. |
| Database cgroup / node | Reclaim, file refaults, memory and I/O pressure stall time, swap, node pressure and competing workloads | [Linux cgroup v2](https://www.kernel.org/doc/html/latest/admin-guide/cgroup-v2.html) exposes detailed signals. Exporter coverage varies. Node contention can affect a lightly loaded container. |
| Data and WAL volumes | Read/write bytes, operations, latency, queue depth, service limits, free capacity | Attribute only mapped volumes. Shared devices and storage-provider throttling weaken attribution. |
| Application or workload driver | Offered and completed requests/s, active clients, errors, queue depth and latency distribution by operation | Needed to distinguish demand changes, backpressure and user-visible regressions. Percentiles require a suitable distribution source. |

Record the source identity, units and resolution. Map the connected server to a verified namespace, pod UID, container and observation period. Use the operator's primary history or an explicit mapping. A service name or current primary label alone cannot identify yesterday's pod. Split at restart, promotion, changed limit or mapping. Reject ambiguous series, stale samples, counter resets and excessive clock skew. Keep original timestamps and mark partial overlap. Never fill gaps with zero or duplicate the same instance total across database reports for aggregation.

## Distinguishing common bottlenecks

| Symptom | Evidence to seek | First controlled experiment |
| --- | --- | --- |
| One query spills while the container has headroom | Temp blocks per call, plan showing external sort or batched hash, row estimates and concurrency | Reduce input or change the access path. Test a session-local memory increase under representative concurrency. |
| Larger hot set, rising read latency | Repeated buffer reads per business operation, elevated read time or I/O waits, file refaults, reclaim or pressure, mapped storage reads and slower requests | Replay the same hot set with more container headroom. Separately test shared-buffer sizing and a smaller index set. Compare warm steady states. |
| High buffer misses during a sequential export | Bulk-read context, one-pass access and unchanged foreground latency | Reschedule or isolate the scan. Verify whether reused pages were displaced before proposing more RAM. |
| Commit latency rises during writes | WAL writes and sync timing, checkpoint bursts, synchronous replication waits and volume latency | Compare storage and replica behavior under the same write rate. More cache may leave commit latency unchanged. |
| High CPU and slow requests | Sustained cores near quota, throttled periods, runnable pressure, queue growth and optional per-query CPU | Compare query changes with an isolated CPU quota change. Investigate node pressure if the container has headroom. |
| Long execution time with little CPU | Lock chains, I/O waits, client backpressure or replica acknowledgement | Resolve the blocker or isolate the wait source before resizing. |
| Memory limit events or OOM kills | Peaks, concurrent sorts, parallel workers, maintenance, role overrides and connection growth | Escalate as a reliability finding. Test bounded concurrency and memory budgets alongside additional headroom. |

A spill can occur with substantial available RAM. [PostgreSQL operation memory](https://www.postgresql.org/docs/18/runtime-config-resource.html#GUC-WORK-MEM) is budgeted per operation and may multiply across workers and sessions. For example, 40 sessions each using two simultaneous 16 MiB sort allocations could use about 1.25 GiB for sorts alone. Hashes have a separate multiplier. Use this example to test sensitivity to concurrency. Measure resident memory independently.

Conversely, an apparently full cache can be healthy. [Kubernetes working set](https://kubernetes.io/docs/tasks/debug/debug-cluster/resource-metrics-pipeline/#memory) includes some file-backed cache and is heuristic. High occupancy, a low hit ratio, one spill, or an index larger than shared buffers is insufficient to recommend more memory. PostgreSQL [buffer misses may still hit the OS cache](https://www.postgresql.org/docs/18/monitoring-stats.html). Optional [pg_buffercache](https://www.postgresql.org/docs/18/pgbuffercache.html) can show current shared-buffer residency. It cannot see the OS cache or predict reuse. Never evict production pages to test a theory.

## When to propose a resizing trial

1. **Establish coverage.** Show covered peak windows, maintenance, backups, batch cycles and failover demand. Require operator confirmation of representative periods. Use seven days including a known peak as a starting review horizon, longer for monthly work. A short local capture can flag immediate pressure but cannot support downsizing.
2. **For growth**, require a repeated service symptom, pressure in the matching resource and evidence from another layer consistent with the proposed mechanism. Present alternatives and a reversible test. A single OOM warrants prompt investigation even without a complete history.
3. **For reduction**, assess CPU and memory independently. Require sustained peak headroom, stable latency and throughput, known limits, no relevant pressure or missing peak telemetry and room for concurrency, maintenance and recovery. Evaluate requests, limits and PostgreSQL allocations separately. Review [Kubernetes resource semantics](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) and [CloudNativePG settings](https://cloudnative-pg.io/docs/1.31/resource_management/) together.
4. **Validate in isolation.** Test one smaller or larger resource tier at a time in a production-like environment. Warm caches after restarts, include peak and recovery traffic and hold workload shape fixed. Compare tail latency, errors, throughput, throttling, refaults and storage latency. Stop on a breached budget, growing queue, new pressure or OOM. Roll back to the recorded configuration.

Give a recommendation such as **“Test the next smaller CPU tier. Memory reduction remains unassessed because the monthly import is missing.”** Quote actual peaks, coverage and limits. Never generate an exact safe memory size from averages or automatically change a deployment.
