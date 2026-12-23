# Admin · PostgreSQL, Collection and Checks

[Roadmap](README.md) · [Terminal](experience.md) · [Capability probes and installation](capabilities.md) · [Live changes](live-controls.md) · [Check catalog](check-catalog.md)

**Admin is a permanent destination.** Open it with **0** or **`:admin`** from the Workload first interface. Keep keys 1–9 unchanged. F2 remains the shortcut for editing collection from anywhere. An ordinary observer can browse Admin, including check explanations, without administrator credentials.

## Three questions, three views

| View | Question | Scope of a change |
| --- | --- | --- |
| **PostgreSQL** | What exists in this database, what is usable by this role, and how much is PGTB using? | A separately reviewed installation can change the target database. |
| **Collection** | Which observations did I request, which are actually running and how often? | The collection schedule for this run or a saved profile. |
| **Checks** | Which diagnostic questions should PGTB evaluate, and what evidence does each need? | Analysis policy only. Data collection and extension state are independent. |

Use Tab and Shift+Tab between views. Keep the existing arrow keys, `/` filter, Enter to inspect, `?` for help and Esc to return. Support direct jumps such as `:admin checks B01`. Show pending edits before leaving a draft. Preserve the active investigation, window and cursor on return. Findings link to their check's explanation and back to the original evidence.

### PostgreSQL · inventory with usage alongside availability

Illustrative self-managed target. This display deliberately includes an unused installed extension, a partial source, a disabled setting and an unrelated extension.

```text
shop  /  primary  /  observer                         Checked 10:09:55 UTC
0 Admin     [PostgreSQL]   Collection   Checks
SOURCE                    TARGET STATE           OBSERVER         PGTB USE
pg_stat_activity          Built in               Readable         Active 5s
pg_stat_statements        Installed, loaded      Partial          1/2 active
pg_stat_kcache            Installed, loaded      Readable         Off
pg_walinspect             Installed              Operator only    On demand
pgstattuple               Available, absent      —                Review install
track_io_timing           Setting off            Visible          Unavailable
plpgsql                   Installed              —                No adapter

Enter Details    / Filter    R Recheck    I Review installation    F2 Collection
```

- List **all installed extensions** in the selected database, even those PGTB does not understand. Offer filters for installed, available to install, installed but unused, partially used, blocked, and used by PGTB. Keep built-in views, settings and optional packages distinguishable. Show external data feeds under Collection.
- Store package availability, installed version, schema, runtime/preload evidence, settings, privileges, scope, server identity and last successful probe separately. Unknown visibility cannot establish absence. Keep the last known inventory with its timestamp during outages. Never present stale evidence as current.
- Count distinct installed extensions separately from collection sources. Show active/supported adapters **per provider**. For example, statement execution can run while planning is unavailable. A built-in counter does not increase the extension count. Show unsupported extensions as *No adapter*, distinct from a supported adapter switched off.
- Enter opens version, schema, ownership, capabilities, limitations, affected checks and which collectors use the extension. Explain whether enabling an individual observation needs a local toggle, a grant, a changed server setting, workload-session changes, preload or restart. Recheck explicitly or after setup, reconnection or a relevant capability change.

**Installation path.** Select one or more eligible extensions, review the verified database, schema, proposed SQL, version, privileges, dependencies, impact and possible restart. Follow the [setup rules](capabilities.md) with a separate authorized connection for a writable self-managed target. For CNPG, unknown ownership, missing packages or server configuration changes show a handoff. Never offer arbitrary SQL execution. Keep partial outcomes visible, re-probe as the original observer and offer a separate **Configure collection** action. Installation alone never changes a source switch. A source previously requested but blocked may resume only under its existing policy after successful validation. Show this possibility before installation. Disabling observation never drops an extension.

### Collection · requested versus effective

Show one row per observation, including native counters, extension adapters and external imports. Include provider, scope, requested switch and interval, effective state and cadence, last good sample, cost, coverage and affected checks. Filters include *ready but off*, *requested but blocked*, *collecting*, *throttled* and *on demand*. A working connection and a successful probe are insufficient to call a source active.

Examples include **installed → readable → off**, **requested → permission denied**, **on → baseline**, **5 s requested → 15 s effective** and **on demand → idle**. A one-off WAL diagnostic never becomes a recurring switch. Follow [F2 behavior](live-controls.md) for all changes. The full view and F2 share one draft model, one coordinator and one effective revision. Show affected checks before pausing a source. Leave them enabled but without fresh evidence until coverage returns.

