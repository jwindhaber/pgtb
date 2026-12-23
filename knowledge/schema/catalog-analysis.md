---
topic: Static analysis of a deployed PostgreSQL schema
postgresql: ["18"]
tags: [indexes, pg_index, constraints, foreign_keys, partitions, lint]
---

# What can a catalog snapshot establish?

[Research index](../README.md) · [Experiment record](../experiments/README.md)

## Three different kinds of static analysis

| Question | Existing approach | Evidence boundary |
| --- | --- | --- |
| What is deployed? | [Supabase Splinter](https://github.com/supabase/splinter) uses SQL checks including duplicate indexes and foreign keys. [PostgresAI checkup](https://postgres.ai/docs/checkup) distinguishes duplicate, redundant and unused indexes. | A catalog can establish structure. Usage requires a history. Some rules assume a particular platform. |
| What would a proposed migration do? | [Squawk](https://squawkhq.com/) inspects SQL files for risky DDL, including index creation and locking patterns. | The final schema rarely reveals whether a migration blocked traffic or which creation method was used. |
| What could fail inside a stored procedure? | [plpgsql_check](https://github.com/okbob/plpgsql_check) uses PostgreSQL's own processing of PL/pgSQL and embedded statements. | It requires additional tooling. Dynamically assembled SQL and runtime-dependent shapes limit static coverage. |

Application queries add a fourth question. A schema snapshot cannot reveal SQL still inside application code or the distribution of parameters. A parser could later match supplied predicates, joins and ordering to candidates. Search path, types, views, generated SQL and planner choices limit what follows from a syntax tree.

## IDX-01 · Prefix overlap is asymmetric

**Source basis.** [Multicolumn B-trees](https://www.postgresql.org/docs/18/indexes-multicolumn.html) favor restrictions on leading keys. PostgreSQL 18 can also choose skip scan under suitable conditions. [Backward scans](https://www.postgresql.org/docs/18/indexes-ordering.html) reverse ordering across the entire key. [Combining indexes by bitmap](https://www.postgresql.org/docs/18/indexes-bitmap-scans.html) loses the original ordering.

Suppose a table has B-trees on `(tenant_id)`, `(created_at)` and `(tenant_id, created_at)`.

| Read requirement | Structural observation | What remains open |
| --- | --- | --- |
| One tenant | The first key matches the composite prefix. | A narrower index may read fewer pages or fit in cache more often. |
| One tenant, newest 20 first | The composite can support equality on tenant and an ordered walk by time. | Selectivity, projected columns and data distribution affect the chosen plan. |
| Newest 20 across all tenants | The time-only index supplies a global time order. Tenant-first order groups by tenant. | Filtering on time alone might benefit from skip scan. That still does not give the same global ordering. |
| Unique tenant | A unique pair allows the same tenant with different timestamps. | Application invariants and dependencies must be identified before considering a change. |

**Hypothesis and test.** On a seeded fixture with many tenants and interleaved times, removing only the time-first path can introduce a sort for the global top 20. Compare the same ordered request with all three indexes and with each single index omitted in turn. Use independent fixture plans, including sort nodes, output order, buffers and timing. Repeat with few tenants and a time-only filter to explore skip scan separately. A verified ordered alternative with no extra sort challenges the predicted plan difference for that fixture. An initial plan that never used the removed path fails to isolate the proposed effect. No planner choice is guaranteed.

## IDX-02 · When apparently identical indexes differ

**Source basis.** [pg_index](https://www.postgresql.org/docs/18/catalog-pg-index.html) separates search keys from included attributes, represents expressions with zero attribute numbers and records uniqueness, validity, collation, operator classes and method-specific options. [pg_constraint](https://www.postgresql.org/docs/18/catalog-pg-constraint.html), [pg_depend](https://www.postgresql.org/docs/18/catalog-pg-depend.html) and [pg_class](https://www.postgresql.org/docs/18/catalog-pg-class.html) add constraints, ownership, access method, replica identity and physical policy. A foreign key's supporting index links to the referenced side.

**Prediction and controls.** Two plain, valid, same-table B-trees with identical declarations except for name should compare equal structurally. Build near matches that change one fact at a time. Include unique versus ordinary, null treatment, a partial predicate, a different expression, an included column, text operator class, mixed direction, null ordering and a constraint-backed copy. A simple column list will collapse some of these pairs. Record the fixture DDL and dependency graph as an independent reference. If a pair cannot be distinguished from available catalog fields, narrow the claim and preserve the unknown. Matching search behavior alone cannot settle constraint equivalence or physical intent.

## FK-01 · Referencing-side path

**Source basis.** [PostgreSQL foreign keys](https://www.postgresql.org/docs/18/ddl-constraints.html#DDL-CONSTRAINTS-FK) leave indexing on the referencing side to the designer. Parent deletes and key changes can require a child lookup.

**Prediction and controls.** For an ordinary integer foreign key on child columns `(a,b)` and equality on both, `(b,a,c)` offers both leading search keys. In `(a,c,b)` the gap changes that property. In `(a) INCLUDE (b)` only one column participates in search. Compare these with no child index, two individual indexes and a partial index. Check catalog definitions against fixture DDL. Test a parent delete with no matching child among many other rows in a disposable transaction. Inspect nested trigger work where available, and separately inspect an equivalent equality lookup. The proxy plan alone cannot establish the trigger's actual plan. Seek a counterexample to any claim of a necessary full scan. An alternative path or a small table may make the lookup cheap.

## Other high-value facts and exceptions

- [Attributes](https://www.postgresql.org/docs/18/catalog-pg-attribute.html) include dropped and system entries. Count visible logical user columns separately from index keys, repeated key occurrences and included payloads. A ratio cannot prove write amplification. [HOT eligibility](../internals/heap-only-updates.md) depends on which values change.
- A [partitioned index can be intentionally invalid](https://www.postgresql.org/docs/18/ddl-partitioning.html) during staged attachment. [Inheritance links](https://www.postgresql.org/docs/18/catalog-pg-inherits.html) distinguish attached structures and pending detaches. Compare corresponding columns by their mapped logical identity across children.
- [Constraint validation](https://www.postgresql.org/docs/18/sql-altertable.html) and enforcement are distinct. An enforced foreign key awaiting validation may still check new changes. Inspect the major-specific fields before drawing conclusions about older rows.
- [Table autovacuum options](https://www.postgresql.org/docs/18/sql-createtable.html#SQL-CREATETABLE-STORAGE-PARAMETERS) can disable routine maintenance while wraparound protection remains. Manual maintenance can be deliberate.
- [Replica identity](https://www.postgresql.org/docs/18/logical-replication-publication.html) matters for published updates and deletes. Check [membership](https://www.postgresql.org/docs/18/view-pg-publication-tables.html), [published actions and partition routing](https://www.postgresql.org/docs/18/catalog-pg-publication.html). An insert-only publication or an explicit alternative identity changes the conclusion.

**Local results.** None. All three experiments are proposals for the [bounded lab](../../docs/validation.md).
