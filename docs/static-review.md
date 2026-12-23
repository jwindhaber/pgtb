# Review a database before the first workload sample

[Plan](README.md) · [Check catalog](check-catalog.md) · [Admin](admin.md) · [Docker validation](validation.md)

**Proposed first experience.** Connect to one database, choose **Review now**, and get a read-only settings comparison and schema review. Stop there or start profiling the unanswered questions. No traffic, application SQL, statistics extension or privileged setup is required for the basic review. Catalog access and visibility still matter.

## What the operator sees

Illustrative PG18 results for a fictional store. The resource budget and concurrency are supplied by the operator. Values in the reference column are starting points for investigation.

```text
shop  /  primary  /  observer                 Review 10:03 UTC    No workload
8 Findings     [Review]  Workload            Scope  public     1 schema selected
PROFILE        OLTP    Linux    16 GiB limit    8 CPU    SSD    Data 1–3× RAM

SETTING                  EFFECTIVE     REFERENCE        NEXT QUESTION
shared_buffers             128 MiB         4 GiB        Dedicated budget? Restart
effective_cache_size         4 GiB        12 GiB        How much cache is available?
work_mem                    64 MiB        13 MiB        Check active operators
max_connections                300           300        Check pool totals and reserves

SCHEMA                   OBSERVATION                    INTERPRETATION
orders                   15 indexes / 20 columns        Inventory only
orders_tenant            Prefix of orders_tenant_time   Compare narrow reads
orders_time              Different leading key          Preserve global ordering
line_items.order_id      No simple leading path seen    Inspect parent operations

Enter Evidence    / Filter    9 Resources    0 Admin    Esc Back
```

Selecting `work_mem` shows why the reference was calculated, where the effective value came from and what would change the advice. Selecting an index shows **what would be lost** in search, ordering, coverage, integrity or dependency handling. A separate **Observe next** action previews the relevant collection sources and costs. It uses the existing [live controls](live-controls.md).

## Evidence and scope

| Label | Example | Permitted conclusion |
| --- | --- | --- |
| Catalog fact | An index has an included attribute. A setting has a pending restart. | Report the verified object, value, scope and snapshot time. |
| Structural candidate | An index matches a leading prefix. | Explain possible overlap, distinguishing features and a counterexample. |
| Profile estimate | A memory setting differs from a reference calculation. | Show assumptions, arithmetic and a controlled trial. A difference alone has no severity. |
| Measured impact | Representative reads stay within budget while writes improve in a controlled trial. | Link the separate experiment with conditions and limits. |

Keep confidence in the fact separate from confidence in the impact. Rank actionable conflicts first, then candidates with a concrete next check. Keep ratios and ordinary profile differences in the inventory until there is a reason to investigate. Never invent saved milliseconds, wasted bytes, utilization or a health score from counts.

## Configuration comparison

Use an explainable, versioned subset of the [PGTune research](../knowledge/configuration/pgtune.md). Calculate locally from explicit inputs. Preserve the upstream revision for reproducibility. Label deviations from that reference. Avoid sending any server metadata to an external calculator.

