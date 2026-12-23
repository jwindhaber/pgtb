---
topic: "How much history fits, and which storage model fits it?"
tags: [SQLite, DuckDB, Parquet, Iceberg, S3, retention, rollup]
basis: literature-and-inference
local_trials: none
---

# How much history fits, and which storage model fits it?

[Research index](../README.md) · [Investigations](../checks.md) · [Sources](../sources.md) · [Experiment record](../experiments/README.md)

See [agent investigations](agent-access.md) for why retaining nonleaders, stable source versions and additive components matters when the next question is unknown.

See [Monty and DuckDB](monty.md) for running new analyses on large published slices and the limits of coarse rollups.

## HIST-01 · The independent variable is changed identities

For a fixed cadence, daily detail rows approximately equal changed keys per tick × 86,400 / tick seconds. Hourly summaries scale with **distinct keys per hour**. A billion-row table accessed through five stable query shapes may need less query history than a tiny database with high fingerprint churn.

| Changed keys every 30 s | Rows per day | One detail day at 200 B/row | 35 days hourly if the same keys recur |
| --- | --- | --- | --- |
| 50 | 144,000 | 27 MiB | 8 MiB |
| 500 | 1,440,000 | 275 MiB | 80 MiB |
| 5,000 | 14,400,000 | 2.68 GiB | 801 MiB |

Derived estimates. At 500 per tick but 5,000 per hour, these tiers total about 1.05 GiB before other sources, scratch, dictionary and journal space. The assumed 200 bytes includes indexes and has no benchmark behind it. The 500 case averages about 17 rows/s but arrives in bursts. A slow retrospective scan can matter more than append speed.

## HIST-02 · Resolution and recoverability

Store interval identities, scope, elapsed time, numerator and denominator, completeness and source generation. Recompute weighted statistics, retain nonleaders and record evidence of observed quiet periods. Preserve large integers through subtraction. See [SQLite numeric precision](https://www.sqlite.org/floatingpoint.html) and [SQLite aggregation and overflow](https://www.sqlite.org/lang_aggfunc.html). Publish summary and watermark together. A range uses either summary or detail for each covered interval. Once summarized, unknown partial edges and discarded distributions cannot be recovered.

| Choice | Advantage and constraint | Evidence |
| --- | --- | --- |
| Rotated files | Simple sequential replay. Range indexing, recovery boundaries and schema migration become application concerns. | Compare with [SQLite deployment fit](https://www.sqlite.org/whentouse.html) |
| SQLite | Local ACID commits and indexed lookups. WAL mode needs same-host shared memory and compatible filesystem locking. A live copy needs a consistent backup. Free pages can stay allocated. | [SQLite write-ahead logging](https://www.sqlite.org/wal.html) · [SQLite online backup](https://www.sqlite.org/backup.html) · [SQLite auto-vacuum](https://www.sqlite.org/pragma.html#pragma_auto_vacuum) |
| Embedded DuckDB | Analytical scans, native library through Rust. Check concurrent access under the exact embedded process model and bound memory and spills separately. | [DuckDB Rust client](https://duckdb.org/docs/current/clients/rust/overview) · [DuckDB concurrency](https://duckdb.org/docs/current/connect/concurrency) · [DuckDB memory limits](https://duckdb.org/docs/current/guides/performance/oom) |
| Parquet | Closed, selective column reads from independent readers. Publication, file sizing and a durable live tail remain separate concerns. | [Apache Parquet overview](https://parquet.apache.org/docs/overview/) · [DuckDB Parquet reads](https://duckdb.org/docs/stable/data/parquet/overview) · [Rust ArrowWriter](https://docs.rs/parquet/latest/parquet/arrow/arrow_writer/struct.ArrowWriter.html) |
| S3 with DuckDB | Direct object access without a dedicated query server. Range reads, extension packaging, permissions, many tiny objects and request costs matter. | [DuckDB S3 access](https://duckdb.org/docs/current/core_extensions/httpfs/s3api) · [DuckDB HTTP range reads](https://duckdb.org/docs/lts/core_extensions/httpfs/https) · [DuckDB extension installation](https://duckdb.org/docs/stable/extensions/installing_extensions) |
| Iceberg | Catalog commits, snapshots and multiple writers. DuckDB's documented write path needs an attached catalog. Retention and compaction need owners. | [Iceberg snapshot reliability](https://iceberg.apache.org/docs/latest/reliability/) · [DuckDB Iceberg writer](https://duckdb.org/docs/current/core_extensions/iceberg/writing) · [Iceberg maintenance](https://iceberg.apache.org/docs/latest/maintenance/) |

**Publication inference.** [S3 consistency](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html#ConsistencyModel) concerns individual keys. For a multi-object batch, immutable data plus a manifest published last can give readers a complete set. Include exact keys, schema, dictionary, coverage and checksums. Use [S3 conditional writes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html), compare an existing manifest on retry and advance the durable watermark only after verification. Readers pin manifests and deduplicate by interval ID. Expire files only when no live manifest needs them. A lost ephemeral spool loses unpublished history during a network outage. Avoid treating an object mount as a live SQLite WAL filesystem.

**Proposed comparison.** Generate synthetic identity churn without increasing the PostgreSQL data set. Compare bytes by family, ingest deadlines, crash recovery, long-reader interference, report time, temporary disk, binary size and offline startup. Interrupt a summary publish, upload and acknowledgement. Reject a design that double counts after recovery. See [storage options](../../docs/storage.md) and [architecture](../../docs/architecture.md).