### Checks · a reference library and an opt-out list

The [58 proposed check cards](check-catalog.md) include the original 48 plus six configuration and four schema reviews. These are design entries. Some require manual evidence. Never claim that every card can run automatically. Show all entries including disabled, evidence-limited and future ones.

Filter by **Snapshot**, **Profile** or **Workload** to see what can be learned immediately. A check may support several evidence types. For example, D05 can explain a prefix match from a [single review](static-review.md) while its impact remains unknown. Collection controls the inventory refresh. Editing the resource profile changes assumptions only.

- Display stable ID, name, category, **enabled preference**, **evaluation state**, latest outcome, last evaluation time and evidence coverage. Filter by text, ID, category, enabled, waiting for data, manual, disabled and findings. Keep the selected check stable when results change.
- Show a catalog entry's description before any data exists. Enter opens the problem in plain language, why it matters, expected and suspicious behavior, measurements and their scope, missing prerequisites, competing explanations, a controlled validation and a success criterion. Link directly to relevant Collection sources or the affected objects. Separate the general explanation from this capture's evidence.
- Space stages an individual change. **Review changes** lists affected checks and the scope. Default to the current run. Offer **Save to profile** separately. Restore defaults or select a filtered group only after showing the exact IDs and count. Disabling a check stops further evaluation and new findings for it. It cannot install software, stop a shared collector, erase earlier findings or hide the catalog entry.
- Default implemented passive checks to enabled. Use a distinct *manual review* state for evidence that must be supplied, *planned* for an unimplemented evaluator and *not applicable* for a different server role. Enabled checks with inadequate coverage are *waiting for evidence*. A completed evaluation can yield *no issue observed* or a finding. **Off**, **unknown** and **no issue observed** must never be merged.
- Offer a review of newly unused sources after opting out. Some may still serve charts or other checks. Turning a check on alone must never add polling, read SQL text, inspect raw WAL or authorize installation.

## Example card · B01 / Scattered B-tree writes and UUIDs

**Why care?** A random leading key can spread inserts across many leaf pages. As the working set grows, this can increase buffer churn and insert latency. A full page may split. A UUID column alone says little about how the application generates or submits keys.

**What would support it?** Compare insert cost, batch size, client concurrency, index buffer traffic, WAL and physical index size. The example below uses hypothetical measurements for an independently labeled insert workload.

```text
orders_pkey      B01 enabled     Screening available     Direct split evidence missing
Insert time/row             3 → 9 ms     matched ten-minute windows
Index reads/table insert    0.1 → 0.8    concurrent readers possible
Original leaf pages hit     unknown      no operator evidence in this window
Leaf splits                 unknown      no operator evidence in this window
```

**What else could explain it?** Check locks, checkpoint images, other indexes and concurrent lookups. A few concentrated pages can split repeatedly. Widely scattered writes can cause cache pressure with zero splits.

**Next steps.** Confirm the leading key and generator. Compare equal batches in a disposable fixture with sorted and shuffled arrival order. Measure latency and throughput under comparable read load. If needed, review the [separately authorized B-tree investigation](btree.md). Switching off B01 leaves statement and relation measurements available.

## Persistence and history

Store check ID, definition version, category, default, dependencies and applicable roles in a versioned catalog. Keep provider metadata, effective source generations and check preferences separate. A check can depend on several sources and a source can support many checks. Distinguish required data from optional corroboration and allow alternatives such as an imported aggregate.

Use the same catalog IDs in local profiles, startup configuration and the later [ConfigMap reload](live-controls.md). Support an enabled-by-default policy with explicit exclusions or an explicit allowlist. Reject unknown or contradictory IDs with an actionable message. Preserve the active policy on reload failure. A disabled check stays disabled across unrelated source edits, profile reloads that retain the exclusion, and database reconnects.

Record the effective policy, revision, scope and timestamps. Apply changes at a defined evaluation boundary. Re-enabling a check permits evaluation over compatible retained inputs, with the evidence window and evaluation time shown separately. Never silently backdate a finding. Historical reports reproduce the recorded policy. A deliberate reanalysis under another policy is labeled separately. Include counts of disabled, unevaluable, manual and evaluated checks in each report, with reasons and IDs available for inspection.
