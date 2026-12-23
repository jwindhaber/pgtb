---
topic: "What makes two samples comparable?"
tags: [delta, stats_since, dealloc, pg_stat_statements, pg_stat_activity, weighted-mean]
basis: literature-and-inference
local_trials: none
---

# What makes two samples comparable?

[Research index](../README.md) · [Investigations](../checks.md) · [Sources](../sources.md) · [Experiment record](../experiments/README.md)

**Scope.** PostgreSQL cumulative statistics, with PG18 as the reference. The arithmetic below is derived. The gap policy is conservative. See [PG 18 · monitoring stats](https://www.postgresql.org/docs/18/monitoring-stats.html) and [PG 18 · pgstatstatements](https://www.postgresql.org/docs/18/pgstatstatements.html), plus [version differences](compatibility.md).

## DELTA-01 · Identity comes before subtraction

Compare a counter only across the same server lifetime, database, object lifetime, units, visibility and tracking mode. A service endpoint can survive failover. A relation name can survive a replacement. A query ID can recur under multiple roles. For statements the comparison key inside a server segment is database OID, user OID, query ID and top-level flag. Never collapse masked IDs into a synthetic fingerprint. An explicitly identified observer role can be excluded from a ranking. Database totals still contain its work.

- **Cumulative** · Calls, total execution time, block reads, updates and WAL bytes. Subtract exact counts before any unit conversion that loses precision.
- **Instantaneous** · Active clients, current size, age, estimated live or dead tuples. A difference may describe change but does not count intervening events.
- **Observed events** · Wait samples catch what is visible at a tick. A five-second sample can miss many completed 20 ms operations. A completion counter may book a long statement entirely after the selected interval starts.

Use separate short snapshots and account for statistics flush delay. Record both wall-clock boundaries and actual elapsed duration. Repeated reads in a transaction may reuse cached statistics. A read spanning multiple views is not necessarily simultaneous.

| Boundary | Defensible treatment |
| --- | --- |
| New connection with uncertain instance, changed postmaster start, recovery role or database OID | Preserve old history. Start a fresh baseline. |
| Source reset, decreased cumulative count, changed entry epoch or replacement | Suppress that comparison. Do not repair with zero or the new absolute value. |
| New entry | Count from zero only with a proven new lifetime, or complete prior absence and no evidence of eviction, reset or visibility change. Otherwise wait. |
| Increased deallocation count | Instance-wide loss is possible. Compare surviving identities only with verified continuity. A spike could originate in another database. |
| Timed-out or partial scan, pause or hidden rows | Preserve the gap and baseline on return. Do not infer low use from omitted keys. |
| Cadence change only | Divide by actual elapsed time. Keep a straddling interval once in a combined window. Exclude it from strict before/after windows unless split by an actual sample. |

Bracket long statement scans with reset and eviction metadata. A reset followed by rapid regrowth can still evade detection without entry epochs. A rising count alone cannot guarantee continuity.

## DELTA-02 · Which denominator answers the question?

For comparable whole intervals, pool numerators and denominators before division. Deduplicate elapsed time across keys. A zero denominator yields an undefined ratio. Do not scale partial boundary intervals into imaginary observations.

| Question | Calculation | Common mistake |
| --- | --- | --- |
| Call frequency over the capture | Sum call deltas / covered seconds, including known quiet time | Dividing by only the active ticks |
| Average execution | Sum execution ms / sum calls | Subtracting lifetime averages or averaging interval means |
| Planning cost | Sum plan ms / sum plans | Treating each execution as a fresh plan |
| Workload share | Statement execution ms / captured top-level execution ms for the same scope | Adding nested work twice or dividing by wall time |
| Average cores | Compatible user plus system CPU seconds / covered seconds | Assigning pod CPU to statements by elapsed share |
| Shared buffer miss fraction | Reads / (hits + reads), same source and scope | Assuming a physical disk access |
| Mean active clients | Sum of sample counts times represented seconds / covered seconds | Giving a faster sampling period greater influence |

Example arithmetic. Twenty calls take 1,200 ms and another 80 take 800 ms. The combined mean is **20 ms**. Averaging the two means gives 35 ms. One hundred calls over a minute average 1.67/s. No percentile can be recovered from these totals. A statement ranked eleventh in every local window can win overall if the ten leaders rotate.

For [activity and waits](https://www.postgresql.org/docs/18/monitoring-stats.html#MONITORING-PG-STAT-ACTIVITY-VIEW), cap each sample's representation at its scheduled interval, clip at gaps and changes, and include valid quiet ticks. Keep parallel workers separate from active clients. Two clients for five minutes and six for five minutes average four even if the second period samples five times faster. A null wait gives no proof of CPU activity.

**Counterexample to full-window coverage.** A ten-minute observation contains two separate two-minute runs of a source. The 240 comparable calls imply 1/s over four minutes. The other six minutes are unknown. A display filter does not change this. See [live policy](../systems/observer.md).

**Proposed checks.** Predict exact totals for synthetic uneven ticks, a rotating leader, reset followed by regrowth, a missing final poll and a late delivery. Then compare a real client ledger with separate database reads including [rollbacks](statement-counters.md). Replay tests verify arithmetic only. Related [workload questions](../investigations/indexes.md) and [measurement plan](../../docs/measurement.md).
