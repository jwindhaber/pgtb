# Research change log

[Research index](README.md) · [Source register](sources.md) · [Maintenance](maintenance.md)

Append dated entries for imports, substantive conclusions, conflicts, corrections and evidence reviews. Record the affected IDs and link the run or source. A wiki edit is separate from a database experiment.

## 2026-12-22 · Initial synthesis

- Mapped [20 planning chapters](corpus.md) and retained the original PostgreSQL research notes and blank experiment record. The inherited claims are STAT-01, BT-01, BT-02, HOT-01, TUNE-01, TUNE-02, IDX-01, IDX-02 and FK-01.
- Imported the 187 distinct external link targets from the existing documents and research as R001–R187. Added four [wiki design sources](maintenance.md) as R188–R191. The register records URL provenance, including moving documentation. It does not certify every external page.
- Added [58 investigation sections](checks.md) with search terms, alternative explanations, comparison designs and related IDs. Added shared notes on statistics, version differences, plans, WAL, infrastructure, history, reporting and [experiment design](experiments/method.md).
- Reviewed selected version-sensitive details including [PG17 entry timestamps](https://www.postgresql.org/docs/17/pgstatstatements.html), [PG18 completed checkpoints](https://www.postgresql.org/docs/18/monitoring-stats.html), [PG19 lock waits](https://www.postgresql.org/docs/19/monitoring-stats.html), [PG19 plan counters](https://www.postgresql.org/docs/19/pgstatstatements.html) and [WAL reference multiplicity](https://www.postgresql.org/docs/18/pgwalinspect.html). No server build, extension or application was exercised.
- Retained uncertainty about UUID locality and RAM, the value of removing overlapping indexes, calculator assumptions and acceptable observer cost. [Priority questions](open-questions.md) link the first tests.
- Indexed [25 claims and methods](claims.md), including [search counts and space accounting](statistics/index-usage.md). Reviewed PG18 and PG19 scan counters and PG18 size functions. No local trial was performed.

## 2026-12-22 · Coverage audit and correction

- The initial directory listed 25 entries. Comparing headings back to the directory found [CONTROL-01](systems/observer.md) missing from the index. The earlier extraction limited prefix length to six letters. Added the existing section to the [directory](claims.md), bringing the total to 26, and updated the [integrity review](maintenance.md) to compare both directions.
- Matched the 20 planning chapters, all 58 check IDs, their metadata and headings, and the 11 [retrieval questions](open-questions.md) to local destinations. Added a [field lookup](statistics/fields.md) for literal PostgreSQL names and a [crosswalk](corpus.md) for the three historical session mockups. The Admin mockup contains the original 48 IDs. The later G and S groups exist in the research and planning catalogs.
- Reconciled all 187 initial link targets and four wiki-method references with their recorded origins. Every registered URL also appears in a wiki note outside the register. Spot-checked upstream details including I/O units, statement text omission, slot horizons and inspection privileges. The audit covers the recorded project materials and available conversation. It cannot certify uncited research, continued availability of every external page or runtime correctness.

## 2026-12-22 · Headless reporting research

Added [REPORT-03](systems/headless-reports.md) and R192–R200. Compared on-demand commands, temporary tunnels, scheduled delivery, snapshots and shared service access. Distinguished report parameters, ongoing collection settings and administrative authority. No implementation decision or runtime test.

## 2026-12-22 · Agent access to retained observations

Added [AGENT-01 through AGENT-03](systems/agent-access.md), [AGENT-04](experiments/agent-investigations.md) and R201–R217. Investigated real observability MCP servers, typed historical queries, CLI and agent transports, versioned evidence, scoped exports and independent evaluation. Report generation stays optional. The example is hypothetical. No application, model benchmark or database was run.

## 2026-12-22 · Code Mode research

Added [CODE-01 through CODE-03](systems/code-mode.md), [CODE-04 and CODE-05](experiments/code-mode.md) and R218–R236. Compared CLI scripts, direct tools, model-host execution, an isolated adapter and offline exports. Separated discovery savings from data reduction, authorization and data location. Checked the synthetic workload-mix arithmetic. No product decision, runtime benchmark or database experiment.

## 2026-12-23 · Monty and agent-defined investigations

Added [MONTY-01 through MONTY-04](systems/monty.md) and R237–R253. Reviewed release activity, contributor concentration, outside adoption, Rust worker limits, DuckDB isolation and cross-client reuse. A synthetic recurring-job example tests the distinction between a missing analytic and missing measurements. No package installation, runtime trial or product decision.

## 2026-12-23 · Open-ended analysis and recipe replay

Added [RECIPE-01 and RECIPE-02](systems/recipes.md), R254–R264 and the [analytical chapter](../docs/agent-analysis.md) to the planning crosswalk. The new direction prioritizes full Python and general DuckDB SQL, with Monty as an optional lighter runtime. Separated procedure, execution provenance and diagnostic promotion. The synthetic timing example is a proposed test only.

## 2026-12-23 · Why Monty exists

Added [MONTY-05](systems/monty.md) and R265–R272. Reviewed how Pydantic measured interpreter startup, command replay and warm execution. Distinguished interpreter snapshots from live external state and a reproducible procedure. No trial or change to the implementation plan.

## 2026-12-23 · Choosing an analytical framework

Added [FRAME-01 through FRAME-04](systems/analysis-frameworks.md) and R273–R307. Compared Jupyter kernels, native Python and marimo against open-ended authoring, shared sessions and independent replay. Reviewed existing MCP, Rust, notebook and orchestration options. The current research shortlist excludes Monty for general analysis. No product decision, installation or benchmark.

## 2026-12-23 · Remote human and agent access

Added [REMOTE-01 through REMOTE-04](systems/remote-access.md) and R308–R328. Compared client transports, report and recipe delivery, shared investigation IDs and service readiness under database failure. Recorded the accepted Jupyter, Python and optional marimo direction in [planning](../docs/agent-analysis.md). Remote interface choices were proposals at intake. No integration test performed.

## 2026-12-23 · Planning review

Updated the [crosswalk](corpus.md) for the prototype scope and repository mockups. Linked [REMOTE-01 and REMOTE-02](systems/remote-access.md) to the selected shared service and distinguished display freeze from pinning evidence. Existing R308–R328 cover the alternatives. No new external sources, database measurements or implementation verdicts.
