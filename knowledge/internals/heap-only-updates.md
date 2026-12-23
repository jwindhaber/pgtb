---
topic: Heap-only updates and covering indexes
postgresql: ["18"]
tags: [hot, include, pg_stat_all_tables]
---

# Can a covering index make writes more expensive?

[Research index](../README.md) · [Experiment record](../experiments/README.md)

**Source basis.** PostgreSQL's [heap-only update rules](https://www.postgresql.org/docs/18/storage-hot.html) require enough room on the original heap page and place restrictions on changes to indexed columns. Summarizing indexes have special treatment. An [included column](https://www.postgresql.org/docs/18/sql-createindex.html) is stored in the index even though it does not determine the B-tree search order.

## HOT-01 · Changing an included value

**Prediction, untested.** Changing a fixed-width value stored as an included column in a valid ordinary B-tree prevents a heap-only update, even when the successor version stays on the same heap page.

**Experiment.** Prepare two otherwise identical tables with spare heap space, a stable lookup key and two fixed-width payload columns. Use the same B-tree search key on both. Include the first payload column only on the treatment table. Keep triggers, other indexes and concurrent writers out of the fixture. Verify that every tested value really changes.

| Trial | What changes | Discriminating evidence |
| --- | --- | --- |
| Control | First payload on the table without the included column | Establish that HOT updates occur with this page layout. |
| Treatment | First payload on the covering-index table | Expect zero HOT updates even for same-page successors. |
| Alternative explanation | Second, unindexed payload on a fresh copy of the covering-index table | Check that the presence of the larger index alone does not eliminate HOT. |

In each trial use the same keys and update each row once. Check affected rows and pre/post heap block numbers from the fixture's [physical row locations](https://www.postgresql.org/docs/18/ddl-system-columns.html). Use stable application keys to pair rows. A same-page update alone cannot establish HOT. Independently sample [table statistics](https://www.postgresql.org/docs/18/monitoring-stats.html) before and after the batch, allowing time for statistics to settle outside a cached snapshot.

For complete comparable intervals, same-page non-HOT updates equal the change in total updates minus changes in HOT updates and new-page updates. Reject inconsistent readings. If every successor moves pages or neither control achieves HOT, the experiment fails to isolate the indexed-column effect.

**What could overturn it?** Reproducible HOT updates in the treatment after verifying index validity, changed values, isolated writers and counter boundaries would contradict HOT-01 under those conditions. Record the counterexample before revising the explanation. A latency change alone cannot validate this mechanism.

**Local results.** None. Measure WAL, write latency and the covering index's read benefit separately before drawing a workload conclusion.
