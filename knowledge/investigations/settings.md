---
topic: Settings and budgets
ids: [G01, G02, G03, G04, G05, G06]
basis: literature-and-inference
local_trials: none
---

# Settings and budgets

[All investigations](../checks.md) · [Source register](../sources.md) · [Test record](../experiments/README.md)

[Tuning assumptions](../configuration/pgtune.md) · [Planning context for G IDs](../../docs/static-review.md)

Use the cited version for each mechanism. Interpretations are conditional. All comparisons below are proposed lab work or synthetic replay. See [coverage and scope](../statistics/intervals.md) before comparing counters.

## G01

### Buffer and cache assumptions

**Look for** · shared_buffers, effective_cache_size, pg_settings

Compare explicitly assigned memory with shared buffers. The planner cache estimate represents expected caching opportunities and allocates no RAM itself.

**Alternative or limit.** Summing both as allocations double counts overlapping concepts. Shared hosts and competing databases change the budget.

**Discriminating test.** Verify setting units and origin. Compare warmed plans and reads with one assumption varied. A disagreement with a percentage alone proves no harm.

**Evidence** · [R167 PG 18 · runtime config resource · guc shared buffers](https://www.postgresql.org/docs/18/runtime-config-resource.html#GUC-SHARED-BUFFERS) · [R122 PG 18 · runtime config query · guc effective cache size](https://www.postgresql.org/docs/18/runtime-config-query.html#GUC-EFFECTIVE-CACHE-SIZE) · [R081 PG 18 · view pg settings](https://www.postgresql.org/docs/18/view-pg-settings.html)

**Related** · [C02 Working set under memory pressure](resources.md#c02) · [G02 Concurrent memory exposure](settings.md#g02)

## G02

### Concurrent memory exposure

**Look for** · work_mem, hash_mem_multiplier, maintenance_work_mem

Concurrent private sort and hash operations multiply exposure. Add independent maintenance and backend demand separately, with explicit headroom.

**Alternative or limit.** Idle connection slots consume no active sort budget. Parallel shared operations can invalidate simple multiplication. A formula is a scenario.

**Discriminating test.** Keep slots fixed and vary active clients. Confirm plan overlap, spill traffic and actual peak memory. Compare with the pinned PGTune arithmetic separately.

**Evidence** · [R066 PG 18 · runtime config resource · guc work mem](https://www.postgresql.org/docs/18/runtime-config-resource.html#GUC-WORK-MEM) · [R160 PGTune selectors](https://github.com/le0pard/pgtune/blob/d4da85826f0155548b36359e188e541d2ecd23c8/src/features/configuration/configurationSelectors.js)

**Related** · [C01 Sort or hash spills](resources.md#c01) · [G03 Connection headroom](settings.md#g03)

## G03

### Connection headroom

**Look for** · max_connections, reserved_connections, pooling

Compare summed simultaneous backend demand with ordinary slots after both privileged reservations, including other database traffic.

**Alternative or limit.** Frontend sessions may greatly exceed backend demand. Pool maxima need not coincide. Role and database limits can bind earlier.

**Discriminating test.** Model simultaneous bursts across replicas and reserved access. Confirm actual pool settings and queue timing before considering capacity changes.

**Evidence** · [R170 PG 18 · runtime config connection · guc reserved connections](https://www.postgresql.org/docs/18/runtime-config-connection.html#GUC-RESERVED-CONNECTIONS) · [R143 PgBouncer pool statistics](https://www.pgbouncer.org/usage.html#show-pools)

**Related** · [T01 Requests wait in a connection pool](transactions.md#t01) · [G02 Concurrent memory exposure](settings.md#g02)

## G04

### Unreachable worker settings

**Look for** · max_parallel_workers_per_gather, autovacuum_worker_slots

A per-command worker request can exceed the available parallel or background pool. Autovacuum has distinct worker slots on supporting servers.

**Alternative or limit.** Upper bounds do not guarantee runtime grants. CPU quotas have no direct one-worker-per-core interpretation.

**Discriminating test.** Compare planned and launched workers at low and high demand. Test a known unreachable ceiling separately from a saturated pool.

**Evidence** · [R171 PG 18 · runtime config resource · guc max parallel workers](https://www.postgresql.org/docs/18/runtime-config-resource.html#GUC-MAX-PARALLEL-WORKERS) · [R172 PG 18 · runtime config vacuum · guc autovacuum worker slots](https://www.postgresql.org/docs/18/runtime-config-vacuum.html#GUC-AUTOVACUUM-WORKER-SLOTS)

**Related** · [C03 CPU quota pressure](resources.md#c03) · [O07 Vacuum repeatedly visits indexes](operations.md#o07)

## G05

### Storage profile assumptions

**Look for** · random_page_cost, effective_io_concurrency, storage profile

Cost assumptions can influence plan choice. Map each relevant tablespace and compare service limits and caching before using a device-class estimate.

**Alternative or limit.** A PVC name cannot reveal latency. Network storage, throttling and shared service demand change effective costs.

**Discriminating test.** At fixed data and workload compare plans under controlled assumptions. Validate actual buffers and latency across hot and cold scenarios separately.

**Evidence** · [R160 PGTune selectors](https://github.com/le0pard/pgtune/blob/d4da85826f0155548b36359e188e541d2ecd23c8/src/features/configuration/configurationSelectors.js) · [R093 PG 18 · runtime config resource](https://www.postgresql.org/docs/18/runtime-config-resource.html) · [R122 PG 18 · runtime config query · guc effective cache size](https://www.postgresql.org/docs/18/runtime-config-query.html#GUC-EFFECTIVE-CACHE-SIZE)

**Related** · [C02 Working set under memory pressure](resources.md#c02) · [D02 Repeated broad scans](indexes.md#d02)

## G06

### WAL and checkpoint headroom

**Look for** · max_wal_size, checkpoint_timeout, WAL budget

Compare WAL policy and retention with mapped volume capacity and current headroom. The checkpoint target is soft.

**Alternative or limit.** Existing WAL already occupies space. Slots and archive failure can retain much more. A larger target can increase crash recovery work.

**Discriminating test.** Replay bounded rate and retention scenarios with measured space, then test checkpoint cadence and recovery objectives separately in a lab.

**Evidence** · [R168 PG 18 · runtime config wal · guc max wal size](https://www.postgresql.org/docs/18/runtime-config-wal.html#GUC-MAX-WAL-SIZE) · [R108 PG 18 · wal configuration](https://www.postgresql.org/docs/18/wal-configuration.html)

**Related** · [O03 Replication slot retains old WAL](operations.md#o03) · [O05 Repeated archive failures](operations.md#o05) · [P06 Checkpoint page-image bursts](oltp.md#p06)
