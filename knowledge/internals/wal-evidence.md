---
topic: "What can bounded WAL inspection establish about a B-tree?"
tags: [pg_walinspect, pg_waldump, split, LSN, FPI, UUID]
basis: literature-and-inference
local_trials: none
---

# What can bounded WAL inspection establish about a B-tree?

[Research index](../README.md) · [Investigations](../checks.md) · [Sources](../sources.md) · [Experiment record](../experiments/README.md)

## WAL-01 · A record can describe several blocks

**Documented.** [PG 18 · pgwalinspect](https://www.postgresql.org/docs/18/pgwalinspect.html) expands a WAL record to block references keyed by start LSN and block ID. One split with three references is still one split. Omitting block data suppresses payload fields. It does not bound the scan or make access to cluster-wide WAL low risk. Compare [PG 16 · pgwalinspect](https://www.postgresql.org/docs/16/pgwalinspect.html), [PG 17 · pgwalinspect](https://www.postgresql.org/docs/17/pgwalinspect.html), [PG 19 · pgwalinspect](https://www.postgresql.org/docs/19/pgwalinspect.html) and the [pg_walinspect implementation](https://doxygen.postgresql.org/pg__walinspect_8c_source.html) before relying on an installed signature.

**Scope before decoding.** A useful range has a known primary, timeline, verified start and flushed end, a fixed permanent physical B-tree and stable database, tablespace, main fork and filenode. Resolve the default tablespace from the database, and each physical partition separately. Recheck after the batch. A rewrite, reindex, missing WAL, recovery transition or mixed target invalidates attribution. See [PG 18 · catalog pg class](https://www.postgresql.org/docs/18/catalog-pg-class.html), [PG 18 · catalog pg database](https://www.postgresql.org/docs/18/catalog-pg-database.html) and [PG 18 · functions admin](https://www.postgresql.org/docs/18/functions-admin.html).

**Unit ledger.** Count distinct B-tree split record starts for the target. Sum record_length once per qualifying record. Sum block_fpi_length by matching reference as a component already in those records. Avoid assigning the whole length of a mixed-object record to one relation. Other WAL, statement totals and instance totals can include overlapping bytes. No such tally directly measures physical writes, RAM, CPU or flush latency.

## WAL-02 · Event classification depends on the build

The [PG16 layout](https://raw.githubusercontent.com/postgres/postgres/REL_16_STABLE/src/include/access/nbtxlog.h), [PG18 layout](https://raw.githubusercontent.com/postgres/postgres/REL_18_STABLE/src/include/access/nbtxlog.h) and [PG18 descriptions](https://raw.githubusercontent.com/postgres/postgres/REL_18_STABLE/src/backend/access/rmgrdesc/nbtdesc.c) suggest the following decoder checks. They are implementation details pending a matching fixture for each major.

- SPLIT_L and SPLIT_R describe which side receives the incoming item. Either can occur in the interior. INSERT_POST represents work involving a posting list and does not itself count as a page split.
- For a verified split layout, reference 0 identifies the original page and 1 the new page. A pre-existing right sibling at 2 indicates a non-rightmost split. Check the internal-page child reference at 3 against the decoded level. Level zero denotes a leaf. Unknown variants belong in an unclassified count.
- For validated leaf insert and leaf split events, count the original target once per event. Compare distinct targets in equal consecutive groups and the busiest target's share. Include updates and aborted work as possible confounders. Normalize by confirmed inserts only in an isolated insert workload.

**Proposed test.** Use saved fixture WAL and [PG 18 · pgwaldump](https://www.postgresql.org/docs/18/pgwaldump.html) alongside block inspection. Both rely on the same WAL. Verify a known split, an unrelated index, zero splits, an internal page, a repeated reference, an aborted transaction and a replaced filenode. A missed positive control invalidates negative results. See [BT-01 and BT-02](btree-locality.md) and [checkpoint images](../investigations/oltp.md#p06).

**Exposure and budget.** Prefer sanitized operator aggregates. Default access includes powerful server roles. A separate operator investigation needs explicit scope and a short time and cluster-wide byte budget before inspection. The [planning experiment](../../docs/btree.md) suggests 16 MiB and five seconds for initial lab qualification. These are provisional limits. A downstream row limit does not bound the function's work. Keep raw WAL, descriptions, identifiers, payloads and transaction IDs outside this wiki.
