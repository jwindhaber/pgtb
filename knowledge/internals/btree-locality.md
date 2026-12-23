---
topic: B-tree insertion locality and page splits
postgresql: ["18"]
tags: [uuid, btree, pg_walinspect, pg_waldump]
---

# Do scattered inserts imply page splits?

[Research index](../README.md) · [Experiment record](../experiments/README.md)

**Source basis.** [B-tree fillfactor and page splitting](https://www.postgresql.org/docs/18/sql-createindex.html) explain why a page's free space matters. [UUIDv7](https://www.postgresql.org/docs/18/functions-uuid.html) encodes time. The order in which clients deliver keys can still vary. Index keys already present also affect where new keys land.

## BT-01 · Scattered writes without splits

**Prediction, untested.** A batch can insert into many different leaves of an existing B-tree while triggering zero leaf splits if the receiving pages have sufficient space.

**Experiment.** In a disposable PostgreSQL 18 fixture build a unique B-tree over spaced synthetic UUID keys, leaving room between existing key values and free space on the pages. Use one writer. On equivalent copies, insert 100 distinct values spread across the existing key range and 100 values in a narrow range. For this demonstration, define spread as at least 20 distinct original target leaves among 100 verified leaf insert events. This threshold is an experimental criterion only.

- Check the physical index, timeline and WAL range. Use [pg_waldump](https://www.postgresql.org/docs/18/pgwaldump.html) on saved lab WAL to inspect records for that relation and compare with [pg_walinspect](https://www.postgresql.org/docs/18/pgwalinspect.html) block references. Count a split once per record start LSN. A record can reference several blocks. The two readers share the WAL as their underlying evidence.
- Validate the original-page mapping and leaf level against the [PostgreSQL 18 B-tree record layout](https://raw.githubusercontent.com/postgres/postgres/REL_18_STABLE/src/include/access/nbtxlog.h) before classifying. Run a separate positive control with enough inserts into a full range to observe at least one independently confirmed split. If detection fails, a reported zero is inconclusive.
- One confirmed dispersed batch with zero splits is a counterexample to the universal assertion that dispersion always causes a split. Failing to produce such a batch leaves the existence question open. A small tree, missing WAL, concurrent writers or uncertain decoding can invalidate this experiment.

**Local results.** None. Keep WAL within the isolated lab. Record sanitized event counts, verification methods and exclusions.

## BT-02 · Key arrival order and short-term reuse

**Prediction, untested.** For the same broad set of keys, sorted arrival may concentrate consecutive writes more than shuffled arrival. Counting distinct targets over the *entire* batch can hide this difference. The same set of keys may ultimately visit much the same set of leaves in both runs.

**Experiment.** Recreate the same prefilled tree before each run. Insert 1,000 identical pre-generated keys in sorted or seeded shuffled order. Hold transaction size, payload, writer count, fillfactor and warm-up constant. Compare distinct target pages in successive groups of 50 leaf events and the fraction of successive writes to the same original page. Repeat in alternating order. Also report whole-batch counts and splits. Reject the directional prediction for the tested setup if reliable repeated measurements show the opposite. If the tree fits on one page, the control cannot distinguish the two orders.

Measure elapsed time, latency and resource usage separately. A difference in page reuse does not establish a performance improvement. A generator comparison such as UUIDv4 versus UUIDv7 changes more than arrival order and deserves its own experiment.

**Local results.** None.
