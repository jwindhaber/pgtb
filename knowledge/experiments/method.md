---
topic: "What would count as convincing evidence?"
tags: [Docker, pgbench, controls, falsification, overhead, workload]
basis: literature-and-inference
local_trials: none
---

# What would count as convincing evidence?

[Research index](../README.md) · [Investigations](../checks.md) · [Sources](../sources.md) · [Experiment record](../experiments/README.md)

[Run record template](README.md) · [Fixture design](../../docs/validation.md)

## LAB-01 · Three comparisons

| Question | Independent check | What it cannot establish |
| --- | --- | --- |
| Does the PostgreSQL mechanism occur? | Known inputs, separate database reads, native utilities and a discriminating control | The correctness of an observer that has not been tested |
| Did the implementation measure and interpret it correctly? | Compare against the same run's scope, identities, units and reference observations. Evaluate the metric separately from the conclusion. | Whether the experiment itself resembles production |
| Did observing perturb the result? | Alternate collector absent and present with identical instrumentation. Then change instrumentation separately. | An acceptable overhead budget for every workload |

A result can contradict the explanation even when every count is correct. If two readers use the same WAL, record their shared dependency. If the driver retries, record attempts and successes separately. Agreement between two views of the same captured rows checks presentation consistency.

## Bounded fixture design

Use [PostgreSQL container images](https://hub.docker.com/_/postgres), [Docker resource limits](https://docs.docker.com/engine/containers/resource_constraints/) and [pgbench](https://www.postgresql.org/docs/18/pgbench.html) as upstream starting points. The existing lab proposal begins with one patched PG18 image, fixed synthetic customers, orders, items and products, ordinary inserts, a skewed lookup and a deliberate missing access path. It aims below 250 MiB seeded data including indexes and stops workload generation at 1 GiB volume use. A periodic guard can overshoot. CPU and memory limits do not bound disk usage. A [PG 18 · runtime config resource · guc temp file limit](https://www.postgresql.org/docs/18/runtime-config-resource.html#GUC-TEMP-FILE-LIMIT) is per process and cannot replace a volume budget. Record actual storage, image digest, seed and effective settings.

Keep workloads small by changing distributions, invalidating a single hypothesis or using matched copies. Generate high-cardinality histories through synthetic replay. Use recorded or synthetic boundary cases for slot exhaustion, freeze ages and notification saturation. Do not create dangerous resource conditions to exercise an alert. Separate the fixture administrator, workload, observer and independent checker.

## Select the cheapest discriminating experiment

- **Calculation or policy** · Reproduce [PGTune](../configuration/pgtune.md) outputs and [weighted arithmetic](../statistics/intervals.md) without a database. This cannot prove an optimum.
- **Catalog** · Empty paired schemas suffice for [index equivalence](../schema/catalog-analysis.md), constraint state and identity. Add rows only to address plan choice.
- **Counters** · Compare committed, explicitly rolled-back and rejected operations under one [statement shape](../statistics/statement-counters.md). Wait for statistics to settle outside a cached snapshot.
- **Mechanism** · Separate [leaf scatter](../internals/btree-locality.md) from page splits, or [same-page placement](../internals/heap-only-updates.md) from HOT eligibility. Verify the positive control first.
- **Concurrency** · Use coordinated sessions for [queueing and lock lifetime](../investigations/transactions.md). Confirm overlap independently. A missed transient may mean insufficient sampling.
- **Performance** · Predeclare success and stop limits. Fix offered load, alternate order, repeat and report spread. Separately test saturation throughput and protected read latency. Measure observer CPU, memory, poll cost, bytes and missed ticks alongside client outcomes.
- **Topology** · A primary-only fixture cannot prove standby cancellation, subscription apply or operator failover behavior. Use a disposable pair or cluster, or leave the verdict open.

**Recording a correction.** Freeze the prediction, control outcomes, units and scope in a dated result. Link the original claim, any replacement, affected checks and a regression. If a control fails, keep the run inconclusive. Never upgrade an illustrative threshold, reference output or replay into a live database result.
