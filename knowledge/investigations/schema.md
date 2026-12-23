---
topic: Schema state
ids: [S01, S02, S03, S04]
basis: literature-and-inference
local_trials: none
---

# Schema state

[All investigations](../checks.md) · [Source register](../sources.md) · [Test record](../experiments/README.md)

[Catalog semantics](../schema/catalog-analysis.md) · [Planning context for S IDs](../../docs/static-review.md)

Use the cited version for each mechanism. Interpretations are conditional. All comparisons below are proposed lab work or synthetic replay. See [coverage and scope](../statistics/intervals.md) before comparing counters.

## S01

### Constraint validation outstanding

**Look for** · convalidated, conenforced, NOT VALID

A staged constraint can check new changes before all historic rows have been verified. Inspect type and version-specific enforcement fields.

**Alternative or limit.** Pending validation alone proves no violating row. A migration can deliberately defer the scan.

**Discriminating test.** In a fixture compare an enforced constraint before and after validation, including a historical violation and a rejected new row.

**Evidence** · [R071 PG 18 · catalog pg constraint](https://www.postgresql.org/docs/18/catalog-pg-constraint.html) · [R183 PG 18 · sql altertable](https://www.postgresql.org/docs/18/sql-altertable.html)

**Related** · [P05 Foreign key lookup scans child table](oltp.md#p05)

## S02

### Routine autovacuum disabled

**Look for** · autovacuum_enabled, reloptions, TOAST

A relation can opt out of routine automatic maintenance. Inspect global settings and separate table and TOAST policies.

**Alternative or limit.** Anti-wraparound behavior remains. A documented manual schedule can be intentional.

**Discriminating test.** Compare default and opted-out relations with matched churn and known manual maintenance. A quiet interval cannot prove a policy works.

**Evidence** · [R184 PG 18 · sql createtable · sql createtable storage parameters](https://www.postgresql.org/docs/18/sql-createtable.html#SQL-CREATETABLE-STORAGE-PARAMETERS) · [R102 PG 18 · routine vacuuming](https://www.postgresql.org/docs/18/routine-vacuuming.html)

**Related** · [O08 Quiet table nears forced vacuum](operations.md#o08) · [O09 Partition parent statistics lag](operations.md#o09)

## S03

### Published changes lack replica identity

**Look for** · replica identity, relreplident, pubviaroot

Published updates or deletes require usable row identity. Resolve publication actions, root routing and actual primary key, chosen index or FULL mode.

**Alternative or limit.** An insert-only publication has different requirements. Missing a primary key alone is insufficient. Incomplete routing information leaves identity open.

**Discriminating test.** Compare update and insert-only publication fixtures with explicit alternate identities. Validate the selected relation and operation without inspecting row contents.

**Evidence** · [R185 PG 18 · logical replication publication](https://www.postgresql.org/docs/18/logical-replication-publication.html) · [R186 PG 18 · view pg publication tables](https://www.postgresql.org/docs/18/view-pg-publication-tables.html) · [R187 PG 18 · catalog pg publication](https://www.postgresql.org/docs/18/catalog-pg-publication.html) · [R035 PG 18 · catalog pg class](https://www.postgresql.org/docs/18/catalog-pg-class.html)

**Related** · [O10 Logical replication apply failure](operations.md#o10) · [D04 No observed index searches](indexes.md#d04)

## S04

### Partition index asymmetry

**Look for** · partition siblings, pg_inherits, ATTACH PARTITION

Map logical key columns across attached siblings. Compare local access paths while separating virtual parents from physical indexes.

**Alternative or limit.** Cold partitions may intentionally have fewer indexes. Attribute numbers can differ. Pending detach or staged attachment creates transient gaps.

**Discriminating test.** Compare equivalent schemas with different column histories. Add an intentional archive exception and recheck after attachment completes. Validate impact with a cross-partition plan.

**Evidence** · [R063 PG 18 · ddl partitioning](https://www.postgresql.org/docs/18/ddl-partitioning.html) · [R182 PG 18 · catalog pg inherits](https://www.postgresql.org/docs/18/catalog-pg-inherits.html) · [R181 PG 18 · catalog pg attribute](https://www.postgresql.org/docs/18/catalog-pg-attribute.html)

**Related** · [D06 Persistent invalid index](indexes.md#d06) · [Q04 Partition pruning misses the target](plans.md#q04)
