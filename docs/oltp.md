# Investigating a slower OLTP workload

[Plan](README.md) · [Ranking and index rules](diagnostics.md) · [Resource sizing](resources.md) · [Lab experiments](validation.md)

Start with the symptom the operator cares about. **“Why do writes take longer as this table grows, and what can we change without hurting reads?”** Show the change in service first, then competing explanations and the smallest test that could distinguish them. Every number below is illustrative.

## How far can the tool get automatically?

| Evidence available | What PGTB can report | Where it must stop |
| --- | --- | --- |
| Native counters and catalog | Changes in table write rates, HOT updates, scans, index I/O, storage, overlapping definitions and protection flags | Table activity does not identify a particular statement or the write cost of an individual index. |
| Plus statement counters | Expensive fingerprints, calls, elapsed time, rows, buffer traffic, WAL and temporary traffic | Query IDs alone reveal neither the operation nor the objects used. Two series peaking together are only correlated. |
| Plus a verified workload label or opt-in SQL inspection | Identify checkout writes, group related reads and propose candidate tables from syntax | An application label is a declaration. A referenced object can resolve differently across schemas, views, functions, partitions and triggers. |
| Plus a linked plan | Which paths a representative plan chose, which scans ran if actual loops were recorded, and where filters or sorts may cost work | One plan covers one context. A generic plan may miss parameter skew. Seeing one index used says nothing about the fallback without it. |
| Plus a controlled workload comparison | Observed read/write trade-off for a particular index set, key generator or resource configuration | Results apply to the tested traffic, scale and concurrency. Keep the assumptions beside the result. |