1. **Establish scope.** Collect the server major and allowlisted [pg_settings](https://www.postgresql.org/docs/18/view-pg-settings.html) values, implicit units, source, type, change context, pending restart and supported ranges or enums. Convert block units using reported sizes, keep automatic and inherited sentinels distinct, and compare normalized quantities. Never store the full settings dump, paths, command strings or arbitrary role options. Show session values as seen by this observer. Allowlisted role/database overrides, when visible, are separate evidence. An application can set its own session values.
2. **Ask for missing inputs.** Target OS, usable instance RAM, CPU quota, data and WAL storage classes, total data relative to RAM, workload and intended connection ceiling. Keep requests, limits and a smaller operator budget separate. Accept fractional CPU quotas without rounding up to a whole core. Distinguish max slots, pool server connections and expected concurrent active operations. Optional OLTP read/write mix guides which experiments to propose. A single observed database can be a small part of a shared server.
3. **Record provenance per field.** Mark database, operator, mapped infrastructure or explicit assumption, with timestamp and units. For Kubernetes use the actual PostgreSQL container identity. Never substitute PGTB's pod, the laptop, node RAM or a Kubernetes request for a limit. Never infer media speed from a PVC name. Resolve conflicts in the profile preview. If scope or a required input is unknown, withhold only the affected comparison. Label a user-entered hypothetical scenario separately.
4. **Compare like with like.** Show current value, origin, reference, assumptions, difference, interaction risks, action owner, change context and validation. Show the difference between restart-required and a restart already pending. Recompute dependent values when an input changes. Permit changing a scenario without rewriting the captured facts. Flag multi-database scope when the operator supplies only one application's demand.
5. **Leave changes to the owner.** No setting writes, restarts or generated apply script. [CloudNativePG](https://cloudnative-pg.io/docs/1.26/postgresql_conf/) users review eligible settings under `Cluster.spec.postgresql.parameters` against their deployed operator version. Fixed, unsupported or unverified choices stay out of proposed changes. Exclude replication, durability and startup-sensitive I/O method changes from automated suggestions.

### Six configuration reviews

- **G01 · Memory and cache.** Compare shared buffers and planner cache estimate to explicit RAM assumptions. Keep allocated and estimated memory separate. For a dedicated 16 GiB server, 4 GiB shared buffers is a test baseline. On a shared instance ask what budget actually belongs to PostgreSQL.
- **G02 · Operation and maintenance exposure.** Alongside the reference, show ordinary and peak scenarios. For example, 40 active processes each running one sort and one private hash with a multiplier of two and 64 MiB work memory model 7.5 GiB. Show shared buffers, maintenance workers and unmodeled backend, OS and cache headroom separately. Count participating workers once. Shared parallel hashes require a different model. This is a sensitivity calculation, never a hard bound or observed memory use.
- **G03 · Connection budget.** Deduct slots reserved for privileged roles. Sum known server-side pool limits across instances, other applications and maintenance demand under a stated scenario. Warn if simultaneous declared demand cannot fit. A pool with 5,000 frontend sessions and 40 backends contributes 40 to this comparison. Do not prescribe more slots without reassessing G02.
- **G04 · Worker ceilings.** Compare per-Gather and maintenance requests against parallel and total worker pools. Check autovacuum workers against slots where supported. Distinguish unreachable configuration limits from actual worker scarcity. CPU quota provides context, never a one-to-one worker rule.
- **G05 · Storage assumptions.** Review random page cost, effective and maintenance I/O concurrency, available tablespace overrides and known device limits. A low-latency device class suggests a plan comparison. Unmapped or shared storage leaves numerical advice open.
- **G06 · WAL and checkpoint budget.** Compare checkpoint policy, min/max WAL settings, retention needs and known free space on the mapped WAL volume. A target that exceeds available headroom deserves review. Confirm generation rate, archival, slots, checkpoint frequency and recovery objectives before recommending a change.

Keep [C01–C04](resources.md) for measured resource questions. Even a perfect profile match cannot justify resizing the container.

## Schema analysis

Start with ordinary user tables and B-trees. Use the [catalog research and test cases](../knowledge/schema/catalog-analysis.md). The first version can be useful on an empty schema with no statistics.

| Existing check | What a snapshot adds | What still requires more evidence |
| --- | --- | --- |
| D03 | Inventory of live user columns, physical indexes, protected indexes, indexed keys and included payloads. Highlight columns appearing in many structures. | Actual maintenance cost, changed values, write rate and read budgets. |
| D05 | Group equal definitions separately from strict prefixes and coverage differences. Expose protections. | Whether a narrower or differently placed path pays for its upkeep. |
| D06 | Show validity, readiness, lifecycle and partition attachment as of the scan. | Persistence after active builds or migrations finish. |
| P04 | List columns whose changes may block HOT, including payloads. | Whether those columns change, available page space and measured HOT rates. |
| P05 | Show the best visible referencing-side path for each foreign key. | Trigger behavior, cardinality, parent changes and actual cost. |

**D04 always needs observation.** An empty history means usage is unknown. A table with 15 indexes and 20 columns gets an inventory row. No ratio alone raises a warning.

### How to compare indexes conservatively

1. Group by database, relation and access method. For logical totals separate partition parents, attached children, independent local indexes and TOAST structures. Count ordinary user attributes with positive attribute numbers excluding dropped entries. Record index state separately.
2. Build an ordered list of search attributes using `indnkeyatts`. Separate included attributes. Compare key identities, sort and null flags, operator classes and options, collation, uniqueness, null semantics, immediacy, access method, predicates and expressions. Compare tablespace and storage policy separately. Limit the first exact matches to simple definitions with all relevant fields supported. Unknown expressions, custom methods or partial-predicate implication go to manual review. Keep raw expressions and literals out of stored history.
3. Group identical structures once. For strict prefixes require compatible leading search semantics. Show matching coverage and what differs. A B-tree on `(a,b)` overlaps `(a)`. It gives no general substitute for `(b)`. PostgreSQL 18 skip scan may help a filter on `b`, while a global ordered scan by `b` remains a separate requirement. `UNIQUE(a,b)` does not enforce `UNIQUE(a)`.
4. Overlay constraint ownership, foreign-key dependencies, uniqueness, exclusions, replica identity, clustering, partition links and extension membership. A protected or incompletely understood object stays visible with its reason. Suppress any suggestion that it is dispensable. No automatic drops.
5. For simple child foreign keys, test whether the first N search attributes match the N referencing columns as a set with compatible equality semantics. Extra trailing keys are acceptable. Distinguish partial coverage, included-only, non-leading and alternative paths. Missing a simple match cannot establish an actual scan.

Add **S01–S04** for validation state, disabled routine vacuum, published changes without a usable identity and asymmetric indexing of sibling partitions. See the [catalog](check-catalog.md) for exceptions and tests. Defer migration-file lint and stored-procedure analysis to separate integrations. They require different inputs and have different failure modes.

## Delivery and operating modes

- **First slice after connection probing.** A proposed `pgtb review` headless command reads one bounded inventory and emits text or JSON, then exits. Start with D03, D05, P05, G01–G04 and S01–S02. Show explicit unsupported coverage. A profile is optional. No need to wait for two samples or enable query statistics.
- **Expand coverage.** Add remaining checks and screening evidence, saved comparisons and HTML. In the service, allow startup review and an optional low-frequency refresh. In the TUI, expose **Review** in Findings, profile editing in Resources, and source and check controls in Admin. Keep existing keys. Re-evaluating a profile uses the same snapshot. Refreshing facts is explicit.
- **Bound work.** Use a short read-only catalog snapshot with schema filters, object/time budgets and cancellation. Avoid scanning application rows, estimating bloat or sizing every relation. Bucket signatures per table and compare prefixes within groups. Record skipped objects, permissions, timeouts and changing definitions. Incomplete evidence suppresses claims of absence.
- **Reuse history.** Persist a sanitized, versioned review with target identity, timestamp, coverage, profile provenance, definition versions, preferences and evidence. Share one Rust evaluator across modes. Keep a snapshot separate from time-series deltas. Compare compatible object versions, distinguishing resolved, new, unchanged and no longer covered. Recheck after role, server or schema changes. An old review cannot silently describe the current primary.
- **Test it.** Use the [validation matrix](validation.md) before treating a rule as implemented. A deterministic calculator comparison, a correct catalog reading and a measured performance benefit are three separate results.
