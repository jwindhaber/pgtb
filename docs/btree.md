# Can 100–1,000 inserts reveal a B-tree problem?

[Plan](README.md) · [OLTP investigations](oltp.md) · [Lab experiments](validation.md)

**Sometimes they can reveal scattered writes, even when no page splits occur.** A short capture can count physical split events for a specific logged index with additional privileges. On its own it cannot establish that UUIDs are random, that a split caused a slow request, or that changing the key will help. Separate three questions in the report.

| Question | Strongest evidence proposed | Limit |
|---|---|---|
| How are keys generated? | Application confirmation and a controlled workload manifest. Inspect the leading key, sort direction, operator class and default. | UUID type and a default generator are only hints. Clients can supply keys, and tenant prefixes change locality. |
| Where did writes land? | Count original target leaf blocks and splits in a short, bounded WAL range. | This measures physical index activity across writers. A small or recently rebuilt tree may reveal little. |
| Did this hurt the workload? | Repeated matched comparisons of write latency, throughput, buffer reads, WAL and relevant reads. | A split is normal [B-tree maintenance](https://www.postgresql.org/docs/18/btree.html). Internal pages can also split. |

## What the normal observer should do

Use the [standard measurement rules](measurement.md). Show index size and buffer reads/hits, table insert and update deltas, and any verified insert workload's elapsed time, rows, WAL and dirtied blocks. Show actual sample sizes. Ordinary [index statistics](https://www.postgresql.org/docs/19/monitoring-stats.html) lack per-index write and split counters. A growth of two pages cannot be converted into two splits. Concurrent reads and page reuse complicate interpretation.

For short tests, use the driver's successful insert count. In production, a change in table insert statistics is an approximate trigger, subject to delayed updates and concurrent work. Stop on the time or resource limit even if the target count was missed. Label sparse evidence **inconclusive**. Never invent individual calls from batched statements.

Do not sample customer IDs by default. In a controlled fixture, tally UUID versions at the generator and compare key order with dispatch order. [PostgreSQL 18](https://www.postgresql.org/docs/18/functions-uuid.html) adds native UUIDv7 generation. Version bits alone cannot establish insertion order, especially with concurrent clients, retries, clock differences or imported records.

## Optional diagnostic for a selected index

Start in the lab. Accept an operator-supplied aggregate first. After qualification, offer the same diagnostic as a [one-off TUI action](live-controls.md) during a running capture. Use a separate operator session and return only aggregates. PostgreSQL [16](https://www.postgresql.org/docs/16/pgwalinspect.html), [17](https://www.postgresql.org/docs/17/pgwalinspect.html), [18](https://www.postgresql.org/docs/18/pgwalinspect.html) and [19](https://www.postgresql.org/docs/19/pgwalinspect.html) document `pg_walinspect` with structured WAL block references. Check the installed function signature. Access defaults to superusers and members of `pg_read_server_files`. A direct function grant can expose cluster-wide data, including other databases. Keep both privileges out of the routine observer. Installation and use are distinct decisions. Never install automatically, enable from a ConfigMap or resume a probe on reconnect.

1. **Identify the physical target.** Choose one valid permanent B-tree on the primary. Resolve each physical partition index separately. Record index OID, definition, database OID, effective tablespace (resolve [zero to the database default](https://www.postgresql.org/docs/18/catalog-pg-class.html)) and [`pg_relation_filenode`](https://www.postgresql.org/docs/18/functions-admin.html). Reject ambiguous mappings, rewrites, reindexing, failover or timeline changes. Recheck at both boundaries and before analysis.
2. **Bracket the work.** Take [WAL insertion locations](https://www.postgresql.org/docs/18/functions-admin.html) immediately before and after the batch. Wait briefly for the flush position to cover the end. Use the same primary and timeline. Reject missing or recycled WAL, incomplete ranges or excessive WAL volume. Never force a checkpoint, retain WAL with a slot or follow an unbounded stream.
3. **Bound cost before scanning.** Initial lab limits might be 60 seconds of workload, 16 MiB of **cluster-wide** WAL and a five-second analysis timeout. Test and revise these limits. Call `pg_get_wal_block_info(start_lsn, end_lsn, false)` once. The false argument omits block payloads. The [function materializes results](https://doxygen.postgresql.org/pg__walinspect_8c_source.html), so filtering on an index or adding a row limit does not cap scanning, CPU, memory or temporary I/O. Aggregate on the server. Export no raw records, descriptions, page images, keys or transaction IDs.
4. **Count records once.** Match `Btree`, main fork, tablespace, database and filenode. Group all block references by record start LSN. Count distinct `SPLIT_L` and `SPLIT_R` records. The suffix identifies the inserted item's side after splitting. Either variant can occur away from the right edge. Exclude `INSERT_POST` from page splits since it concerns a posting list.
5. **Validate the record layout.** In [16](https://raw.githubusercontent.com/postgres/postgres/REL_16_STABLE/src/include/access/nbtxlog.h) and [18](https://raw.githubusercontent.com/postgres/postgres/REL_18_STABLE/src/include/access/nbtxlog.h), block ID 0 is the original page and 1 is the new right page. ID 2 identifies a pre-existing right sibling, hence a non-rightmost split. ID 3 marks an internal split. Cross-check against [the record description's level](https://raw.githubusercontent.com/postgres/postgres/REL_18_STABLE/src/backend/access/rmgrdesc/nbtdesc.c), with zero denoting a leaf. Treat this as a version-specific implementation detail. Require passing fixtures for each major before enabling derived labels. Suppress unsupported classifications and report unclassified events.
6. **Measure scatter.** For `INSERT_LEAF`, `INSERT_POST` and confirmed leaf splits use the original block number from ID 0 once per event. Show event count, number of distinct target blocks and percentage targeting the busiest block. Compare equal-length event samples on equally sized trees. Separately report leaf, non-rightmost leaf and internal split counts. These events can include updates and aborted work. Only normalize per 1,000 confirmed inserts in an isolated insert-only test.
7. **Measure logging work.** For [block-level results](https://www.postgresql.org/docs/18/pgwalinspect.html), sum `record_length` **once per distinct record** for B-tree operations referencing this index. Show the subset for splits. Sum `block_fpi_length` separately over matching block references as image bytes already included in record lengths. A single split with three references is still one record. Keep mixed-object or ambiguous records separate. Exclude unrelated WAL and avoid adding these counts to statement or instance totals. These are associated WAL bytes. They cannot establish disk flushes, physical write latency, CPU time or RAM consumed by this index.

### Interpreting scatter, splits and resource use together

| Short observation | What to investigate next |
| --- | --- |
| Many original pages, few splits | Poor locality is possible even with spare leaf space. Compare cache misses and latency in a second matched batch. |
| Few original pages, many edge splits | Ordered growth can be normal. Compare writer concurrency and contention before treating splits as harmful. |
| Many interior splits and large split records | Check key distribution, recent rebuild, fillfactor and remaining leaf space. Separate checkpoint-related image volume. |
| Similar scatter but much higher CPU or latency | Check the other indexes, conflict handling, lock chains, storage and replication. Avoid assigning the difference to the primary key. |

Compute concentration over equal event counts. Distinct blocks alone depend on the starting number of leaves. A hot prefix followed by a quiet period can also disappear in a whole-run average. Show consecutive equal-sized batches when possible. Keep counts and uncertainty visible instead of a universal split threshold.

**Illustrative result.** “500 leaf insertion events targeted 184 original pages. The busiest page received 2%. No leaf splits were recorded. The matched ordered run targeted four pages. Compare read pressure and insert latency before changing keys.” A descending index or a narrow interior range can show concentrated writes with non-rightmost splits.

## How to verify it

Use [BT-01 and BT-02](../knowledge/internals/btree-locality.md) to test whether splits and short-term page reuse tell different stories. Compare consecutive groups of 50 leaf inserts as well as the entire batch. Two arrival orders can visit the same pages overall while differing in how quickly each page is revisited.

Use the [bounded Docker fixture](validation.md). Prefill via inserts and compare batches of 100, 500 and 1,000 at matched starting sizes. Repeat with fresh equivalent fixtures and alternate test order. Compare UUIDv4, UUIDv7 and switching to v7 on a populated v4 tree. Include identical keys dispatched in sorted versus shuffled order to isolate arrival order. Hold payload, index set, fillfactor, concurrency, cache preparation, checkpoint conditions and transaction size constant. Repeat separately with multiple writers.

Cross-check split totals against [`pg_waldump`](https://www.postgresql.org/docs/18/pgwaldump.html) on the same saved lab WAL range filtered by relation and resource manager. Include unrelated index traffic, an aborted transaction, zero splits, an internal split, a replaced filenode, denied access and a byte-budget refusal. Compare runs with and without inspection.

Optionally run [`pgstatindex` from pgstattuple](https://www.postgresql.org/docs/19/pgstattuple.html) outside timed tests on a quiet fixture. It reads the index page by page, can disturb caches and normally requires `pg_stat_scan_tables` or an explicit grant. Average leaf density and physical leaf disorder describe current structure. Neither reconstructs split history. Keep it out of routine polling.
