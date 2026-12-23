# Storage decision · SQLite, DuckDB, Parquet and Iceberg

[Roadmap](README.md) · [Collector and local retention](architecture.md) · [Validation](validation.md)

**Recommendation for one database per pod.** Use SQLite for the live capture. Design the first data model so closed windows can be exported to ordinary Parquet. Add DuckDB to the reporting build when long-range analysis, S3 access or measured query cost justifies it. Adopt Iceberg if a shared catalog and managed table snapshots solve a concrete requirement. The initial local version needs no object store, catalog or extra database process.

**Separate decision for [open-ended investigations](agent-analysis.md).** Preserve every eligible identity in SQLite in step 1. Publish pinned Parquet slices in 1b and run DuckDB investigations in 2a, independently of live storage benchmarks. A short-lived published slice is useful even for small captures. Pin exact objects, schema, dictionaries, segment, coverage, revisions and imported inputs. Include all retained identities in scope. Keep original inputs, derived scratch, exported results and reusable recipes on distinct retention policies.

These choices can coexist. SQLite and DuckDB are embedded SQL engines. Parquet is a compressed columnar file format. Iceberg manages a set of data files, often Parquet, as a table with schema and snapshot metadata. S3 is where the objects can live.

## Do we have an analytics-sized workload?

**Count changing fingerprints, not application rows.** A database with 500 million orders executing five prepared statement shapes can generate less statement history than a small one with thousands of distinct shapes. A query running 100 times a second still contributes one changed counter row per sampling interval per identity. Different roles and top-level flags can increase that count.

At a 30-second interval there are 2,880 ticks per day. Assume a hypothetical 200 bytes per changed statement row including local indexes and the same size per hourly summary. These are illustrative sizing inputs. Actual storage and Parquet compression remain to be measured.

| Changed keys per tick | Detail rows/day | Detail/day | Hourly summaries for 35 days | Combined statement history |
| ---: | ---: | ---: | ---: | ---: |
| 50 | 144,000 | 27 MiB | 8 MiB | 35 MiB |
| 500 | 1.44 million | 275 MiB | 80 MiB | 355 MiB |
| 5,000 | 14.4 million | 2.68 GiB | 801 MiB | 3.46 GiB |

*Assumes the same identities recur throughout each hour. With 500 active per tick but 5,000 distinct per hour, the two tiers already need about 1.05 GiB. Retaining full detail for 35 days at 500 keys instead would be about 9.4 GiB.*

Also account for relation and index observations, blocker samples, coverage records, resource series, dictionaries, journal and export scratch. For example, 1,000 changed relation keys every minute add 1.44 million rows/day at a different row width. Estimate these separately from measured bytes and cardinality. A large catalog can dominate. Show the effective history horizon in the TUI and service status.

The 500-key case averages roughly 17 statement rows/s, delivered in bursts of 500. The harder workload may be scanning millions of records for a retrospective ranking while keeping collection responsive. A 15-minute live chart should use recent aggregates. A monthly comparison can use the hourly tier if its resolution is sufficient. The two questions that justify a different design are **whether the required detail fits** and **whether reports meet their latency and memory budgets**.

## Retention policy

Choose a policy in the continuous deployment profile. Ship **adaptive** in the example profile and require the effective policy at startup. The initial sizing targets are 24 hours of detail and 35 days of hourly summaries in 1 GiB of logical history. A bounded local capture has its own budget and is never aged out by service pruning.

| Policy | On local budget pressure |
| --- | --- |
| Adaptive | First remove the oldest detail covered by committed summaries. If necessary shorten the summary horizon next. Record lost coverage, warn immediately and reassess dependent findings. |
| Strict | Treat both configured horizons as minimums. Remove only eligible expired history. If a new interval cannot fit, suspend capture with a visible storage error before violating either minimum. |
| Archive | Move eligible detail to a verified, published archive before freeing it locally. Keep required summaries. Protect outstanding batches through outages and retries. Stop safely if the spool fills or protected history cannot fit. Requires a configured archive. |

