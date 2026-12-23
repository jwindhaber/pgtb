# Planning corpus and research crosswalk

[Research index](README.md) · [Source register](sources.md) · [Import log](log.md)

The original discussions mixed technical research, user examples and proposed product behavior. This map preserves the context of every planning chapter. Follow the research column for mechanisms, caveats and comparisons. Decisions, thresholds, mock data and workflow details stay with the associated plan.

| Planning chapter | Research extracted | Primary home |
| --- | --- | --- |
| [Roadmap](../docs/README.md) | Single database versus instance evidence and staged research questions | [Open questions](open-questions.md) |
| [First prototype](../docs/prototype.md) | Independent reference, comparable intervals and offline reproduction | [Statement accounting](statistics/statement-counters.md) and [intervals](statistics/intervals.md) |
| [Open-ended analysis and recipes](../docs/agent-analysis.md) | Agent access, general SQL, full Python, typed observations, saved programs, execution records and reproducibility | [Recipes](systems/recipes.md), [framework choices](systems/analysis-frameworks.md) and [Code Mode](systems/code-mode.md) |
| [Capability discovery](../docs/capabilities.md) | Built-ins, extension versions, permissions, fallback evidence | [Providers](statistics/providers.md) |
| [Measurement](../docs/measurement.md) | Identities, coverage, arithmetic, version-dependent units | [Intervals](statistics/intervals.md) and [compatibility](statistics/compatibility.md) |
| [Diagnostic criteria](../docs/diagnostics.md) | Ranking, usage, duplicate and invalid structures | [Index investigations](investigations/indexes.md) |
| [OLTP case studies](../docs/oltp.md) | Excess work, alternative index sets and protected reads | [Comparisons](systems/reporting.md) and [plan evidence](statistics/plan-evidence.md) |
| [B-tree deep dive](../docs/btree.md) | Locality, page splits and physical attribution | [BT experiments](internals/btree-locality.md) and [WAL](internals/wal-evidence.md) |
| [Concurrent transactions](../docs/patterns.md) | Blocking chains, HOT, foreign keys, checkpoint effects | [P series](investigations/oltp.md) |
| [Query investigations](../docs/query-patterns.md) | Estimates, order, partitioning and plan variants | [Q series](investigations/plans.md) |
| [Operational investigations](../docs/operations-patterns.md) | Maintenance, replication and server-role boundaries | [O series](investigations/operations.md) |
| [Client investigations](../docs/transaction-patterns.md) | Pooling, retries, locks, sequences and batching | [T series](investigations/transactions.md) |
| [Resource sizing](../docs/resources.md) | Pressure, attribution, capacity and representative peaks | [C series](investigations/resources.md) and [resource evidence](systems/resource-evidence.md) |
| [Static review](../docs/static-review.md) | Calculator assumptions and catalog inferences | [G series](investigations/settings.md) and [S series](investigations/schema.md) |
| [Check catalog](../docs/check-catalog.md) | Stable IDs, symptoms and distinguishing evidence | [All research entries](checks.md) |
| [Evidence map](../docs/evidence-map.md) | Signals shared across investigations and unavailable data | [Providers](statistics/providers.md) and [question routes](open-questions.md) |
| [Storage study](../docs/storage.md) | Data volume, tiering, embedded engines and S3 | [History](systems/history.md) |
| [Rust and deployment](../docs/architecture.md) | Asynchronous scheduling, durability and CNPG failover | [Observer constraints](systems/observer.md) and [remote access](systems/remote-access.md) |
| [Live controls](../docs/live-controls.md) | Generations, expiry, ConfigMap delivery | [CONTROL-01](systems/observer.md) |
| [Terminal and reports](../docs/experience.md) | K9s inspiration, query ranking, AWR comparisons | [Reporting](systems/reporting.md) |
| [Admin](../docs/admin.md) | Inventory, actual polling and analysis preferences | [Provider states](statistics/providers.md) |
| [Validation](../docs/validation.md) | Bounded experiments, independent verdicts and overhead | [Test method](experiments/method.md) |

## What came from experience

The reported improvement after changing UUID generation motivates [B01](investigations/indexes.md#b01). The explanation involving cache pressure remains a hypothesis. The example of twelve accumulating indexes motivates [D03](investigations/indexes.md#d03) and [D04](investigations/indexes.md#d04). Neither example includes independent traces, a reproducible baseline or a general index-count threshold. The requested Oracle-style comparison and K9s navigation are product preferences. They do not establish database behavior.

## Session mockups and their scope

The session originals are historical designs. Links below open the portable copies in the repository. The examples use fictional data. The [terminal plan](../docs/experience.md) records which parts of each sketch carry forward.

| Artifact | Research or design context | Where to continue |
| --- | --- | --- |
| [Layout comparison](../docs/mockups/pgtb-terminal.html) | Compared Workload first and Findings first. Workload first was selected. K9s inspired navigation and filtering. | [Terminal layout](../docs/experience.md) · [Reporting precedents](systems/reporting.md) |
| [Workload console](../docs/mockups/pgtb-workload-console.html) | Explored a compact query table, drill-downs, sorting, shortcuts and collection controls during an active capture. | [Live changes](../docs/live-controls.md) · [CONTROL-01](systems/observer.md) |
| [Admin](../docs/mockups/pgtb-admin.html) | Added PostgreSQL, Collection and Checks. The original 48 checks are joined by six settings reviews and four schema reviews in the repository copy. | [Admin](../docs/admin.md) · [Static review](../docs/static-review.md) · [Current research lookup](checks.md) |

## Where to find planning details

The fictional [static review](../docs/static-review.md) uses `orders_tenant`, `orders_tenant_time` and `orders_time` to illustrate [asymmetric overlap](schema/catalog-analysis.md), and `line_items.order_id` for the [child lookup question](investigations/oltp.md#p05). The [Admin example](../docs/admin.md) uses `orders_pkey` for [B01](investigations/indexes.md#b01). These names identify examples only. No observations of a real database are implied.

Keep CLI spelling, UI keys and acceptance targets in the plans. For `pgtb doctor` and `pgtb setup` see [capabilities](../docs/capabilities.md). For `pgtb review` see [static analysis](../docs/static-review.md). For `pgtb collect`, `pgtb tui`, `pgtb report` and the AWR-style report see [experience](../docs/experience.md). For `:admin checks B01` and the difference between installed, usable, active and enabled see [Admin](../docs/admin.md). The [field lookup](statistics/fields.md) points from PostgreSQL names to their evidence and limitations.