**Proposed enrichment path.** Start with aliases and operator-supplied workload groups. Next allow local import of a selected [JSON EXPLAIN plan](https://www.postgresql.org/docs/18/sql-explain.html) linked to a statement by explicit confirmation. Record source, time, server version, schema revision, plan type, parameter class and match evidence. Distinguish estimated, observed and manually associated. A staging plan is evidence about staging. Preserve multiple variants per fingerprint. Retain only approved structural fields such as node type, relation/index identity, estimated and actual rows, loops, buffers and spill data. Strip literals, expressions and raw plan text by default. Never execute captured SQL.

Build a query-to-index table with one row per query family and plan variant, read frequency, business importance, chosen index, fallback tested, read budget and evidence age. Keep **unknown** cells. Map bitmap scans through their child index nodes and partitions through physical leaves. Do not assign statement calls to each observed plan variant or add parent and child buffer totals together. [EXPLAIN reports inclusive buffer totals and per-loop row figures](https://www.postgresql.org/docs/18/using-explain.html). Recheck links after changes to object identity or definition.

## Finding regressions automatically

Begin with a simple, testable comparison. All thresholds below are provisional. Keep the underlying rankings available even if a rule stays silent.

1. For a known operation, compare complete five-minute buckets to a named healthy period or the median of at least three comparable earlier buckets. Prefer the same traffic pattern, schedule, batch size and concurrency. Display the matched buckets. Without offered load, mark the comparison weaker because slow service can suppress completions.
2. Start a sustained regression investigation when cost per affected row rises at least 30% for three successive buckets with at least 100 affected rows each. Use cost per call for stable single-operation calls where row counts are misleading. Route rare calls and deadline violations through independent rules. An explicit service budget takes priority over percentage changes.
3. Rank by excess execution work at current volume. For example, 50,000 rows at 9 ms instead of 3 ms implies 300 additional execution seconds. The actual saving from a future change remains unknown. Show uncertainty when batch shape or parameter mix changes.
4. Compare the affected family with unrelated operations in the same interval. A slowdown concentrated on one growing index supports a local investigation. Unrelated writes slowing together alongside WAL sync waits supports a shared bottleneck. If both fit, show both. Do not assign a cause from synchronized graphs alone.
5. For gradual drift, keep a fixed healthy reference alongside the recent comparison. Plot cost per row against size across retained days. A moving baseline alone can hide a slow decline. Recalculate after a release or topology change and keep the original evidence separately.

## A · Inserts slow down as a UUID index grows

**Mechanism.** PostgreSQL updates individual B-tree pages. A full page may split and a split can propagate upward. Random keys can spread writes over many leaf pages. Time-ordered values tend to concentrate nearby writes. The index already has persistent storage, while shared buffers and the OS cache hold portions of it. The working set and access pattern matter more than whether its total size crosses a memory threshold. See [B-tree fill and splitting](https://www.postgresql.org/docs/18/sql-createindex.html#SQL-CREATEINDEX-STORAGE-PARAMETERS) and [PostgreSQL caching](https://www.postgresql.org/docs/18/runtime-config-resource.html).

**Start with the workload running now.** For 100–1,000 inserts, compare how many original leaf pages received writes and how concentrated those writes were. A few concentrated pages can split repeatedly. Widely scattered writes can cause cache pressure without a single split. See the [short B-tree experiment](btree.md) for what needs WAL inspection, how to measure logging overhead and what ordinary privileges still allow.

**Detect the general problem even with unknown keys.**

1. Compare equivalent write-heavy windows as the table grows. Match batch size, insert/update mix, conflict rate, active clients, maintenance and checkpoint activity. For an identified insert family compare elapsed time, blocks read, dirtied blocks, WAL and rows per call. Normalize by affected row only when meaningful. Fewer completed inserts alone can mean less demand.
2. For each large B-tree compare size, buffer reads, hits and growth. On an insert-dominated table, rising index reads per table insert can prioritize an investigation. Concurrent lookups, foreign-key checks and vacuum can contribute. On mixed workloads show separate rates. Never infer a split count or per-index write latency from these counters.
3. Check the **leading key** and actual generator. A UUID type proves nothing about ordering. A default is a hint because clients can supply IDs. Ask for application confirmation. A composite index beginning with tenant ID behaves differently from one beginning with UUID. No scan of customer data to infer randomness.
4. Ask what else moved. Lock waits, duplicate conflicts, WAL syncs, checkpoint full-page images, extra indexes, replica acknowledgement, CPU throttling or storage contention can explain the same symptom. If lock waits dominate, investigate the blocking transaction first.

A useful finding would read **“Insert time rose from 3 to 9 ms per row at similar offered load. Primary-key buffer reads per insert rose from 0.1 to 0.8. The application confirms random leading keys. Test key locality and cache pressure.”** Show the comparison window and missing system evidence. Without history, report current activity and offer an immediate, matched comparison in a controlled environment.

**Verify.** Compare random UUIDv4 and [time-ordered UUIDv7](https://www.postgresql.org/docs/18/functions-uuid.html) on equivalent fixtures. Test mixed old/new keys separately. Switching generators on an existing v4 index can concentrate new keys in a narrow interior range. The existing random keys can extend far beyond that range. Vary writer concurrency to detect a newly hot page. Include client-side generator cost, clock skew and timestamp disclosure in any adoption review. No automatic primary-key migration.

Optional, separately authorized [pgstatindex](https://www.postgresql.org/docs/18/pgstattuple.html) in a quiet lab can compare average leaf density and fragmentation. It reads pages, has real cost and cannot reconstruct historical splits. Keep it out of periodic polling.

## B · Twelve indexes, changed reads and rising write cost

Give an index-heavy table a review even when the ratio of index bytes to table bytes is small. A wide row can hide many narrow indexes. Start with **ten or more physical indexes on a write-active leaf** as a configurable inventory filter. Also surface smaller sets with overlap or measured write regression. Display “15 indexes on 20 columns” as context only. Avoid a universal index-to-column rule.

Rank candidates by observable dimensions side by side. Show write volume, insert and non-HOT update rates, affected indexed columns if known, space, low-use history, query dependencies and overlap. Inserts maintain qualifying indexes. Partial predicates, expressions, included columns and [HOT eligibility](https://www.postgresql.org/docs/18/storage-hot.html) change the cost. Deletes can leave work for vacuum. Avoid multiplying total writes by index count and calling the result measured work.

**Start with stale or overlapping indexes.** Apply [protection and coverage rules](diagnostics.md) before considering any change. An index used once for a critical lookup or a monthly cleanup can justify its cost. Confirm application releases, replica reads and the relevant business cycle. Unknown coverage blocks a retirement conclusion. Group by original definition and lifespan so a recreated index does not inherit months of apparent disuse.

**Then test consolidation, even when every index gets used.** Consider three indexes on orders.

| Index | Query served | What a smaller set must preserve |
| --- | --- | --- |
| A · customer | Point and range lookups | Cheap frequent lookups. A narrow index may fit memory better. |
| B · customer, created time descending | Latest orders per customer | Ordered retrieval with early stop. May serve A's queries too. |
| C · customer, status, created time descending | Latest open orders | Efficient lookup when open orders are rare. B may need to filter many rows. |

Compare A+B+C with B+C first, then B alone if status filtering remains acceptable. C alone may lose the desired ordering when status is unspecified. Compare both typical and very large customers. Check key direction, null ordering, partial predicates, index-only coverage, collation and operator classes. Follow [multicolumn B-tree semantics](https://www.postgresql.org/docs/18/indexes-multicolumn.html) for the actual server version. A shared prefix is only a reason to run the test.

An optional later [HypoPG](https://github.com/HypoPG/hypopg) session in staging can hide existing indexes or model new ones to screen alternatives. Planner costs cannot predict milliseconds or measure saved write work. Test the surviving sets with real indexes on disposable copies. Include a plan for restoring the original set and its build time in any advisory.

### Deciding whether a trade-off is worthwhile

Let the operator define the critical reads and limits before comparing. Hold the request mix and offered rate constant. Then run a separate capacity test. The following example uses client p95 from the workload driver and a separate sustained-throughput test.

| Index set | Write capacity | Latest orders p95, budget 20 ms | Open orders p95, budget 50 ms | Decision |
| --- | ---: | ---: | ---: | --- |
| A+B+C | 4,000/s | 9 ms | 16 ms | Baseline |
| B+C | 4,600/s | 11 ms | 17 ms | Candidate, 15% more writes/s within both budgets |
| B | 5,200/s | 13 ms | 140 ms | Reject for this workload |

Also check failure rate, queue growth, CPU, storage, WAL per committed business operation and all protected paths. Discard alternatives worse on every relevant dimension. If the read budgets, traffic coverage or percentile source are missing, present the frontier of trade-offs and name the missing test. Never substitute mean latency for a tail-latency target.

For less obvious alternatives, check the [nine OLTP playbooks](patterns.md), especially changes in HOT updates and heap visits after a covering index is added.

## C · A slow join or a very frequent lookup

Show a dedicated rare-query list even when the default mean ranking requires 20 calls. A 40 s join once in ten hours can break a report deadline. A 3 ms lookup at 100 calls/s consumes 10,800 execution seconds over the same period. Neither deserves to disappear. A slow call embedded in many fast calls with the same fingerprint may still be invisible in the mean.

For a linked join plan, identify repeated inner scans, large filter losses, estimate errors, sort spills and join fan-out. Check whether a selective join or filter key has a compatible access path. Test realistic parameter values, stale statistics, casts and row counts before proposing an index. A full scan feeding a broad hash join can be the correct choice. For a very frequent query, test batching or eliminating redundant calls alongside indexing. Verify the effect on both the read path and its table's writes.
