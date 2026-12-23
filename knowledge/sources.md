# Source register

[Research index](README.md) · [Maintenance](maintenance.md) · [Import log](log.md)

Stable R numbers identify individual link targets, including version and fragment. Search by page name, URL or citation ID. The last column preserves where a link entered the collection. Open the source itself before relying on a version detail. An origin can be a planning document with examples and proposals. Registration alone implies neither revalidation nor a passing test.

The initial import retains external references in place. Upstream manuals, stable branches and “current” pages can change. A commit URL fixes the revision. Save the actual build, retrieval date and relevant section when a decision depends on it. Prefer publisher documentation for behavior, upstream code for internals and a dated local record for a workload claim.

## Statistics and compatibility

| ID | Source | First import locations |
| --- | --- | --- |
| R001 | [PG 16 · monitoring stats · pg_stat_io view](https://www.postgresql.org/docs/16/monitoring-stats.html#MONITORING-PG-STAT-IO-VIEW) | [docs/README](../docs/README.md) |
| R002 | [PostgreSQL support policy](https://www.postgresql.org/support/versioning/) | [docs/README](../docs/README.md) · [docs/capabilities](../docs/capabilities.md) |
| R003 | [PG 18 · pgstatstatements](https://www.postgresql.org/docs/18/pgstatstatements.html) | [docs/README](../docs/README.md) · [docs/diagnostics](../docs/diagnostics.md) · [docs/experience](../docs/experience.md) · [docs/live-controls](../docs/live-controls.md) · [docs/measurement](../docs/measurement.md) · [docs/query-patterns](../docs/query-patterns.md) · [knowledge/statistics/statement-counters](../knowledge/statistics/statement-counters.md) |
| R029 | [PG 19 · monitoring stats](https://www.postgresql.org/docs/19/monitoring-stats.html) | [docs/btree](../docs/btree.md) · [docs/measurement](../docs/measurement.md) · [docs/operations-patterns](../docs/operations-patterns.md) · [docs/patterns](../docs/patterns.md) |
| R045 | [PG 18 · runtime config statistics](https://www.postgresql.org/docs/18/runtime-config-statistics.html) | [docs/capabilities](../docs/capabilities.md) · [docs/live-controls](../docs/live-controls.md) |
| R046 | [PG 18 · monitoring stats](https://www.postgresql.org/docs/18/monitoring-stats.html) | [docs/capabilities](../docs/capabilities.md) · [docs/measurement](../docs/measurement.md) · [docs/operations-patterns](../docs/operations-patterns.md) · [docs/patterns](../docs/patterns.md) · [docs/resources](../docs/resources.md) · [docs/transaction-patterns](../docs/transaction-patterns.md) · [knowledge/internals/heap-only-updates](../knowledge/internals/heap-only-updates.md) |
| R049 | [PG 19 · pgstatstatements](https://www.postgresql.org/docs/19/pgstatstatements.html) | [docs/capabilities](../docs/capabilities.md) · [docs/diagnostics](../docs/diagnostics.md) · [docs/measurement](../docs/measurement.md) · [docs/patterns](../docs/patterns.md) |
| R061 | [PG 18 · monitoring stats · pg_stat_all indexes view](https://www.postgresql.org/docs/18/monitoring-stats.html#MONITORING-PG-STAT-ALL-INDEXES-VIEW) | [docs/diagnostics](../docs/diagnostics.md) |
| R062 | [PG 19 · monitoring stats · pg_stat_all indexes view](https://www.postgresql.org/docs/19/monitoring-stats.html#MONITORING-PG-STAT-ALL-INDEXES-VIEW) | [docs/diagnostics](../docs/diagnostics.md) |
| R085 | [PG 18 · monitoring stats · pg_stat_activity view](https://www.postgresql.org/docs/18/monitoring-stats.html#MONITORING-PG-STAT-ACTIVITY-VIEW) | [docs/measurement](../docs/measurement.md) |
| R086 | [PG 18 · monitoring stats · pg_stat_io view](https://www.postgresql.org/docs/18/monitoring-stats.html#MONITORING-PG-STAT-IO-VIEW) | [docs/measurement](../docs/measurement.md) |
| R087 | [PG 16 · monitoring stats](https://www.postgresql.org/docs/16/monitoring-stats.html) | [docs/measurement](../docs/measurement.md) · [docs/patterns](../docs/patterns.md) |
| R088 | [PG 16 · pgstatstatements](https://www.postgresql.org/docs/16/pgstatstatements.html) | [docs/measurement](../docs/measurement.md) |
| R089 | [PG 17 · monitoring stats](https://www.postgresql.org/docs/17/monitoring-stats.html) | [docs/measurement](../docs/measurement.md) · [docs/patterns](../docs/patterns.md) |
| R090 | [PG 17 · pgstatstatements](https://www.postgresql.org/docs/17/pgstatstatements.html) | [docs/measurement](../docs/measurement.md) |

## Access, providers and configuration

| ID | Source | First import locations |
| --- | --- | --- |
| R012 | [PG 18 · runtime config client](https://www.postgresql.org/docs/18/runtime-config-client.html) | [docs/architecture](../docs/architecture.md) |
| R043 | [PG 18 · catalog pg statistic](https://www.postgresql.org/docs/18/catalog-pg-statistic.html) | [docs/capabilities](../docs/capabilities.md) |
| R044 | [PG 18 · libpq ssl](https://www.postgresql.org/docs/18/libpq-ssl.html) | [docs/capabilities](../docs/capabilities.md) |
| R047 | [PG current · view pg available extension versions](https://www.postgresql.org/docs/current/view-pg-available-extension-versions.html) | [docs/capabilities](../docs/capabilities.md) |
| R048 | [PG current · catalog pg extension](https://www.postgresql.org/docs/current/catalog-pg-extension.html) | [docs/capabilities](../docs/capabilities.md) |
| R050 | [pg_stat_kcache](https://github.com/powa-team/pg_stat_kcache) | [docs/capabilities](../docs/capabilities.md) · [docs/measurement](../docs/measurement.md) |
| R051 | [PG current · view pg settings](https://www.postgresql.org/docs/current/view-pg-settings.html) | [docs/capabilities](../docs/capabilities.md) |
| R052 | [PG 19 · predefined roles](https://www.postgresql.org/docs/19/predefined-roles.html) | [docs/capabilities](../docs/capabilities.md) |
| R053 | [PG 19 · sql createextension](https://www.postgresql.org/docs/19/sql-createextension.html) | [docs/capabilities](../docs/capabilities.md) |
| R056 | [pg_wait_sampling](https://github.com/postgrespro/pg_wait_sampling) | [docs/capabilities](../docs/capabilities.md) |
| R057 | [PG 19 · pgbuffercache](https://www.postgresql.org/docs/19/pgbuffercache.html) | [docs/capabilities](../docs/capabilities.md) |
| R058 | [Percona pg_stat_monitor](https://docs.percona.com/pg-stat-monitor/) | [docs/capabilities](../docs/capabilities.md) |
| R059 | [HypoPG](https://github.com/HypoPG/hypopg) | [docs/capabilities](../docs/capabilities.md) · [docs/oltp](../docs/oltp.md) |
| R060 | [PG 19 · auto explain](https://www.postgresql.org/docs/19/auto-explain.html) | [docs/capabilities](../docs/capabilities.md) |
| R081 | [PG 18 · view pg settings](https://www.postgresql.org/docs/18/view-pg-settings.html) | [docs/live-controls](../docs/live-controls.md) · [docs/static-review](../docs/static-review.md) · [knowledge/configuration/pgtune](../knowledge/configuration/pgtune.md) |
| R126 | [PG 18 · pgbuffercache](https://www.postgresql.org/docs/18/pgbuffercache.html) | [docs/resources](../docs/resources.md) |
| R169 | [PG 18 · catalog pg db role setting](https://www.postgresql.org/docs/18/catalog-pg-db-role-setting.html) | [knowledge/configuration/pgtune](../knowledge/configuration/pgtune.md) |
| R170 | [PG 18 · runtime config connection · guc reserved connections](https://www.postgresql.org/docs/18/runtime-config-connection.html#GUC-RESERVED-CONNECTIONS) | [knowledge/configuration/pgtune](../knowledge/configuration/pgtune.md) |
| R171 | [PG 18 · runtime config resource · guc max parallel workers](https://www.postgresql.org/docs/18/runtime-config-resource.html#GUC-MAX-PARALLEL-WORKERS) | [knowledge/configuration/pgtune](../knowledge/configuration/pgtune.md) |
| R172 | [PG 18 · runtime config vacuum · guc autovacuum worker slots](https://www.postgresql.org/docs/18/runtime-config-vacuum.html#GUC-AUTOVACUUM-WORKER-SLOTS) | [knowledge/configuration/pgtune](../knowledge/configuration/pgtune.md) |

## Storage internals and WAL

| ID | Source | First import locations |
| --- | --- | --- |
| R028 | [PG 18 · btree](https://www.postgresql.org/docs/18/btree.html) | [docs/btree](../docs/btree.md) |
| R030 | [PG 18 · functions uuid](https://www.postgresql.org/docs/18/functions-uuid.html) | [docs/btree](../docs/btree.md) · [docs/oltp](../docs/oltp.md) · [knowledge/internals/btree-locality](../knowledge/internals/btree-locality.md) |
| R031 | [PG 16 · pgwalinspect](https://www.postgresql.org/docs/16/pgwalinspect.html) | [docs/btree](../docs/btree.md) |
| R032 | [PG 17 · pgwalinspect](https://www.postgresql.org/docs/17/pgwalinspect.html) | [docs/btree](../docs/btree.md) |
| R033 | [PG 18 · pgwalinspect](https://www.postgresql.org/docs/18/pgwalinspect.html) | [docs/btree](../docs/btree.md) · [docs/capabilities](../docs/capabilities.md) · [docs/live-controls](../docs/live-controls.md) · [knowledge/internals/btree-locality](../knowledge/internals/btree-locality.md) |
| R034 | [PG 19 · pgwalinspect](https://www.postgresql.org/docs/19/pgwalinspect.html) | [docs/btree](../docs/btree.md) |
| R035 | [PG 18 · catalog pg class](https://www.postgresql.org/docs/18/catalog-pg-class.html) | [docs/btree](../docs/btree.md) · [docs/diagnostics](../docs/diagnostics.md) · [knowledge/schema/catalog-analysis](../knowledge/schema/catalog-analysis.md) |
| R036 | [PG 18 · functions admin](https://www.postgresql.org/docs/18/functions-admin.html) | [docs/btree](../docs/btree.md) |
| R037 | [pg_walinspect implementation](https://doxygen.postgresql.org/pg__walinspect_8c_source.html) | [docs/btree](../docs/btree.md) |
| R038 | [PG16 B-tree WAL layout](https://raw.githubusercontent.com/postgres/postgres/REL_16_STABLE/src/include/access/nbtxlog.h) | [docs/btree](../docs/btree.md) |
| R039 | [PG18 B-tree WAL layout](https://raw.githubusercontent.com/postgres/postgres/REL_18_STABLE/src/include/access/nbtxlog.h) | [docs/btree](../docs/btree.md) · [knowledge/internals/btree-locality](../knowledge/internals/btree-locality.md) |
| R040 | [PG18 B-tree WAL descriptions](https://raw.githubusercontent.com/postgres/postgres/REL_18_STABLE/src/backend/access/rmgrdesc/nbtdesc.c) | [docs/btree](../docs/btree.md) |
| R041 | [PG 18 · pgwaldump](https://www.postgresql.org/docs/18/pgwaldump.html) | [docs/btree](../docs/btree.md) · [knowledge/internals/btree-locality](../knowledge/internals/btree-locality.md) |
| R042 | [PG 19 · pgstattuple](https://www.postgresql.org/docs/19/pgstattuple.html) | [docs/btree](../docs/btree.md) · [docs/capabilities](../docs/capabilities.md) |
| R064 | [PG 18 · catalog pg database](https://www.postgresql.org/docs/18/catalog-pg-database.html) | [docs/diagnostics](../docs/diagnostics.md) |
| R065 | [PG 18 · functions admin · functions admin dbsize](https://www.postgresql.org/docs/18/functions-admin.html#FUNCTIONS-ADMIN-DBSIZE) | [docs/diagnostics](../docs/diagnostics.md) · [docs/measurement](../docs/measurement.md) |
| R092 | [PG 18 · sql createindex · sql createindex storage parameters](https://www.postgresql.org/docs/18/sql-createindex.html#SQL-CREATEINDEX-STORAGE-PARAMETERS) | [docs/oltp](../docs/oltp.md) |
| R094 | [PG 18 · pgstattuple](https://www.postgresql.org/docs/18/pgstattuple.html) | [docs/oltp](../docs/oltp.md) · [docs/operations-patterns](../docs/operations-patterns.md) |
| R107 | [PG 18 · runtime config wal](https://www.postgresql.org/docs/18/runtime-config-wal.html) | [docs/patterns](../docs/patterns.md) |
| R108 | [PG 18 · wal configuration](https://www.postgresql.org/docs/18/wal-configuration.html) | [docs/patterns](../docs/patterns.md) |
| R173 | [PG 18 · sql createindex](https://www.postgresql.org/docs/18/sql-createindex.html) | [knowledge/internals/btree-locality](../knowledge/internals/btree-locality.md) · [knowledge/internals/heap-only-updates](../knowledge/internals/heap-only-updates.md) |
| R174 | [PG 18 · ddl system columns](https://www.postgresql.org/docs/18/ddl-system-columns.html) | [knowledge/internals/heap-only-updates](../knowledge/internals/heap-only-updates.md) |

## Schema, maintenance and integrity

| ID | Source | First import locations |
| --- | --- | --- |
| R063 | [PG 18 · ddl partitioning](https://www.postgresql.org/docs/18/ddl-partitioning.html) | [docs/diagnostics](../docs/diagnostics.md) · [docs/query-patterns](../docs/query-patterns.md) · [knowledge/schema/catalog-analysis](../knowledge/schema/catalog-analysis.md) |
| R068 | [PG 18 · storage hot](https://www.postgresql.org/docs/18/storage-hot.html) | [docs/diagnostics](../docs/diagnostics.md) · [docs/oltp](../docs/oltp.md) · [docs/patterns](../docs/patterns.md) · [knowledge/internals/heap-only-updates](../knowledge/internals/heap-only-updates.md) |
| R069 | [PG 18 · ddl constraints · ddl constraints fk](https://www.postgresql.org/docs/18/ddl-constraints.html#DDL-CONSTRAINTS-FK) | [docs/diagnostics](../docs/diagnostics.md) · [docs/patterns](../docs/patterns.md) · [knowledge/schema/catalog-analysis](../knowledge/schema/catalog-analysis.md) |
| R070 | [PG 18 · catalog pg index](https://www.postgresql.org/docs/18/catalog-pg-index.html) | [docs/diagnostics](../docs/diagnostics.md) · [knowledge/schema/catalog-analysis](../knowledge/schema/catalog-analysis.md) |
| R071 | [PG 18 · catalog pg constraint](https://www.postgresql.org/docs/18/catalog-pg-constraint.html) | [docs/diagnostics](../docs/diagnostics.md) · [docs/patterns](../docs/patterns.md) · [knowledge/schema/catalog-analysis](../knowledge/schema/catalog-analysis.md) |
| R072 | [PG 18 · progress reporting · create index progress reporting](https://www.postgresql.org/docs/18/progress-reporting.html#CREATE-INDEX-PROGRESS-REPORTING) | [docs/diagnostics](../docs/diagnostics.md) |
| R096 | [PG 18 · view pg replication slots](https://www.postgresql.org/docs/18/view-pg-replication-slots.html) | [docs/operations-patterns](../docs/operations-patterns.md) · [docs/patterns](../docs/patterns.md) |
| R097 | [PG 18 · hot standby](https://www.postgresql.org/docs/18/hot-standby.html) | [docs/operations-patterns](../docs/operations-patterns.md) |
| R098 | [PG 18 · continuous archiving](https://www.postgresql.org/docs/18/continuous-archiving.html) | [docs/operations-patterns](../docs/operations-patterns.md) |
| R099 | [PG 18 · gin](https://www.postgresql.org/docs/18/gin.html) | [docs/operations-patterns](../docs/operations-patterns.md) |
| R100 | [PG 18 · progress reporting](https://www.postgresql.org/docs/18/progress-reporting.html) | [docs/operations-patterns](../docs/operations-patterns.md) |
| R101 | [PG 16 · progress reporting](https://www.postgresql.org/docs/16/progress-reporting.html) | [docs/operations-patterns](../docs/operations-patterns.md) |
| R102 | [PG 18 · routine vacuuming](https://www.postgresql.org/docs/18/routine-vacuuming.html) | [docs/operations-patterns](../docs/operations-patterns.md) · [docs/patterns](../docs/patterns.md) |
| R103 | [PG 19 · routine vacuuming](https://www.postgresql.org/docs/19/routine-vacuuming.html) | [docs/operations-patterns](../docs/operations-patterns.md) |
| R104 | [PG 18 · logical replication conflicts](https://www.postgresql.org/docs/18/logical-replication-conflicts.html) | [docs/operations-patterns](../docs/operations-patterns.md) |
| R180 | [PG 18 · catalog pg depend](https://www.postgresql.org/docs/18/catalog-pg-depend.html) | [knowledge/schema/catalog-analysis](../knowledge/schema/catalog-analysis.md) |
| R181 | [PG 18 · catalog pg attribute](https://www.postgresql.org/docs/18/catalog-pg-attribute.html) | [knowledge/schema/catalog-analysis](../knowledge/schema/catalog-analysis.md) |
| R182 | [PG 18 · catalog pg inherits](https://www.postgresql.org/docs/18/catalog-pg-inherits.html) | [knowledge/schema/catalog-analysis](../knowledge/schema/catalog-analysis.md) |
| R183 | [PG 18 · sql altertable](https://www.postgresql.org/docs/18/sql-altertable.html) | [knowledge/schema/catalog-analysis](../knowledge/schema/catalog-analysis.md) |
| R184 | [PG 18 · sql createtable · sql createtable storage parameters](https://www.postgresql.org/docs/18/sql-createtable.html#SQL-CREATETABLE-STORAGE-PARAMETERS) | [knowledge/schema/catalog-analysis](../knowledge/schema/catalog-analysis.md) |
| R185 | [PG 18 · logical replication publication](https://www.postgresql.org/docs/18/logical-replication-publication.html) | [knowledge/schema/catalog-analysis](../knowledge/schema/catalog-analysis.md) |
| R186 | [PG 18 · view pg publication tables](https://www.postgresql.org/docs/18/view-pg-publication-tables.html) | [knowledge/schema/catalog-analysis](../knowledge/schema/catalog-analysis.md) |
| R187 | [PG 18 · catalog pg publication](https://www.postgresql.org/docs/18/catalog-pg-publication.html) | [knowledge/schema/catalog-analysis](../knowledge/schema/catalog-analysis.md) |

## Planning and execution

| ID | Source | First import locations |
| --- | --- | --- |
| R067 | [PG 18 · indexes examine](https://www.postgresql.org/docs/18/indexes-examine.html) | [docs/diagnostics](../docs/diagnostics.md) |
| R073 | [PG 18 · sql explain](https://www.postgresql.org/docs/18/sql-explain.html) | [docs/diagnostics](../docs/diagnostics.md) · [docs/oltp](../docs/oltp.md) |
| R091 | [PG 18 · using explain](https://www.postgresql.org/docs/18/using-explain.html) | [docs/oltp](../docs/oltp.md) · [docs/patterns](../docs/patterns.md) · [docs/query-patterns](../docs/query-patterns.md) |
| R095 | [PG 18 · indexes multicolumn](https://www.postgresql.org/docs/18/indexes-multicolumn.html) | [docs/oltp](../docs/oltp.md) · [docs/query-patterns](../docs/query-patterns.md) · [knowledge/schema/catalog-analysis](../knowledge/schema/catalog-analysis.md) |
| R110 | [PG 19 · sql prepare](https://www.postgresql.org/docs/19/sql-prepare.html) | [docs/patterns](../docs/patterns.md) |
| R111 | [PG 18 · view pg prepared statements](https://www.postgresql.org/docs/18/view-pg-prepared-statements.html) | [docs/patterns](../docs/patterns.md) |
| R112 | [PG 18 · indexes index only scans](https://www.postgresql.org/docs/18/indexes-index-only-scans.html) | [docs/patterns](../docs/patterns.md) |
| R113 | [PG 18 · multivariate statistics examples](https://www.postgresql.org/docs/18/multivariate-statistics-examples.html) | [docs/query-patterns](../docs/query-patterns.md) |
| R114 | [PG 18 · indexes ordering](https://www.postgresql.org/docs/18/indexes-ordering.html) | [docs/query-patterns](../docs/query-patterns.md) · [knowledge/schema/catalog-analysis](../knowledge/schema/catalog-analysis.md) |
| R115 | [PG 18 · queries limit](https://www.postgresql.org/docs/18/queries-limit.html) | [docs/query-patterns](../docs/query-patterns.md) |
| R116 | [PG 17 · indexes multicolumn](https://www.postgresql.org/docs/17/indexes-multicolumn.html) | [docs/query-patterns](../docs/query-patterns.md) |
| R117 | [PG 18 · queries with](https://www.postgresql.org/docs/18/queries-with.html) | [docs/query-patterns](../docs/query-patterns.md) |
| R118 | [PG 18 · explicit joins](https://www.postgresql.org/docs/18/explicit-joins.html) | [docs/query-patterns](../docs/query-patterns.md) |
| R119 | [PG 18 · sql select](https://www.postgresql.org/docs/18/sql-select.html) | [docs/query-patterns](../docs/query-patterns.md) |
| R120 | [PG 18 · dml returning](https://www.postgresql.org/docs/18/dml-returning.html) | [docs/query-patterns](../docs/query-patterns.md) |
| R121 | [PG 17 · sql explain](https://www.postgresql.org/docs/17/sql-explain.html) | [docs/query-patterns](../docs/query-patterns.md) |
| R179 | [PG 18 · indexes bitmap scans](https://www.postgresql.org/docs/18/indexes-bitmap-scans.html) | [knowledge/schema/catalog-analysis](../knowledge/schema/catalog-analysis.md) |

## Transactions, clients and concurrency

| ID | Source | First import locations |
| --- | --- | --- |
| R084 | [PG 18 · functions info · functions info session](https://www.postgresql.org/docs/18/functions-info.html#FUNCTIONS-INFO-SESSION) | [docs/measurement](../docs/measurement.md) |
| R105 | [PG 18 · functions info](https://www.postgresql.org/docs/18/functions-info.html) | [docs/patterns](../docs/patterns.md) · [docs/transaction-patterns](../docs/transaction-patterns.md) |
| R106 | [PG 18 · explicit locking](https://www.postgresql.org/docs/18/explicit-locking.html) | [docs/patterns](../docs/patterns.md) |
| R109 | [PG 18 · sql insert](https://www.postgresql.org/docs/18/sql-insert.html) | [docs/patterns](../docs/patterns.md) |
| R143 | [PgBouncer pool statistics](https://www.pgbouncer.org/usage.html#show-pools) | [docs/transaction-patterns](../docs/transaction-patterns.md) |
| R144 | [PG 18 · mvcc serialization failure handling](https://www.postgresql.org/docs/18/mvcc-serialization-failure-handling.html) | [docs/transaction-patterns](../docs/transaction-patterns.md) |
| R145 | [PG 18 · subxacts](https://www.postgresql.org/docs/18/subxacts.html) | [docs/transaction-patterns](../docs/transaction-patterns.md) |
| R146 | [PG 18 · view pg locks](https://www.postgresql.org/docs/18/view-pg-locks.html) | [docs/transaction-patterns](../docs/transaction-patterns.md) |
| R147 | [PG 18 · sql prepare transaction](https://www.postgresql.org/docs/18/sql-prepare-transaction.html) | [docs/transaction-patterns](../docs/transaction-patterns.md) |
| R148 | [PG 18 · explicit locking · advisory locks](https://www.postgresql.org/docs/18/explicit-locking.html#ADVISORY-LOCKS) | [docs/transaction-patterns](../docs/transaction-patterns.md) |
| R149 | [PG 18 · view pg sequences](https://www.postgresql.org/docs/18/view-pg-sequences.html) | [docs/transaction-patterns](../docs/transaction-patterns.md) |
| R150 | [PG 18 · functions sequence](https://www.postgresql.org/docs/18/functions-sequence.html) | [docs/transaction-patterns](../docs/transaction-patterns.md) |
| R151 | [PG 18 · sql notify](https://www.postgresql.org/docs/18/sql-notify.html) | [docs/transaction-patterns](../docs/transaction-patterns.md) |
| R152 | [PG 18 · populate · populate rm xact](https://www.postgresql.org/docs/18/populate.html#POPULATE-RM-XACT) | [docs/transaction-patterns](../docs/transaction-patterns.md) |

## Memory, resources and orchestration

| ID | Source | First import locations |
| --- | --- | --- |
| R020 | [Kubernetes volume access modes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#access-modes) | [docs/architecture](../docs/architecture.md) |
| R021 | [Kubernetes Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/) | [docs/architecture](../docs/architecture.md) |
| R022 | [CNPG 1.31 failure modes](https://cloudnative-pg.io/docs/1.31/failure_modes/) | [docs/architecture](../docs/architecture.md) |
| R023 | [Kubernetes Secret mounts](https://kubernetes.io/docs/concepts/configuration/secret/#using-secrets-as-files-from-a-pod) | [docs/architecture](../docs/architecture.md) |
| R024 | [CNPG role management](https://cloudnative-pg.io/docs/current/declarative_role_management/) | [docs/architecture](../docs/architecture.md) |
| R025 | [Kubernetes health probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/) | [docs/architecture](../docs/architecture.md) |
| R026 | [CNPG 1.31 metrics](https://cloudnative-pg.io/docs/1.31/monitoring/) | [docs/architecture](../docs/architecture.md) |
| R027 | [kubectl exec](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_exec/) | [docs/architecture](../docs/architecture.md) |
| R054 | [CNPG 1.31 PostgreSQL configuration](https://cloudnative-pg.io/docs/1.31/postgresql_conf/) | [docs/capabilities](../docs/capabilities.md) |
| R055 | [CNPG 1.31 database management](https://cloudnative-pg.io/docs/1.31/declarative_database_management/) | [docs/capabilities](../docs/capabilities.md) |
| R066 | [PG 18 · runtime config resource · guc work mem](https://www.postgresql.org/docs/18/runtime-config-resource.html#GUC-WORK-MEM) | [docs/diagnostics](../docs/diagnostics.md) · [docs/resources](../docs/resources.md) · [knowledge/configuration/pgtune](../knowledge/configuration/pgtune.md) |
| R083 | [ConfigMap update behavior](https://kubernetes.io/docs/concepts/configuration/configmap/#mounted-configmaps-are-updated-automatically) | [docs/live-controls](../docs/live-controls.md) |
| R093 | [PG 18 · runtime config resource](https://www.postgresql.org/docs/18/runtime-config-resource.html) | [docs/oltp](../docs/oltp.md) |
| R122 | [PG 18 · runtime config query · guc effective cache size](https://www.postgresql.org/docs/18/runtime-config-query.html#GUC-EFFECTIVE-CACHE-SIZE) | [docs/resources](../docs/resources.md) · [knowledge/configuration/pgtune](../knowledge/configuration/pgtune.md) |
| R123 | [Prometheus range queries](https://prometheus.io/docs/prometheus/latest/querying/api/#range-queries) | [docs/resources](../docs/resources.md) |
| R124 | [Linux cgroup v2](https://www.kernel.org/doc/html/latest/admin-guide/cgroup-v2.html) | [docs/resources](../docs/resources.md) |
| R125 | [Kubernetes resource metrics](https://kubernetes.io/docs/tasks/debug/debug-cluster/resource-metrics-pipeline/#memory) | [docs/resources](../docs/resources.md) |
| R127 | [Kubernetes requests and limits](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) | [docs/resources](../docs/resources.md) · [knowledge/configuration/pgtune](../knowledge/configuration/pgtune.md) |
| R128 | [CNPG 1.31 resource management](https://cloudnative-pg.io/docs/1.31/resource_management/) | [docs/resources](../docs/resources.md) |
| R129 | [CNPG 1.26 PostgreSQL configuration](https://cloudnative-pg.io/docs/1.26/postgresql_conf/) | [docs/static-review](../docs/static-review.md) · [knowledge/configuration/pgtune](../knowledge/configuration/pgtune.md) |
| R167 | [PG 18 · runtime config resource · guc shared buffers](https://www.postgresql.org/docs/18/runtime-config-resource.html#GUC-SHARED-BUFFERS) | [knowledge/configuration/pgtune](../knowledge/configuration/pgtune.md) |
| R168 | [PG 18 · runtime config wal · guc max wal size](https://www.postgresql.org/docs/18/runtime-config-wal.html#GUC-MAX-WAL-SIZE) | [knowledge/configuration/pgtune](../knowledge/configuration/pgtune.md) |

## History and analytical storage

| ID | Source | First import locations |
| --- | --- | --- |
| R013 | [SQLite deployment fit](https://www.sqlite.org/whentouse.html) | [docs/architecture](../docs/architecture.md) |
| R014 | [Apache Parquet overview](https://parquet.apache.org/docs/overview/) | [docs/architecture](../docs/architecture.md) |
| R015 | [SQLite online backup](https://www.sqlite.org/backup.html) | [docs/architecture](../docs/architecture.md) |
| R016 | [SQLite numeric precision](https://www.sqlite.org/floatingpoint.html) | [docs/architecture](../docs/architecture.md) |
| R017 | [SQLite aggregation and overflow](https://www.sqlite.org/lang_aggfunc.html) | [docs/architecture](../docs/architecture.md) |
| R018 | [SQLite auto-vacuum](https://www.sqlite.org/pragma.html#pragma_auto_vacuum) | [docs/architecture](../docs/architecture.md) |
| R019 | [SQLite write-ahead logging](https://www.sqlite.org/wal.html) | [docs/architecture](../docs/architecture.md) · [docs/storage](../docs/storage.md) |
| R130 | [DuckDB concurrency](https://duckdb.org/docs/current/connect/concurrency) | [docs/storage](../docs/storage.md) |
| R131 | [DuckDB Parquet reads](https://duckdb.org/docs/stable/data/parquet/overview) | [docs/storage](../docs/storage.md) |
| R132 | [Iceberg snapshot reliability](https://iceberg.apache.org/docs/latest/reliability/) | [docs/storage](../docs/storage.md) |
| R133 | [DuckDB Iceberg writer](https://duckdb.org/docs/current/core_extensions/iceberg/writing) | [docs/storage](../docs/storage.md) |
| R134 | [Iceberg maintenance](https://iceberg.apache.org/docs/latest/maintenance/) | [docs/storage](../docs/storage.md) |
| R135 | [Rust ArrowWriter](https://docs.rs/parquet/latest/parquet/arrow/arrow_writer/struct.ArrowWriter.html) | [docs/storage](../docs/storage.md) |
| R136 | [DuckDB Rust client](https://duckdb.org/docs/current/clients/rust/overview) | [docs/storage](../docs/storage.md) |
| R137 | [DuckDB S3 access](https://duckdb.org/docs/current/core_extensions/httpfs/s3api) | [docs/storage](../docs/storage.md) |
| R138 | [DuckDB HTTP range reads](https://duckdb.org/docs/lts/core_extensions/httpfs/https) | [docs/storage](../docs/storage.md) |
| R139 | [DuckDB extension installation](https://duckdb.org/docs/stable/extensions/installing_extensions) | [docs/storage](../docs/storage.md) |
| R140 | [DuckDB memory limits](https://duckdb.org/docs/current/guides/performance/oom) | [docs/storage](../docs/storage.md) |
| R141 | [S3 consistency](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html#ConsistencyModel) | [docs/storage](../docs/storage.md) |
| R142 | [S3 conditional writes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html) | [docs/storage](../docs/storage.md) |

## Rust, interfaces and lab

| ID | Source | First import locations |
| --- | --- | --- |
| R004 | [clap](https://docs.rs/clap/latest/clap/) | [docs/architecture](../docs/architecture.md) |
| R005 | [tokio-postgres](https://docs.rs/tokio-postgres/latest/tokio_postgres/) | [docs/architecture](../docs/architecture.md) |
| R006 | [rustls integration](https://docs.rs/tokio-postgres-rustls/latest/tokio_postgres_rustls/) | [docs/architecture](../docs/architecture.md) |
| R007 | [rusqlite](https://docs.rs/rusqlite/latest/rusqlite/) | [docs/architecture](../docs/architecture.md) |
| R008 | [Ratatui](https://docs.rs/ratatui/latest/ratatui/) | [docs/architecture](../docs/architecture.md) |
| R009 | [Tokio watch channel](https://docs.rs/tokio/latest/tokio/sync/watch/index.html) | [docs/architecture](../docs/architecture.md) · [docs/live-controls](../docs/live-controls.md) |
| R010 | [Connection configuration and TLS modes](https://docs.rs/tokio-postgres/latest/tokio_postgres/config/struct.Config.html) | [docs/architecture](../docs/architecture.md) |
| R011 | [Tokio skipped ticks](https://docs.rs/tokio/latest/tokio/time/enum.MissedTickBehavior.html#variant.Skip) | [docs/architecture](../docs/architecture.md) |
| R074 | [K9s command and filter modes](https://k9scli.io/topics/commands/) | [docs/experience](../docs/experience.md) |
| R075 | [K9s columns](https://k9scli.io/topics/columns/) | [docs/experience](../docs/experience.md) |
| R076 | [pg_activity](https://github.com/dalibo/pg_activity) | [docs/experience](../docs/experience.md) |
| R077 | [pganalyze](https://pganalyze.com/docs/query-performance) | [docs/experience](../docs/experience.md) |
| R078 | [AWS active sessions](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PerfInsights.Overview.ActiveSessions.html) | [docs/experience](../docs/experience.md) |
| R079 | [Oracle AWR snapshots and baselines](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/gathering-database-statistics.html) | [docs/experience](../docs/experience.md) |
| R080 | [pg_profile](https://github.com/zubkov-andrei/pg_profile) | [docs/experience](../docs/experience.md) |
| R082 | [Tokio bounded mpsc](https://docs.rs/tokio/latest/tokio/sync/mpsc/index.html) | [docs/live-controls](../docs/live-controls.md) |
| R153 | [PostgreSQL container images](https://hub.docker.com/_/postgres) | [docs/validation](../docs/validation.md) |
| R154 | [PG 18 · runtime config resource · guc temp file limit](https://www.postgresql.org/docs/18/runtime-config-resource.html#GUC-TEMP-FILE-LIMIT) | [docs/validation](../docs/validation.md) |
| R155 | [Docker resource limits](https://docs.docker.com/engine/containers/resource_constraints/) | [docs/validation](../docs/validation.md) |
| R156 | [pgbench](https://www.postgresql.org/docs/18/pgbench.html) | [docs/validation](../docs/validation.md) |
| R157 | [Ratatui TestBackend](https://docs.rs/ratatui/latest/ratatui/backend/struct.TestBackend.html) | [docs/validation](../docs/validation.md) |

## Tuning and schema tools

| ID | Source | First import locations |
| --- | --- | --- |
| R158 | [PGTune calculator](https://pgtune.leopard.in.ua/) | [knowledge/configuration/pgtune](../knowledge/configuration/pgtune.md) |
| R159 | [PGTune repository](https://github.com/le0pard/pgtune) | [knowledge/configuration/pgtune](../knowledge/configuration/pgtune.md) |
| R160 | [PGTune selectors](https://github.com/le0pard/pgtune/blob/d4da85826f0155548b36359e188e541d2ecd23c8/src/features/configuration/configurationSelectors.js) | [knowledge/configuration/pgtune](../knowledge/configuration/pgtune.md) |
| R161 | [PGTune constants](https://github.com/le0pard/pgtune/blob/d4da85826f0155548b36359e188e541d2ecd23c8/src/features/configuration/constants.js) | [knowledge/configuration/pgtune](../knowledge/configuration/pgtune.md) |
| R162 | [PGTune license](https://github.com/le0pard/pgtune/blob/d4da85826f0155548b36359e188e541d2ecd23c8/LICENSE) | [knowledge/configuration/pgtune](../knowledge/configuration/pgtune.md) |
| R163 | [PGTune methodology](https://pgtune.leopard.in.ua/about) | [knowledge/configuration/pgtune](../knowledge/configuration/pgtune.md) |
| R164 | [PGTune web snapshot](https://github.com/le0pard/pgtune/blob/d4da85826f0155548b36359e188e541d2ecd23c8/src/features/configuration/__tests__/__snapshots__/configurations/pg18-linux-web-16gb-8cpu-ssd.conf) | [knowledge/configuration/pgtune](../knowledge/configuration/pgtune.md) |
| R165 | [PGTune selector tests](https://github.com/le0pard/pgtune/blob/d4da85826f0155548b36359e188e541d2ecd23c8/src/features/configuration/__tests__/configurationSelectors.test.js) | [knowledge/configuration/pgtune](../knowledge/configuration/pgtune.md) |
| R166 | [PGTune low-memory snapshot](https://github.com/le0pard/pgtune/blob/d4da85826f0155548b36359e188e541d2ecd23c8/src/features/configuration/__tests__/__snapshots__/configurations/pg18-linux-mixed-512mb-2cpu-hdd.conf) | [knowledge/configuration/pgtune](../knowledge/configuration/pgtune.md) |
| R175 | [Supabase Splinter](https://github.com/supabase/splinter) | [knowledge/schema/catalog-analysis](../knowledge/schema/catalog-analysis.md) |
| R176 | [PostgresAI checkup](https://postgres.ai/docs/checkup) | [knowledge/schema/catalog-analysis](../knowledge/schema/catalog-analysis.md) |
| R177 | [Squawk](https://squawkhq.com/) | [knowledge/schema/catalog-analysis](../knowledge/schema/catalog-analysis.md) |
| R178 | [plpgsql_check](https://github.com/okbob/plpgsql_check) | [knowledge/schema/catalog-analysis](../knowledge/schema/catalog-analysis.md) |

## Wiki methods

| ID | Source | First import locations |
| --- | --- | --- |
| R188 | [Andrej Karpathy · LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) | [knowledge/maintenance](../knowledge/maintenance.md) |
| R189 | [Diátaxis · documentation needs](https://diataxis.fr/) | [knowledge/maintenance](../knowledge/maintenance.md) |
| R190 | [Andy Matuschak · atomic evergreen notes](https://notes.andymatuschak.org/zNUaiGAXp21eorsER1Jm9yU) | [knowledge/maintenance](../knowledge/maintenance.md) |
| R191 | [W3C PROV · provenance overview](https://www.w3.org/TR/prov-overview/) | [knowledge/maintenance](../knowledge/maintenance.md) |

## Headless report access and delivery

| ID | Source | First import locations |
| --- | --- | --- |
| R192 | [kubectl port-forward](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_port-forward/) | [Headless reporting](systems/headless-reports.md) |
| R193 | [Kubernetes RBAC and subresources](https://kubernetes.io/docs/reference/access-authn-authz/rbac/) | [Headless reporting](systems/headless-reports.md) |
| R194 | [Kubernetes CronJob scheduling](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/) | [Headless reporting](systems/headless-reports.md) |
| R195 | [kubectl create job](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_create/kubectl_create_job/) | [Headless reporting](systems/headless-reports.md) |
| R196 | [Kubernetes workload creation and access](https://kubernetes.io/docs/concepts/security/rbac-good-practices/) | [Headless reporting](systems/headless-reports.md) |
| R197 | [CNPG 1.31 kubectl plugin](https://cloudnative-pg.io/docs/1.31/kubectl-plugin/) | [Headless reporting](systems/headless-reports.md) |
| R198 | [kubectl plugin conventions](https://kubernetes.io/docs/tasks/extend-kubectl/kubectl-plugins/) | [Headless reporting](systems/headless-reports.md) |
| R199 | [S3 presigned downloads](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) | [Headless reporting](systems/headless-reports.md) |
| R200 | [HTTP 202 Accepted](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.3.3) | [Headless reporting](systems/headless-reports.md) |

## Agent access and analysis evaluation

| ID | Source | First import locations |
| --- | --- | --- |
| R201 | [pganalyze · PostgreSQL MCP tools in preview](https://pganalyze.com/docs/mcp) | [Agent access](systems/agent-access.md) |
| R202 | [Grafana MCP · summaries and permissions](https://grafana.com/docs/grafana/latest/ai-tools/mcp/introduction/) | [Agent access](systems/agent-access.md) |
| R203 | [Grafana MCP · tool restrictions](https://grafana.com/docs/grafana/latest/ai-tools/mcp/configure/command-line-flags/) | [Agent access](systems/agent-access.md) |
| R204 | [Codex · MCP connections and tool filters](https://learn.chatgpt.com/docs/extend/mcp?surface=cli) | [Agent access](systems/agent-access.md) |
| R205 | [OpenAI · hosted and runtime connections](https://developers.openai.com/api/docs/guides/agents/integrations-observability) | [Agent access](systems/agent-access.md) |
| R206 | [MCP · tools and structured results](https://modelcontextprotocol.io/specification/2026-07-28/server/tools) | [Agent access](systems/agent-access.md) |
| R207 | [MCP · transports](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports) | [Agent access](systems/agent-access.md) |
| R208 | [MCP · Streamable HTTP](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http) | [Agent access](systems/agent-access.md) |
| R209 | [MCP · authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) | [Agent access](systems/agent-access.md) |
| R210 | [OpenAI · MCP risks and data protection](https://developers.openai.com/api/docs/guides/tools-connectors-mcp) | [Agent access](systems/agent-access.md) |
| R211 | [MCP · official SDKs](https://modelcontextprotocol.io/docs/2026-07-28/sdk) | [Agent access](systems/agent-access.md) |
| R212 | [Rust rmcp transport features](https://docs.rs/rmcp/latest/rmcp/) | [Agent access](systems/agent-access.md) |
| R213 | [Anthropic · filtering before model context](https://www.anthropic.com/research/code-execution-with-mcp) | [Agent access](systems/agent-access.md) |
| R214 | [DuckDB · security and isolation](https://duckdb.org/security) | [Agent access](systems/agent-access.md) |
| R215 | [OpenTelemetry · database client span attributes](https://opentelemetry.io/docs/specs/semconv/db/database-spans/) | [Agent access](systems/agent-access.md) |
| R216 | [Anthropic · evaluating agent tools](https://www.anthropic.com/research/writing-tools-for-agents) | [Agent evaluation](experiments/agent-investigations.md) |
| R217 | [Microsoft AIOpsLab · workload and fault evaluation](https://microsoft.github.io/AIOpsLab/) | [Agent evaluation](experiments/agent-investigations.md) |

## Code Mode and programmatic analysis

| ID | Source | First import locations |
| --- | --- | --- |
| R218 | [Cloudflare · original Code Mode design](https://blog.cloudflare.com/code-mode/) | [Code Mode](systems/code-mode.md) |
| R219 | [Cloudflare · entire API in 1,000 tokens](https://blog.cloudflare.com/code-mode-mcp/) | [Code Mode](systems/code-mode.md) |
| R220 | [Cloudflare · choosing Code Mode](https://developers.cloudflare.com/agents/tools/codemode/) | [Code Mode](systems/code-mode.md) |
| R221 | [Cloudflare · connectors and durable execution](https://developers.cloudflare.com/agents/tools/codemode/how-it-works/) | [Code Mode](systems/code-mode.md) |
| R222 | [Cloudflare · server-side Code Mode over MCP](https://developers.cloudflare.com/agents/model-context-protocol/guides/build-codemode-mcp-server/) | [Code Mode](systems/code-mode.md) |
| R223 | [Anthropic · programmatic tool calling](https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling) | [Code Mode](systems/code-mode.md) |
| R224 | [Docker Agent · Code Mode and permission behavior](https://docs.docker.com/ai/docker-agent/features/code-mode/) | [Code Mode](systems/code-mode.md) |
| R225 | [Mux · local server and sandbox location](https://www.mux.com/docs/integrations/installing-mcp-server-locally) | [Code Mode](systems/code-mode.md) |
| R226 | [FastMCP · experimental CodeMode transform](https://gofastmcp.com/docs/servers/transforms/code-mode) | [Code Mode](systems/code-mode.md) |
| R227 | [Pydantic AI · Code Mode runtimes](https://pydantic.dev/docs/ai/harness/code-mode/) | [Code Mode](systems/code-mode.md) |
| R228 | [Monty · Rust workers and in-process execution](https://pydantic.dev/docs/monty/quickstart/rust/) | [Code Mode](systems/code-mode.md) |
| R229 | [Codex · feature definitions at 88ccf79](https://github.com/openai/codex/blob/88ccf793758a11de06c4b1f62fe1297a8159e42e/codex-rs/features/src/lib.rs) | [Code Mode](systems/code-mode.md) |
| R230 | [Codex · tool exposure at 88ccf79](https://github.com/openai/codex/blob/88ccf793758a11de06c4b1f62fe1297a8159e42e/codex-rs/tools/src/tool_executor.rs) | [Code Mode](systems/code-mode.md) |
| R231 | [Codex · MCP selection at 88ccf79](https://github.com/openai/codex/blob/88ccf793758a11de06c4b1f62fe1297a8159e42e/codex-rs/core/src/tools/spec_plan.rs) | [Code Mode](systems/code-mode.md) |
| R232 | [CodeAct · executable code actions](https://arxiv.org/abs/2402.01030) | [Code Mode](systems/code-mode.md) |
| R233 | [The Bitter Lesson of Tool Calling · BFCL v4](https://arxiv.org/abs/2608.06370) | [Code Mode](systems/code-mode.md) |
| R234 | [Beyond Plain MCP · catalog and return types](https://arxiv.org/abs/2611.19123) | [Code Mode](systems/code-mode.md) |
| R235 | [From Tool Orchestration to Code Execution · MCP-Bench](https://arxiv.org/abs/2602.15945) | [Code Mode](systems/code-mode.md) |
| R236 | [Cloudflare · CLI discovery for Codex](https://developers.cloudflare.com/agent-setup/codex/) | [Code Mode](systems/code-mode.md) |

## Monty, analytical execution and client portability

| ID | Source | First import locations |
| --- | --- | --- |
| R237 | [Monty · project and MIT license](https://github.com/pydantic/monty) | [Monty](systems/monty.md) |
| R238 | [Monty · release activity](https://github.com/pydantic/monty/releases) | [Monty](systems/monty.md) |
| R239 | [Monty · v1.7.0 changes and contributors](https://github.com/pydantic/monty/releases/tag/v1.7.0) | [Monty](systems/monty.md) |
| R240 | [Monty · security and release support](https://github.com/pydantic/monty/blob/main/SECURITY.md) | [Monty](systems/monty.md) |
| R241 | [Monty · Cargo workspace and crate coupling](https://github.com/pydantic/monty/blob/main/Cargo.toml) | [Monty](systems/monty.md) |
| R242 | [Monty · language and package limits](https://pydantic.dev/docs/monty/limitations/) | [Monty](systems/monty.md) |
| R243 | [Monty · sandbox architecture and callback authority](https://pydantic.dev/docs/monty/concepts/security/architecture/) | [Monty](systems/monty.md) |
| R244 | [Monty · threat model](https://pydantic.dev/docs/monty/concepts/security/threat-model/) | [Monty](systems/monty.md) |
| R245 | [monty-pool · Rust crate and worker lifecycle](https://docs.rs/monty-pool/latest/monty_pool/) | [Monty](systems/monty.md) |
| R246 | [Prefect and Hugging Face · Hack Monty statements](https://pydantic.dev/articles/hack-monty-2) | [Monty](systems/monty.md) |
| R247 | [fast-agent · programmatic tool calling](https://fast-agent.ai/guides/ptc/) | [Monty](systems/monty.md) |
| R248 | [PyPI Stats · pydantic-monty download snapshot](https://pypistats.org/packages/pydantic-monty) | [Monty](systems/monty.md) |
| R249 | [DuckDB 2.0 · Parquet projection and filter pushdown](https://duckdb.org/docs/2.0/data/parquet/overview.html) | [Monty](systems/monty.md) |
| R250 | [DuckDB 2.0 · spilling and blocking operators](https://duckdb.org/docs/2.0/guides/performance/how_to_tune_workloads.html) | [Monty](systems/monty.md) |
| R251 | [DuckDB 2.0 · Rust interface](https://duckdb.org/docs/2.0/clients/rust/overview.html) | [Monty](systems/monty.md) |
| R252 | [Claude Code · MCP transports](https://code.claude.com/docs/en/mcp) | [Monty](systems/monty.md) |
| R253 | [Cursor documentation · MCP connections and hosted client differences](https://cursor.com/docs/context/mcp) | [Monty](systems/monty.md) |

## General analytical programs and reproducibility

| ID | Source | First import locations |
| --- | --- | --- |
| R254 | [DuckDB 2.0 · lazy relations](https://duckdb.org/docs/2.0/clients/python/relational_api.html) | [Recipes](systems/recipes.md) |
| R255 | [DuckDB 2.0 · Python and Arrow functions](https://duckdb.org/docs/2.0/clients/python/function.html) | [Recipes](systems/recipes.md) |
| R256 | [DuckDB 2.0 · Arrow result streaming](https://duckdb.org/docs/2.0/guides/python/export_arrow.html) | [Recipes](systems/recipes.md) |
| R257 | [uv · locking and syncing](https://docs.astral.sh/uv/concepts/projects/sync/) | [Recipes](systems/recipes.md) |
| R258 | [uv · project layout and lockfiles](https://docs.astral.sh/uv/concepts/projects/layout/) | [Recipes](systems/recipes.md) |
| R259 | [uv · script dependencies and locking](https://docs.astral.sh/uv/guides/scripts/) | [Recipes](systems/recipes.md) |
| R260 | [Papermill · parameterized notebook runs](https://papermill.readthedocs.io/en/latest/usage-execute.html) | [Recipes](systems/recipes.md) |
| R261 | [marimo · notebook as a script](https://docs.marimo.io/guides/scripts/) | [Recipes](systems/recipes.md) |
| R262 | [NumPy · random stream compatibility](https://numpy.org/doc/stable/reference/random/compatibility.html) | [Recipes](systems/recipes.md) |
| R263 | [DuckDB 2.0 · nondeterminism](https://duckdb.org/docs/2.0/operations_manual/non-deterministic_behavior.html) | [Recipes](systems/recipes.md) |
| R264 | [Workflow Run RO-Crate · process and execution records](https://www.researchobject.org/workflow-run-crate/profiles/process_run_crate/) | [Recipes](systems/recipes.md) |

## Monty versus a persistent Python session

| ID | Source | First import locations |
| --- | --- | --- |
| R265 | [Monty · alternatives and latency methodology](https://pydantic.dev/docs/monty/reference/alternatives/) | [Monty](systems/monty.md) |
| R266 | [Monty · per-session goals and latency](https://pydantic.dev/docs/monty/get-started/) | [Monty](systems/monty.md) |
| R267 | [Pydantic · why build a Python interpreter](https://pydantic.dev/articles/pydantic-monty) | [Monty](systems/monty.md) |
| R268 | [Pydantic · Code Mode versus sandboxes](https://pydantic.dev/articles/code-mode-vs-sandboxes) | [Monty](systems/monty.md) |
| R269 | [Pydantic · IPython Code Mode](https://pydantic.dev/docs/ai/harness/ipython-code-mode/) | [Monty](systems/monty.md) |
| R270 | [Monty · session and suspension snapshots](https://pydantic.dev/docs/monty/concepts/snapshots/) | [Monty](systems/monty.md) |
| R271 | [Python · limits of restricting built-in functions](https://docs.python.org/3/builtins/functions.html) | [Monty](systems/monty.md) |
| R272 | [Jupyter · persistent kernel messaging](https://jupyter-client.readthedocs.io/en/stable/messaging.html) | [Monty](systems/monty.md) |

## Full Python analysis frameworks and notebook integration

| ID | Source | First import locations |
| --- | --- | --- |
| R273 | [Jupyter Client · kernel provisioning](https://jupyter-client.readthedocs.io/en/stable/provisioning.html) | [Frameworks](systems/analysis-frameworks.md) |
| R274 | [Jupyter Client · asynchronous execution](https://jupyter-client.readthedocs.io/en/stable/api/jupyter_client.asynchronous.html) | [Frameworks](systems/analysis-frameworks.md) |
| R275 | [NBClient · executing notebooks](https://nbclient.readthedocs.io/en/latest/client.html) | [Frameworks](systems/analysis-frameworks.md) |
| R276 | [marimo pair · working with coding agents](https://docs.marimo.io/guides/generate_with_ai/marimo_pair/) | [Frameworks](systems/analysis-frameworks.md) |
| R277 | [marimo · experimental MCP features](https://docs.marimo.io/guides/editor_features/mcp/) | [Frameworks](systems/analysis-frameworks.md) |
| R278 | [marimo · reactivity, lazy execution and mutations](https://docs.marimo.io/guides/reactivity/) | [Frameworks](systems/analysis-frameworks.md) |
| R279 | [Jupyter Server · REST API](https://jupyter-server.readthedocs.io/en/latest/developers/rest-api.html) | [Frameworks](systems/analysis-frameworks.md) |
| R280 | [Kedro · nodes, pipelines and data catalog](https://docs.kedro.org/en/stable/getting-started/kedro_concepts/) | [Frameworks](systems/analysis-frameworks.md) |
| R281 | [OpenSandbox · Python interpreter contexts](https://github.com/opensandbox-group/OpenSandbox/blob/main/sdks/code-interpreter/python/README.md) | [Frameworks](systems/analysis-frameworks.md) |
| R282 | [OpenSandbox · local and Kubernetes runtimes](https://github.com/opensandbox-group/OpenSandbox) | [Frameworks](systems/analysis-frameworks.md) |
| R283 | [Jupyter Enterprise Gateway · remote kernels](https://jupyter-enterprise-gateway.readthedocs.io/en/latest/) | [Frameworks](systems/analysis-frameworks.md) |
| R284 | [nbformat · cells and outputs](https://nbformat.readthedocs.io/en/latest/format_description.html) | [Frameworks](systems/analysis-frameworks.md) |
| R285 | [Jupyter Client · the kernel model](https://jupyter-client.readthedocs.io/en/stable/kernels.html) | [Frameworks](systems/analysis-frameworks.md) |
| R286 | [Python · subprocess execution](https://docs.python.org/3/library/subprocess.html) | [Frameworks](systems/analysis-frameworks.md) |
| R287 | [Python · interactive interpreter](https://docs.python.org/3/library/code.html) | [Frameworks](systems/analysis-frameworks.md) |
| R288 | [Jupyter Server · WebSocket kernel messages](https://jupyter-server.readthedocs.io/en/stable/developers/websocket-protocols.html) | [Frameworks](systems/analysis-frameworks.md) |
| R289 | [Jupytext · paired Python and notebook files](https://github.com/jupytext/jupytext) | [Frameworks](systems/analysis-frameworks.md) |
| R290 | [Jupyter AI · agent integration in JupyterLab](https://github.com/jupyterlab/jupyter-ai) | [Frameworks](systems/analysis-frameworks.md) |
| R291 | [IPython · rich output](https://ipython.readthedocs.io/en/stable/interactive/plotting.html) | [Frameworks](systems/analysis-frameworks.md) |
| R292 | [E2B · cloud sandboxes](https://docs.e2b.dev/) | [Frameworks](systems/analysis-frameworks.md) |
| R293 | [Prefect · tasks](https://docs.prefect.io/v3/concepts/tasks) | [Frameworks](systems/analysis-frameworks.md) |
| R294 | [Prefect · result caching](https://docs.prefect.io/v3/concepts/caching) | [Frameworks](systems/analysis-frameworks.md) |
| R295 | [marimo · programmatic notebook execution](https://docs.marimo.io/api/app/) | [Frameworks](systems/analysis-frameworks.md) |
| R296 | [Jupyter AI contributors · Jupyter Server MCP extension](https://github.com/jupyter-ai-contrib/jupyter-server-mcp) | [Frameworks](systems/analysis-frameworks.md) |
| R297 | [Jupyter Blog · experimental nb-cli](https://blog.jupyter.org/posts/2026/nb-cli-a-command-line-interface-for-ai-agents-and/) | [Frameworks](systems/analysis-frameworks.md) |
| R298 | [marimo · Python notebook project](https://github.com/marimo-team/marimo) | [Frameworks](systems/analysis-frameworks.md) |
| R299 | [Jupyter Kernel Gateway · headless API](https://jupyter-kernel-gateway.readthedocs.io/en/latest/) | [Frameworks](systems/analysis-frameworks.md) |
| R300 | [JupyterHub · multiple users](https://jupyterhub.readthedocs.io/en/stable/) | [Frameworks](systems/analysis-frameworks.md) |
| R301 | [Datalayer · Jupyter MCP tools](https://jupyter-mcp-server.datalayer.tech/mcp) | [Frameworks](systems/analysis-frameworks.md) |
| R302 | [Project Jupyter · governance](https://jupyter.org/governance/overview/) | [Frameworks](systems/analysis-frameworks.md) |
| R303 | [marimo · SQL and native DuckDB relations](https://docs.marimo.io/guides/working_with_data/sql/) | [Frameworks](systems/analysis-frameworks.md) |
| R304 | [runtimed · Jupyter protocol and Rust clients](https://github.com/runtimed/runtimed) | [Frameworks](systems/analysis-frameworks.md) |
| R305 | [nteract · shared notebooks and MCP](https://github.com/nteract/nteract) | [Frameworks](systems/analysis-frameworks.md) |
| R306 | [nteract · Python bindings and release caveat](https://github.com/nteract/nteract/blob/main/python/runtimed/README.md) | [Frameworks](systems/analysis-frameworks.md) |
| R307 | [Jupyter · Software Steering Council](https://jupyter.org/governance/software-steering-council/) | [Frameworks](systems/analysis-frameworks.md) |

## Remote CLI, Kubernetes transport and shared investigation service

| ID | Source | First import locations |
| --- | --- | --- |
| R308 | [Kubernetes · Service types and cluster IPs](https://kubernetes.io/docs/concepts/services-networking/service/) | [Remote clients](systems/remote-access.md) |
| R309 | [Docker · named contexts](https://docs.docker.com/engine/manage-resources/contexts/) | [Remote clients](systems/remote-access.md) |
| R310 | [Argo CD · CLI port forwarding](https://argo-cd.readthedocs.io/en/stable/user-guide/commands/argocd_login/) | [Remote clients](systems/remote-access.md) |
| R311 | [Prometheus · HTTP queries and partial warnings](https://prometheus.io/docs/prometheus/latest/querying/api/) | [Remote clients](systems/remote-access.md) |
| R312 | [kube · Pod port forwarding](https://docs.rs/kube/latest/kube/api/struct.Api.html) | [Remote clients](systems/remote-access.md) |
| R313 | [kube · forwarded streams](https://docs.rs/kube/latest/kube/api/struct.Portforwarder.html) | [Remote clients](systems/remote-access.md) |
| R314 | [Kubernetes · port forwarding permissions](https://kubernetes.io/docs/tasks/access-application-cluster/port-forward-access-application-cluster/) | [Remote clients](systems/remote-access.md) |
| R315 | [RFC 9110 · HTTP semantics and validators](https://www.rfc-editor.org/rfc/rfc9110.html) | [Remote clients](systems/remote-access.md) |
| R316 | [RFC 9457 · HTTP problem details](https://www.rfc-editor.org/rfc/rfc9457.html) | [Remote clients](systems/remote-access.md) |
| R317 | [gRPC · RPC patterns and streaming](https://grpc.io/docs/what-is-grpc/core-concepts/) | [Remote clients](systems/remote-access.md) |
| R318 | [OpenAPI · machine-readable HTTP contracts](https://spec.openapis.org/oas/latest.html) | [Remote clients](systems/remote-access.md) |
| R319 | [Kubernetes · watches and expired resource versions](https://kubernetes.io/docs/reference/using-api/api-concepts/) | [Remote clients](systems/remote-access.md) |
| R320 | [RFC 8252 · OAuth for native applications](https://www.rfc-editor.org/rfc/rfc8252.html) | [Remote clients](systems/remote-access.md) |
| R321 | [RFC 9525 · TLS service identity](https://www.rfc-editor.org/rfc/rfc9525.html) | [Remote clients](systems/remote-access.md) |
| R322 | [Kubernetes · service proxy access](https://kubernetes.io/docs/tasks/access-application-cluster/access-cluster-services/) | [Remote clients](systems/remote-access.md) |
| R323 | [reqwest · endpoint resolution options](https://docs.rs/reqwest/latest/reqwest/struct.ClientBuilder.html) | [Remote clients](systems/remote-access.md) |
| R324 | [axum · Rust HTTP routing](https://docs.rs/axum/latest/axum/) | [Remote clients](systems/remote-access.md) |
| R325 | [kubectl · authorization checks](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_auth/kubectl_auth_can-i/) | [Remote clients](systems/remote-access.md) |
| R326 | [Kubernetes · EndpointSlice readiness](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/) | [Remote clients](systems/remote-access.md) |
| R327 | [RFC 9700 · OAuth security best practice](https://www.rfc-editor.org/rfc/rfc9700.html) | [Remote clients](systems/remote-access.md) |
| R328 | [kube · explicit context selection](https://docs.rs/kube/latest/kube/config/struct.KubeConfigOptions.html) | [Remote clients](systems/remote-access.md) |
