---
topic: "Is this PostgreSQL instance resource constrained?"
tags: [Kubernetes, CNPG, cgroup, Prometheus, pressure, CPU, IOPS]
basis: literature-and-inference
local_trials: none
---

# Is this PostgreSQL instance resource constrained?

[Research index](../README.md) · [Investigations](../checks.md) · [Sources](../sources.md) · [Experiment record](../experiments/README.md)

## RES-01 · Attribute the sample before sizing

A database connection exposes settings and activity. A separate observer's container reports its own limits. Identify the namespace, pod UID, container, server lifetime, role and mapped data and WAL volumes for each time span. A current service address cannot identify yesterday's primary. Verify scrape interval, time alignment, original resolution, counter resets and missing samples. Split the comparison at a switchover, a changed limit or an ambiguous mapping.

[Kubernetes requests and limits](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) distinguishes scheduling requests and enforced limits. Preserve fractional CPU quotas and distinguish an absent limit from zero. See [CNPG 1.31 resource management](https://cloudnative-pg.io/docs/1.31/resource_management/), [CNPG 1.31 metrics](https://cloudnative-pg.io/docs/1.31/monitoring/) and [Prometheus range queries](https://prometheus.io/docs/prometheus/latest/querying/api/#range-queries) for operator and external context. A declared resource profile can support [configuration comparisons](../configuration/pgtune.md) even when operational evidence is missing.

| Symptom | Evidence worth aligning | Disconfirming example |
| --- | --- | --- |
| Many temporary bytes | Plan node and spill shape, temp blocks per call, concurrent operations, memory and latency | One low-budget sort spills on a lightly loaded instance. |
| Large index, lower hit rate | Reuse after warm-up, mapped reads and latency, reclaim, file refaults and pressure | One sequential export misses shared buffers but leaves critical requests healthy. |
| Commit latency | WAL writes and syncs, remote acknowledgements, checkpoints and volume queues | A synchronous standby dominates while data-device traffic stays flat. |
| CPU near quota | CPU seconds per second, throttling, runnable demand, offered and completed load | Many short throttled periods have little end-to-end impact. |
| Low apparent usage | Peak operation mix, backups, maintenance, recovery, failover and seasonal bursts | A quiet week omits a critical month-end operation. |

The [Kubernetes resource metrics](https://kubernetes.io/docs/tasks/debug/debug-cluster/resource-metrics-pipeline/#memory) working set can include file-backed memory. Compare anonymous and file-backed usage, OOM events and [Linux cgroup v2](https://www.kernel.org/doc/html/latest/admin-guide/cgroup-v2.html) pressure signals. A full cache can be healthy. A shared buffer miss can still use the OS cache. Neither observation alone identifies a RAM shortfall. Avoid inferring per-query CPU from container utilization or wait-free samples.

**Proposed comparison.** Predeclare representative windows and service limits. Replay matched arrivals and operation mix at two bounded resource levels. Change one dimension at a time. Include warm-up, errors, queue growth, tail latency and recovery. Test maximum throughput separately from steady offered load. Revert on a service regression. Unknown peak coverage rules out a confident reduction. See [C01–C04](../investigations/resources.md) and [sizing rationale](../../docs/resources.md).
