---
topic: Hardware and workload baselines for PostgreSQL settings
postgresql: ["18"]
tags: [pgtune, pg_settings, work_mem, shared_buffers, kubernetes]
---

# How does PGTune arrive at a baseline?

[Research index](../README.md) · [Experiment record](../experiments/README.md)

## Which PGTune?

This note covers the [web calculator](https://pgtune.leopard.in.ua/) maintained in [le0pard/pgtune](https://github.com/le0pard/pgtune), distinct from the older command-line project linked in its README. The JavaScript [calculations](https://github.com/le0pard/pgtune/blob/d4da85826f0155548b36359e188e541d2ecd23c8/src/features/configuration/configurationSelectors.js) and [constants](https://github.com/le0pard/pgtune/blob/d4da85826f0155548b36359e188e541d2ecd23c8/src/features/configuration/constants.js) are public. The [MIT license](https://github.com/le0pard/pgtune/blob/d4da85826f0155548b36359e188e541d2ecd23c8/LICENSE) includes a notice condition for copies or substantial portions. No source was vendored. All repository links below refer to revision `d4da85826f0155548b36359e188e541d2ecd23c8`. The deployed website can move independently.

Its [methodology](https://pgtune.leopard.in.ua/about) presents a starting point for a staging trial. The inputs describe PostgreSQL major, server OS, workload class (web, OLTP, warehouse, desktop or mixed), RAM, CPU count, maximum connections, storage class and total data size relative to RAM. It does not need a connection to a database. Operator knowledge of peak activity, pooling, other databases and container limits still matters.

## TUNE-01 · Reproduce a reference calculation

**Source basis.** The following is a reading of the [selectors](https://github.com/le0pard/pgtune/blob/d4da85826f0155548b36359e188e541d2ecd23c8/src/features/configuration/configurationSelectors.js) for Linux and PostgreSQL 18. It documents the upstream assumptions for comparison. These percentages and divisors are choices made by the calculator.

| Input or output | What the reference does | Where judgment matters |
| --- | --- | --- |
| RAM | Takes one quarter for shared buffers and three quarters for the planner cache estimate in server profiles. Desktop uses one sixteenth and one quarter respectively. | The two values overlap conceptually. Adding them together as allocated memory would double count. |
| Maintenance | Starts at one sixteenth of RAM, one eighth for warehouse, with an 8 GiB cap in this case. Separately suggests 1 GiB for autovacuum work memory when maintenance memory exceeds 1 GiB. | Actual worker counts and concurrent maintenance change exposure. |
| Parallel workers | With at least four CPUs, sizes the parallel pool from CPU count up to 1,024. For OLTP it suggests half that pool rounded up, capped at four per Gather. Below four CPUs or when omitted, it leaves parallel settings out and uses eight workers for its memory arithmetic. | A missing suggestion can still affect another calculation. CPU quota and simultaneous foreground demand matter. |
| Connections | An explicit count wins. Otherwise profile targets are 200 for web, 300 for OLTP and 100 for the others. The memory adjustment budgets three 4 MiB operations per connection or parallel worker, flooring the resulting connection count at 100. | A small server can fall below that budget. A connection slot can also be idle. |
| Operation memory | Divide RAM remaining after shared buffers by three times the sum of modeled connections and parallel workers. For web and OLTP use that base. Warehouse and mixed halve it, desktop divides by six. Small and large data classes adjust by factors of 1.3 and 0.9. The middle class leaves it unchanged. The selector rounds down to whole MiB and enforces a 4 MiB floor, returning that floor immediately for a smaller base. | Three operations is a modeling assumption. Multiple simultaneous hashes, parallel plans and other memory consumers can change the result materially. |
| I/O and WAL | Device class drives I/O concurrency. Data size, workload and device class influence random page cost. The OLTP profile uses 2 and 8 GiB as its WAL size settings. | Shared volumes, provisioned limits, recovery objectives and free space may dominate. |
| Version and platform | Includes conditional advice for JIT, WAL compression, I/O method and autovacuum. The desktop branch also changes replication-related settings. | Check build, kernel, container policy and replication requirements independently. |

**Worked reference, no database benchmark.** The upstream [PG18 Linux web snapshot](https://github.com/le0pard/pgtune/blob/d4da85826f0155548b36359e188e541d2ecd23c8/src/features/configuration/__tests__/__snapshots__/configurations/pg18-linux-web-16gb-8cpu-ssd.conf) uses 16 GiB RAM, eight CPUs, SSD, the middle data-size band and 200 inferred connections. It gives 4 GiB shared buffers, 12 GiB estimated cache and 19 MiB operation memory. The last figure follows from 12,288 MiB divided by 624 and rounded down.

Change only the workload to OLTP, leaving connections unspecified. The resulting 300 modeled slots give **13 MiB** from 12,288 divided by 924. Supply 200 slots explicitly and the memory figure returns to **19 MiB**. This apparent difference between read-heavy and write-heavy profiles comes from the connection assumption. Other settings can still differ. The extra scenarios are hand calculations, pending comparison to the pinned implementation.

**Reproduction and falsifier.** Use the [upstream tests](https://github.com/le0pard/pgtune/blob/d4da85826f0155548b36359e188e541d2ecd23c8/src/features/configuration/__tests__/configurationSelectors.test.js) and reference outputs in an isolated calculator test. Compare values, units, omitted keys and warnings. Include [small memory](https://github.com/le0pard/pgtune/blob/d4da85826f0155548b36359e188e541d2ecd23c8/src/features/configuration/__tests__/__snapshots__/configurations/pg18-linux-mixed-512mb-2cpu-hdd.conf), explicit connections, missing CPU, the three-to-four CPU boundary and all three data-size bands. A discrepancy at the pinned revision challenges this interpretation or the reproduction. A changed upstream revision is a separate comparison. Exact agreement establishes arithmetic only.

## TUNE-02 · Same settings, different exposure

**Source basis.** PostgreSQL describes [25% as a starting point for a dedicated server of at least 1 GB](https://www.postgresql.org/docs/18/runtime-config-resource.html#GUC-SHARED-BUFFERS). [Effective cache size](https://www.postgresql.org/docs/18/runtime-config-query.html#GUC-EFFECTIVE-CACHE-SIZE) influences planning. [Operation budgets](https://www.postgresql.org/docs/18/runtime-config-resource.html#GUC-WORK-MEM) can multiply across operators, workers and sessions. Hashes can use an additional multiplier. [Maximum WAL size](https://www.postgresql.org/docs/18/runtime-config-wal.html#GUC-MAX-WAL-SIZE) is a soft checkpoint target.

**Hypothesis.** With identical connection limits and input data, changing concurrent active sorts can change peak memory demand even though the calculator inputs stay fixed. A single calculator match cannot establish safety or speed.

**Discriminating trial.** In the [bounded lab](../../docs/validation.md), compare one and four synchronized active clients with the same small per-operation limit, identical plan shape and a fixed open pool. Keep the remaining clients idle. Verify overlap and sort behavior independently in the fixture. Repeat in alternating order and record peak container memory against an idle baseline, temp traffic, completed work and latency. Define noise tolerance from repeated controls before testing. A repeatable absence of the predicted increase outside that tolerance challenges the expected effect for this workload. No overlap, different plans or inadequate sample resolution leave it inconclusive. Keep the 16 GiB example purely arithmetic.

## Which settings and resources are actually known?

- [pg_settings](https://www.postgresql.org/docs/18/view-pg-settings.html) describes effective values in the querying session, units, origins, change contexts and pending restarts. A reset value can differ from a compiled default. [Role and database defaults](https://www.postgresql.org/docs/18/catalog-pg-db-role-setting.html) and application session overrides can change the picture. A pending flag alone does not give the new value.
- [Kubernetes resource requests and limits](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) have different purposes. Prefer a verified budget for the actual PostgreSQL container. A separate observer's memory or the node total can be very misleading. [CloudNativePG configuration](https://cloudnative-pg.io/docs/1.26/postgresql_conf/) illustrates how fixed parameters override user settings. Verify the deployed operator version.
- [Reserved connection slots](https://www.postgresql.org/docs/18/runtime-config-connection.html#GUC-RESERVED-CONNECTIONS), [parallel worker ceilings](https://www.postgresql.org/docs/18/runtime-config-resource.html#GUC-MAX-PARALLEL-WORKERS) and [autovacuum worker slots](https://www.postgresql.org/docs/18/runtime-config-vacuum.html#GUC-AUTOVACUUM-WORKER-SLOTS) give cross-checks even without workload data.

**Local results.** Source inspection and arithmetic only. Neither upstream software nor a database workload was run.
