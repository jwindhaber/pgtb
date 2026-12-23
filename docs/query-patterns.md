# Ten query patterns worth testing

[Plan](README.md) · [Other OLTP patterns](patterns.md) · [Plan evidence](oltp.md) · [Lab](validation.md)

**Start with the business operation.** Rank affected operations by missed budgets and excess execution or planning time. The IDs below are stable references, independent of severity. Keep multiple explanations open. For example, 25 orders returned after reading 50,000 rows could reflect a rare filter, a deep page or a busy work queue.

## What a short capture can tell us

| Evidence available | What to surface |
| --- | --- |
| Valid statement deltas | Calls, rows, planning when tracked, execution time, shared blocks and temporary writes. Q07 can establish planning cost directly. Other patterns need context. |
| Application labels and metrics | Page depth for Q03, worker activity for Q08, payload size for Q09. Use buckets supplied by the application. Avoid retaining parameter values. |
| A linked actual plan | Q01–Q06 and Q10 can identify a mechanism in one execution. Compare multiple parameter classes before generalizing. Q08 and Q09 require client evidence too. |

Use [actual rows per loop](https://www.postgresql.org/docs/18/using-explain.html) when comparing estimates. Multiply by loops for cumulative row work. A child stopped early by a parent limit may never reach its full estimate. Keep comparisons below in the lab. PGTB should never replay production statements.

## Why did a small result require so much work?

### Q01 · Two filters on the same table fool the planner

**Signal.** One actual plan estimates 12 matching shipments and finds 12,000 before a nested loop. Find the earliest fully consumed node where estimates diverge. Region and shipping method may be correlated. Stale statistics or an unusual parameter can look similar.

**Test.** Compare individual and combined filter estimates after a fresh analysis. If only the combination fails, trial [multivariate statistics](https://www.postgresql.org/docs/18/multivariate-statistics-examples.html) on the same table. Try common-value lists for frequent pairs or dependencies for compatible equality conditions. Verify fewer inner loops or lower latency on common and rare pairs. Better estimates alone do not justify a change.

### Q02 · The newest matching orders are far back in the index

**Signal.** A linked plan takes the first 25 matches in time order but discards 50,000 rows by status along the way. A matching [ordered index can stop early](https://www.postgresql.org/docs/18/indexes-ordering.html) only once enough rows qualify. The same plan may be excellent for common statuses. Check Q03 before attributing the work to filtering.

**Test.** At zero offset, compare recent and rare statuses. Try an index starting with the equality filter followed by time and a unique tie-breaker. Measure rows removed, buffers, latency and additional write cost.

### Q03 · Pagination gets progressively slower

**Signal.** Page size stays fixed but blocks per call rise with application-reported page depth. An actual plan shows the child of Limit emitting many more rows than the page contains. [OFFSET still computes skipped rows](https://www.postgresql.org/docs/18/queries-limit.html). A fingerprint average can hide this effect. A blocking sort can make even page one slow.

**Test.** Compare shallow and deep pages on a fixed snapshot. Seek from the previous page's last timestamp and unique ID using the same ordering. Verify matching rows, ties, null handling and behavior under concurrent inserts. Random page access may still require offsets.

### Q04 · A one-day lookup visits years of partitions

**Signal.** For a known date range, count leaf scans actually executed and their buffers. [Partition pruning](https://www.postgresql.org/docs/18/ddl-partitioning.html) can occur at planning, initialization or during execution. Examine subplans removed and child loops. A large plan tree alone overstates work. A branch with zero loops might simply have received no input.

**Test.** Compare a function applied to the partition key with equivalent lower-inclusive and upper-exclusive bounds on the key itself. Preserve time zone and daylight-saving semantics. If both touch only the intended leaves, check planning time separately.

### Q05 · A composite index appears in the plan but searches too broadly

**Signal.** A lookup by order number uses an index beginning with region. Inspect buffers and search counts for a known lookup. [PostgreSQL 17](https://www.postgresql.org/docs/17/indexes-multicolumn.html) can scan the whole index without a leading restriction. [PostgreSQL 18 introduced B-tree skip scans](https://www.postgresql.org/docs/18/indexes-multicolumn.html), which can work well with few regions. Multiple searches can also come from lists of values.

**Test.** Hold row count constant while varying the number of regions. Compare with an order-number-first index. If the current path stays cheap, the missing leading predicate alone warrants no extra index.

### Q06 · A shared intermediate result prevents filtering early

**Signal.** A plan shows a large common table expression feeding several CTE scans, each discarding most rows. Check producer rows, consumer filters, loops and temporary blocks. A generic Materialize node alone cannot identify this pattern. Computing expensive expressions once may be intentional.

**Test.** For a nonrecursive, side-effect-free read, compare [materialization with folding into the parent query](https://www.postgresql.org/docs/18/queries-with.html). Measure total execution time, repeated computation and temp traffic. Reject the rewrite if duplicated work outweighs earlier filtering.

## Where else can request time go?

### Q07 · An ORM spends longer planning than executing

**Signal.** When [planning statistics](https://www.postgresql.org/docs/18/pgstatstatements.html) are enabled, compare total planning and execution milliseconds, plans per second and time per plan. A short run can show planning dominance. Missing counters are unknown. Frequent plans may be useful for skewed parameters. Confirm ORM origin independently.

**Test.** Compare a generated query with a version omitting unnecessary relationships. [Join-order search can grow rapidly](https://www.postgresql.org/docs/18/explicit-joins.html). Separately test reuse on persistent connections. Check result equality, added round trips and total request latency across tenant sizes.

### Q08 · Queue workers compete without showing lock waits

**Signal.** A confirmed [SKIP LOCKED](https://www.postgresql.org/docs/18/sql-select.html) queue returns few claims despite eligible backlog. Look for many candidate rows below LockRows, few outputs and rising buffers per claim. A short capture may see almost no row-lock waits precisely because workers skip locked jobs. Eligibility filters and concurrent updates can also explain missing rows.

**Test.** Hold the first eligible batch locked in another session, then release it. Compare work per claim and oldest eligible job age. If contention dominates, test shorter claim transactions with recovery and duplicate-processing safeguards.

### Q09 · Returning the whole changed row dominates a small write

**Signal.** Application traces show large replies for single-row writes with [RETURNING](https://www.postgresql.org/docs/18/dml-returning.html). Server row counts conceal response width. Client decoding or a slow connection may dominate instead of database conversion.

**Test.** Compare full rows against required IDs and generated fields. On PostgreSQL 17+, [EXPLAIN ANALYZE with SERIALIZE](https://www.postgresql.org/docs/17/sql-explain.html) measures output conversion with timing enabled, excluding network transmission. Match text or binary format. Use client measurements on every version. Include any follow-up reads triggered by a narrower reply.

### Q10 · A two-column index still requires sorting

**Signal.** A linked plan sorts priority descending and creation time ascending despite an ascending index on both. [Scanning backward reverses both directions](https://www.postgresql.org/docs/18/indexes-ordering.html). Check null placement, equality-constrained keys, sort method, group sizes and disk usage. An incremental sort over small groups may be cheaper than another index.

**Test.** Compare a matching mixed-direction index on typical and unusually large priority groups. Keep the same deterministic tie-breaker. Measure time to first page, total time, temporary traffic and write overhead before choosing.
