# First connection and selective setup

[Plan](README.md) · [Wizard](experience.md) · [Deployment](architecture.md)

Start with built-in statistics. Recommend one extension, `pg_stat_statements`, when the user wants query rankings. Make every additional change optional and explain the diagnostic question it answers. The [`pg_statistic` catalog](https://www.postgresql.org/docs/18/catalog-pg-statistic.html) contains planner data that can expose column values. PGTB has no reason to read it for this profile.

## What the operator sees

1. **Connect.** Use a named profile or prompt for host, port, database, user, CA and a masked password or client certificate. Show the resolved endpoint, database, role, server version, recovery state and TLS verification before offering changes. Verify the certificate chain and hostname by default, equivalent to [PostgreSQL's verify-full behavior](https://www.postgresql.org/docs/18/libpq-ssl.html). Keep secrets out of arguments, saved profiles, errors and reports. Accept mounted secret files in Kubernetes.
2. **Inspect.** `pgtb doctor` runs the same read-only checks as `collect` and `tui`. A successful connection with limited visibility is useful. Show each capability, its evidence, what is missing and who can enable it. Headless collection never prompts, installs or requests admin credentials. Allow an explicit policy to require a capability before starting.
3. **Choose.** In the TUI, continue immediately, review setup, or recheck after an external change. Give `pgtb setup` the same selection and preview as the TUI. A user can select any subset, including none. Separate executable actions from administrator requests.
4. **Observe.** After rechecking, review duration, sampling intervals, output, retention and SQL visibility. Start only on confirmation in the wizard. Persist the capability summary with each run and surface any change during collection. [0 · Admin](admin.md) reopens inventory and setup at any time. F2 opens its collection editor. Starting a usable adapter does not require repeating setup. Stopping it leaves PostgreSQL unchanged.

Illustrative preflight for a self-managed primary where the statement library is already loaded.

| Selection | Observed state | Effect on this run | Next action |
|---|---|---|---|
| Ready | Built-in counters readable | Database, table and index activity available | Continue |
| Ready | Other users' statistics visible | Workload can include application roles | Keep statement text off |
| [ ] Recommended | `pg_stat_statements` available, absent in `shop` | No completed-query ranking yet | Preview installation in `shop` |
| [ ] Optional | `track_io_timing` off | Read counts available, time unmeasured | Request DBA review |
| [ ] Optional | `track_wal_io_timing` off | WAL volume available, time unmeasured | Request DBA review |
| [ ] Optional | Execution CPU source missing | Rank by elapsed time, no per-query CPU | Check availability of a compatible pg_stat_kcache build |
| External | Database pod metrics unlinked | SQL pressure signals only, sizing unavailable | Map an existing metrics feed or import a file |
| Local | No workload labels or plans | No verified query-to-index linkage | Add an alias, operation group or reviewed plan |

Selecting just the recommended extension row should preview **one database change, no server restart** in this example. If the library is absent from startup configuration, replace the install action with a server prerequisite. Do not promise immediate rankings. A first baseline and observable activity are still needed.

**Inventory scope.** The short preflight prioritizes useful capabilities. Admin lists all installed extensions, even unsupported ones, and can also show available packages and relevant native statistics. Match each provider to zero or more PGTB sources. Show requested and actual polling separately. A database-side installation and an enabled source are independent decisions.

## How to reach each verdict

Record independent facts for **available version**, **installed version and schema**, **runtime configuration**, **read access** and **observed coverage**. Derive a status such as ready, partial, missing, disabled, restart pending, denied, unsupported or unknown. Preserve the reason. A timeout is unknown, and an empty result alone does not mean disabled.

| Check | Evidence and consequence |
|---|---|
| Server and role | Probe `server_version_num`, current database and role, recovery and read-only state. Start with PostgreSQL 18 and test [majors 16–19](https://www.postgresql.org/support/versioning/). Inspect actual columns and function signatures, since an installed extension can lag the server. |
| Native counters | Check [tracking settings](https://www.postgresql.org/docs/18/runtime-config-statistics.html) and bounded reads from the [statistics views](https://www.postgresql.org/docs/18/monitoring-stats.html). If `track_counts` is disabled, suppress affected scan and usage advice. Keep size inventory. If `track_activities` or permissions limit visibility, mark live activity partial. Test `pg_stat_io` separately. |
| SQL objects | Compare [available versions](https://www.postgresql.org/docs/current/view-pg-available-extension-versions.html) with [installed extensions](https://www.postgresql.org/docs/current/catalog-pg-extension.html). Check dependencies, required schema, privileges and object membership. Use schema-qualified objects in a trusted search path. A listed package does not prove a usable library. |
| Statement tracking | Inspect `shared_preload_libraries`, `compute_query_id`, `pg_stat_statements.track`, `track_utility`, `max` and reset/eviction information. Require an effective query ID provider, typically `auto` or `on` with the library loaded. Try the [statement function with text disabled](https://www.postgresql.org/docs/19/pgstatstatements.html) and filter to the target database. Tracking spans databases on the instance, while SQL objects are installed per database. Show nested tracking separately when enabled. |
| Optional timing | Check data and WAL timing independently. Keep counts when timings are absent. [Clock reads can add overhead](https://www.postgresql.org/docs/18/runtime-config-statistics.html). Suggest a timing benchmark before enabling. Leave [planning timing](https://www.postgresql.org/docs/19/pgstatstatements.html) off by default because concurrent planning can contend. |
| Optional statement CPU | Inspect the [pg_stat_kcache](https://github.com/powa-team/pg_stat_kcache) version, function columns, tracking scope, visibility and units. Require statement identity alignment. Missing or incompatible versions leave execution CPU unavailable. Treat installation as an operator action because of preload and restart. |
| Resource context | Check visibility of memory, parallelism and connection settings. Separately report [infrastructure coverage](resources.md), container identity, scrape age and retention. External sources require explicit configuration. A database login alone cannot assess available RAM. |

Use separate short read-only probes with timeouts so one denied source does not abort discovery. Read only allowlisted [settings and restart flags](https://www.postgresql.org/docs/current/view-pg-settings.html). Session values can differ from workload settings. Report what the collector saw, flag conflicting evidence, and recheck after reconnects or configuration changes. Start affected series from a new baseline.

**Statement troubleshooting order**

1. If both SQL objects and package metadata are absent, ask the owner to check the server package or container image. For a managed service, check its extension allowlist.
2. If the library is missing at runtime, have the owner add it to `shared_preload_libraries` without removing existing entries, then schedule a restart. A pending change requires verification after restart.
3. If the library is active but SQL objects are absent, offer installation in the target database. If objects already exist but access fails, request only the missing privileges.
4. If tracking is set to `none` or query IDs are missing, investigate workload settings before interpreting stale counters. While waiting, show current activity where visible and make clear that short queries may be missed.

**Access model.** Begin with a dedicated login, database connection rights and access to the required schemas, views and functions. For other users' query IDs and activity, request `pg_read_all_stats` after explaining that it can also expose SQL across the instance. Without it, show only identifiable rows in rankings and label their scope. Never combine hidden IDs as one query. Add `pg_read_all_settings` only if necessary. [`pg_monitor`](https://www.postgresql.org/docs/19/predefined-roles.html) includes both roles and table-scanning privileges. No routine need for application table reads, ownership or superuser rights.

## Who changes what

**Self-managed PostgreSQL.** Initially provide a reviewable plan. In the later apply phase, limit execution to selected, allowlisted database extensions with prerequisites already met. Use a separate, temporary administrative connection to the verified writable target. Show the exact proposed SQL, version, database, schema, owner, required rights and dependency impact. Require explicit confirmation. Check for drift, use a protected schema and trusted packages, and follow [PostgreSQL's extension installation guidance](https://www.postgresql.org/docs/19/sql-createextension.html). No automatic dependency cascades, upgrades, drops, grants, server setting changes or restarts.

Apply one item per transaction. Stop on failure, show completed, failed and pending items, discard admin credentials and recheck as the observer. On an uncertain commit, inspect state before retrying. Never remove an existing extension to undo setup.

**CloudNativePG.** Let the user declare operator ownership. Default unknown ownership to advice only. For the [CNPG 1.31 managed path](https://cloudnative-pg.io/docs/1.31/postgresql_conf/), a parameter such as `pg_stat_statements.track` set to `top` under `Cluster.spec.postgresql.parameters` can trigger preload and extension creation across **all connectable databases**, including templates. Explain restart impact and possible removal when the last triggering setting is removed. For [declarative database extensions](https://cloudnative-pg.io/docs/1.31/declarative_database_management/), verify that `Database.spec.extensions` and managed configuration do not compete. Confirm the operator version and image contents. Give the owner a change summary for review in their deployment repository. PGTB needs no Kubernetes write access.

## Diagnostics with elevated access

The routine capability check can inspect extension metadata and function signatures. It must not read WAL or relation pages as a connectivity test. Display **operator authorization required** for direct split evidence, even when the observer happens to have powerful privileges. Accept a matching external aggregate or, after lab qualification, open the [one-off operator workflow](live-controls.md). Neither path adds recurring privileged work. If unavailable, keep the low-privilege investigation usable.

## Optional diagnostics to revisit

Keep these out of the default install checklist. Expose read-only CPU collection once its adapter passes the version matrix. Other optional integrations need their own review of cost and permissions.

| Candidate | Extra evidence | Cost and fallback |
|---|---|---|
| [pg_wait_sampling](https://github.com/postgrespro/pg_wait_sampling) | More frequent wait profiles | Third-party library, preload, worker and restart. Otherwise use periodic activity samples. |
| [pgstattuple](https://www.postgresql.org/docs/19/pgstattuple.html) | Targeted dead-space inspection or a selected GIN pending-list check (O06) | Verify each function separately. Full relation scans need a different budget from GIN metadata checks. Otherwise use dead-row estimates and growth. |
| [pg_walinspect](https://www.postgresql.org/docs/18/pgwalinspect.html) | Per-index split events, scatter and WAL bytes in a [bounded investigation](btree.md) | Sensitive cluster-wide access and scan cost. Operator aggregate import or a separately confirmed one-off check. No automatic installation or periodic collection. Without it, report index traffic and key-order clues. |
| [pg_buffercache](https://www.postgresql.org/docs/19/pgbuffercache.html) | Current buffer residency | Extra visibility and inspection cost. Otherwise use hit and read counters. |
| [pg_stat_kcache](https://github.com/powa-team/pg_stat_kcache) | Backend CPU and operating-system I/O counters | Depends on statement statistics, preload and restart. Without it, report execution time and PostgreSQL block traffic only. |
| [pg_stat_monitor](https://docs.percona.com/pg-stat-monitor/) | Time buckets and execution histograms | Evaluate as a separate source with its own retention, overhead and privacy review. Otherwise show means and counts. |
| [HypoPG](https://github.com/HypoPG/hypopg) | Would the planner consider a proposed index? | Requires a representative query and a separate planning session. A hypothetical plan gives no measured speedup. Otherwise validate with a real staging index. |
| [auto_explain](https://www.postgresql.org/docs/19/auto-explain.html) | Plans from workload sessions | Logging module with sensitive output and potential timing overhead. Leave plan capture to an explicit DBA workflow. |
