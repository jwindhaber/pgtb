---
topic: Measured resource pressure
ids: [C01, C02, C03, C04]
basis: literature-and-inference
local_trials: none
---

# Measured resource pressure

[All investigations](../checks.md) · [Source register](../sources.md) · [Test record](../experiments/README.md)

[Resource attribution](../systems/resource-evidence.md) · [Planning context for C IDs](../../docs/resources.md)

Use the cited version for each mechanism. Interpretations are conditional. All comparisons below are proposed lab work or synthetic replay. See [coverage and scope](../statistics/intervals.md) before comparing counters.

## C01

### Sort or hash spills

**Look for** · temp_blks_written, external sort, hash batches

A spill is local evidence about a plan operation and its budget. Confirm the node and compare bytes per call with input size and concurrent work.

**Alternative or limit.** Temp traffic can arise from another node. Abundant container memory does not prevent operation limits. A low-volume spill can be cheap.

**Discriminating test.** Reduce input first, then vary session-local work memory at fixed concurrency. Check latency, spill reduction and peak memory together.

**Evidence** · [R066 PG 18 · runtime config resource · guc work mem](https://www.postgresql.org/docs/18/runtime-config-resource.html#GUC-WORK-MEM) · [R091 PG 18 · using explain](https://www.postgresql.org/docs/18/using-explain.html)

**Related** · [Q06 Materialized CTE prevents filtering](plans.md#q06) · [G02 Concurrent memory exposure](settings.md#g02)

## C02

### Working set under memory pressure

**Look for** · buffer misses, refaults, reclaim, pg_buffercache

Combine reads per completed operation with mapped device reads, refaults, pressure and request latency. Consider repeated access after warm-up.

**Alternative or limit.** PostgreSQL misses may hit OS cache. Residency is momentary. One-pass exports can depress a hit ratio without harming foreground reuse.

**Discriminating test.** Compare a fixed hot set at two budgets and separately vary index footprint. A reduced miss count without faster requests weakens the sizing case.

**Evidence** · [R086 PG 18 · monitoring stats · pg_stat_io view](https://www.postgresql.org/docs/18/monitoring-stats.html#MONITORING-PG-STAT-IO-VIEW) · [R124 Linux cgroup v2](https://www.kernel.org/doc/html/latest/admin-guide/cgroup-v2.html) · [R126 PG 18 · pgbuffercache](https://www.postgresql.org/docs/18/pgbuffercache.html)

**Related** · [B01 Scattered B-tree writes · UUIDs](indexes.md#b01) · [G01 Buffer and cache assumptions](settings.md#g01)

## C03

### CPU quota pressure

**Look for** · CPU throttling, quota, runnable demand

Match CPU seconds per second, quota and throttling to the database container and offered demand. Correlate with queues and completions.

**Alternative or limit.** A busy node, storage wait or idle quota can mimic underperformance. Throttled periods alone give no application cost.

**Discriminating test.** At constant offered load compare query simplification and a quota change in separate trials. Check queue depth, tail latency, errors and throughput.

**Evidence** · [R127 Kubernetes requests and limits](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) · [R124 Linux cgroup v2](https://www.kernel.org/doc/html/latest/admin-guide/cgroup-v2.html)

**Related** · [G04 Unreachable worker settings](settings.md#g04) · [T01 Requests wait in a connection pool](transactions.md#t01)

## C04

### Unused capacity across peak periods

**Look for** · rightsizing, representative peaks, working set

Low utilization across confirmed peak, maintenance, batch and recovery periods can justify a reversible sizing trial. Preserve named service budgets.

**Alternative or limit.** Working set includes file cache. A quiet week might omit month end. A limit change splits the evidence.

**Discriminating test.** Trial a smaller isolated tier with peak and failover demand. Stop at a budget breach. Missing peak coverage leaves savings unsubstantiated.

**Evidence** · [R125 Kubernetes resource metrics](https://kubernetes.io/docs/tasks/debug/debug-cluster/resource-metrics-pipeline/#memory) · [R127 Kubernetes requests and limits](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) · [R128 CNPG 1.31 resource management](https://cloudnative-pg.io/docs/1.31/resource_management/)

**Related** · [C02 Working set under memory pressure](resources.md#c02) · [C03 CPU quota pressure](resources.md#c03)