All modes reserve physical headroom, preserve committed data on failure and report actual coverage by source, tier and location. A gap or a missing archive object is unknown. A prolonged reader or unsummarized backlog can force a safe stop even in adaptive mode. Account for investigation bundles, scratch, exports and journals separately. See [rollup and recovery rules](architecture.md#retention-must-fit-the-question).

## Options and deployment impact

| Design | Strength | Operational cost or constraint | Where it fits |
| --- | --- | --- | --- |
| SQLite on a private volume | Atomic interval commits, indexed lookup, recovery and simultaneous local readers in [WAL mode](https://www.sqlite.org/wal.html) | One writer, journal management, indexed rows and retention deletes. Use a single-host filesystem with correct locking. | Default local capture, live TUI and single-pod service |
| Native DuckDB file | Embedded analytical SQL, compressed columns, bulk ingestion and wide aggregations | Batch writes. With [normal embedded file access](https://duckdb.org/docs/current/connect/concurrency), keep reads and writes in the owning process while writing. A separate report command needs a snapshot, exported files or coordination. | Benchmark if local long scans dominate and the process model fits |
| DuckDB over plain Parquet | Local or S3 reads, independent readers, open output for other tools, selective [column and filter reads](https://duckdb.org/docs/stable/data/parquet/overview) | Buffering until files close, publication, retries, schema rules, file sizing and cleanup belong to PGTB. A live tail still needs a home. | Long detail retention, offline investigations, S3 archive |
| DuckDB over Iceberg tables | Snapshot-consistent table views, evolving schemas, shared ownership and [atomic commits](https://iceberg.apache.org/docs/latest/reliability/) | DuckDB's [Iceberg writes](https://duckdb.org/docs/current/core_extensions/iceberg/writing) require an attached catalog. Add catalog auth, permissions, compatibility testing and [maintenance](https://iceberg.apache.org/docs/latest/maintenance/). | Existing lakehouse, concurrent writers, several consuming engines or audited table versions |

Do not place a live SQLite or native DuckDB database file on an S3 filesystem mount. Use immutable, completed files for object storage. Iceberg is unnecessary for direct Parquet reads and cannot reconstruct fine-grained observations discarded before export.

## Rust packaging

- **Default collector.** Use `rusqlite` in the Rust binary. For optional archive export, a Rust [ArrowWriter](https://docs.rs/parquet/latest/parquet/arrow/arrow_writer/struct.ArrowWriter.html) can encode batches without shipping DuckDB in every pod. Measure encoding memory and CPU against polling deadlines. A separate export job can consume a consistent local snapshot if needed.
- **Analytics build of the same CLI.** The [DuckDB Rust client](https://duckdb.org/docs/current/clients/rust/overview) wraps the native library. It can compile a bundled copy or link a system copy. A reporting process can open an in-memory DuckDB connection and query files directly. No DuckDB server, Python runtime or JVM is required. Compare native build time, image size, cold start and peak memory on Windows and Linux.
- **S3-enabled reports.** DuckDB's [httpfs S3 support](https://duckdb.org/docs/current/core_extensions/httpfs/s3api) reads and writes objects. Parquet can use [range requests](https://duckdb.org/docs/lts/core_extensions/httpfs/https) to fetch relevant portions. Many tiny files or a broad scan can still create considerable request cost. Stage matching approved [extensions](https://duckdb.org/docs/stable/extensions/installing_extensions) for the chosen engine version and platform in the image. Verify disconnected startup. Keep catalog and cloud credentials out of captures.
- **Bound the reporter.** Limit its threads, memory and temporary spill directory independently. [DuckDB memory settings](https://duckdb.org/docs/current/guides/performance/oom) cannot cap every allocation. A separate reporting Job can isolate a heavy historical scan from the collector. Keep the same metric definitions and evidence rules in both readers.

## S3 design without Iceberg

1. **Collect locally.** Keep one durable writer per target. Export only committed, immutable intervals. Store a per-target export watermark. Workload measurement must continue through brief network outages.
2. **Batch by time and size.** Group by opaque target ID, schema version, fact family and UTC day. Sort within batches by time and key. Start with hourly publication or an earlier size cap. Tune against freshness and file counts. Avoid a partition per query or file per tick. Compact small batches only if measurements justify the extra rewrite and reader coordination.
3. **Publish coherently.** Use immutable object keys and a stable batch ID. Upload data, coverage, dictionary changes and segment metadata. Verify sizes and checksums, then publish a small manifest last with exact keys and interval bounds. [S3 atomicity is per key](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html#ConsistencyModel). Use [conditional creation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html), compare an existing manifest on retry, and advance the local watermark only after verification. Readers consume published manifests, never a wildcard over unfinished data.
4. **Read across tiers.** Pin the manifest set for a report. Use stable interval and source IDs to avoid counting both an uploaded interval and its local copy. Pick a single resolution per span. Preserve reset boundaries, missing coverage, identifier precision and units. Reject unsupported schema versions explicitly.
5. **Protect and expire.** Use workload identity and separate prefix-scoped writer and reader privileges. Encrypt storage and transport. Keep raw SQL and WAL payloads out. Monitor archive lag, failed uploads, pending bytes, request counts and egress. Expire complete batches coherently. Clean abandoned uploads after a grace period. A lifecycle policy must not delete files still referenced by a live manifest.

**Could a pod run without a PVC?** Yes, if losing unpublished observations on pod loss is acceptable. A bounded ephemeral spool can deliver sealed files directly to S3. With hourly publication the normal exposure approaches one hour and can grow during outages. Report the gap after restart. If archive durability is required, use a persistent spool, preserve unacknowledged batches and define a hard backlog limit. On exhaustion stop with a clear alarm or enter an explicitly selected lossy mode. Never silently prune pending required exports.

**When Iceberg pays off.** Revisit when several writers must coordinate, another team already operates a compatible REST catalog, or readers require table snapshots and schema evolution across engines. Verify supported writer operations, concurrent commit recovery, snapshot expiration, compaction and orphan cleanup. A snapshot of one table alone does not align multiple fact tables. Keep capture IDs and coverage metadata for cross-table reports.

## Decision experiment before adding dependencies

Benchmark identical synthetic captures with SQLite, batched native DuckDB and DuckDB reading sealed Parquet. Test local files first and add an S3-compatible endpoint only for the archive stage. Run the Iceberg variant only if a catalog is a real deployment candidate. No benchmark has been run yet.

- Compare a 15-minute top ten, 24-hour ranking, one fingerprint's history, a 35-day hourly comparison and an index-set investigation. Verify identical totals, gap labels, rankings and bounded numeric differences before comparing speed.
- Test stable and rotating fingerprints, high relation counts, cold and warm reads, simultaneous capture and reports, and a crash at each publication boundary. Use bounded chunks for projections. Label projected throughput and space separately from measured end-to-end results.
- Record p95 commit and report time, missed polls, CPU, peak memory, temporary space, physical bytes, artifact size and remote request volume. Initial goals to validate are a live refresh under 500 ms, a local daily report under 5 s and no extra missed polls during reporting on the agreed reference machine.
- Keep SQLite alone if it meets the targets and retention fits. Add Parquet for durable S3 storage or longer detail. Enable DuckDB for large scans when its benefit outweighs packaging and resource costs. Only the [adaptive policy](#retention-policy) permits shortening the requested history under pressure.
