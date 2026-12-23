---
topic: "How much can a query plan explain?"
tags: [EXPLAIN, ANALYZE, buffers, loops, pg_stat_statements, attribution]
basis: literature-and-inference
local_trials: none
---

# How much can a query plan explain?

[Research index](../README.md) · [Investigations](../checks.md) · [Sources](../sources.md) · [Experiment record](../experiments/README.md)

## PLAN-01 · Four kinds of evidence

1. **Statement statistics** identify a normalized family and aggregate work. Identical query IDs may hide parameter classes, different plans, tenants and outcomes. A matching time spike cannot establish which index served a query. See [PG 18 · pgstatstatements](https://www.postgresql.org/docs/18/pgstatstatements.html) and [statement identity](intervals.md).
2. **Catalog structure** identifies possible access paths and protected dependencies. An available path may never be selected. See [prefix counterexamples](../schema/catalog-analysis.md).
3. **An estimated plan** records a planner choice under a particular schema, role, statistics state, parameter class and settings. Estimates do not establish actual work. A hypothetical index experiment answers a planner question only. See [HypoPG](https://github.com/HypoPG/hypopg).
4. **An actual plan** supplies runtime evidence for that execution. [PG 18 · sql explain](https://www.postgresql.org/docs/18/sql-explain.html) explains that analysis executes the statement. A reviewed artifact is preferable to replaying captured SQL. A staging plan remains staging evidence.

Match the target, role, statement identity, observation time, deployment, plan kind, parameter class and association method. Keep multiple variants. A plan with a plausible name match and unknown schema state leaves attribution uncertain. Keep a sanitized structural projection with node type, relation and index identity, loops, row counts, spill indicators and buffer counts. Expressions, text, arguments, error output and even object names can disclose customer data.

## Reading a large plan from the first bad estimate

- Compare per-loop actual and estimated rows at the earliest fully consumed node. Multiply actual rows by loops for cumulative row production. Do not penalize a child stopped early by LIMIT for failing to emit every estimated row.
- Parent buffer totals already include descendants. Summing them again inflates work. Parallel work and rounded per-loop values also frustrate exact subtraction. See [PG 18 · using explain](https://www.postgresql.org/docs/18/using-explain.html).
- Separate a missing path from a low-selectivity predicate, wrong estimates, join fan-out, filtering after ordering and result delivery. A sequential scan can be the right choice. The same small output can require very different work. See [Q01–Q10](../investigations/plans.md).
- For application latency separate pool acquisition, retries, planning, execution, conversion, network and draining. These phases can overlap. [PG 17 · sql explain](https://www.postgresql.org/docs/17/sql-explain.html) describes the fixture-only conversion measurement. Confirm application timings independently.

**Proposed test.** Give the same statement two parameter classes with different selectivity. Confirm both plans through the owning session. Compare raw loop arithmetic and shared parent counters with a manually checked tree. A strong performance claim needs realistic read latency, throughput, errors and write cost, including [index maintenance](../investigations/indexes.md#d03). [Full investigation context](../../docs/oltp.md).
