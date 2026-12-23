# Changing observability while PGTB runs

[Roadmap](README.md) · [TUI](experience.md) · [Extension setup](capabilities.md) · [Measurement](measurement.md) · [Tests](validation.md)

**Keep the capture running while the operator changes the questions.** The TUI owns its local collector. Headless collection starts with fixed configuration. A later opt-in file reload uses the same validation, scheduling and history rules. Neither mode needs a network control service.

## The operator experience

Open **0 · [Admin](admin.md)** to compare PostgreSQL availability, collector activity and the diagnostic catalog. F2 enters the same Collection editor directly. The quick editor and full view share pending changes and cannot submit conflicting copies. Installation and check preferences have separate review steps.

Press **F2 · Collection** from any live screen, including a frozen view. A finding can open the same panel focused on its missing evidence. The panel always shows what is available, what was requested and what is actually running. Editing a draft leaves collection unchanged.

Keep the [Workload first](experience.md) header, workload strip and breadcrumb context. Replace the main table with the draft and show Collection-specific shortcuts while it has focus. Apply and Esc both return to the originating view. Preserve its time scope, filter, sort and selected identity. Update the footer only after acknowledgement, or show the rejection and keep the draft available for correction. A frozen display keeps the original measurements visible while the collection status remains current.

Example at 10:04 UTC, before applying changes.

```text
Collection    shop / primary    revision 3    Capture running     06:00 left

Source                   Effective        Draft             Impact
Activity                 every 5 s        every 1 s         5x polls for 2 min
Blocker details          off              on wait           up to 5 waiters/tick
Statements               every 30 s       unchanged         history continuous
Statement CPU            available, off   every 30 s        new baseline
Table / index counters   every 60 s       unchanged         history continuous
Size inventory           every 15 min     pause             keep last size + age
B-tree WAL evidence      operator only    investigate…      separate review

Duration   [2 min]  [until stopped]     Scope   [current run]
Space toggle    Enter edit    R recheck    A preview/apply    Esc discard
```

- **Change intensity in both directions.** Choose **Light**, **Standard** or a temporary **Focused** profile, then customize each source. Light keeps activity every 10 s and database rates every 60 s, suspending optional statement, inventory and detailed probes unless explicitly kept. Standard restores the [proposed cadences](measurement.md). Focused accelerates only the chosen investigation. Offer a two-minute expiry by default and an explicit end-now action. Profiles never introduce administrative changes.
- **See the cost first.** Show current and proposed polls/minute, measured last and p95 poll duration when available, rows, skipped ticks, history growth and unknown costs. A 5× poll count need not imply 5× CPU. Preview lost panels, new baselines, source dependencies and which findings will become incomplete. A focus on one relation may still require a broad server scan.
- **Apply, pause or undo.** Apply changes to the current run. Saving a reusable non-secret profile is separate. Pause one source or all scheduling. Keep deadlines, health and local configuration controls alive. [Freeze](architecture.md#freeze-pin-and-save) affects the view only. Pin separately for handoff. Remote clients can inspect collection settings but cannot apply changes. Restore a previous safe collection configuration through normal validation. A stopped, expired or reverted diagnostic cannot undo database changes.
- **Explain states.** Display off, waiting for prerequisite, baseline, collecting, throttled, stopped, expired, failed and stale. Show the previous value with its timestamp where useful. A request to stop takes effect without waiting for a successful capability check. If a probe is still draining, say so. Explicit pause is a healthy local control state. Mark paused required sources as unready, keep liveness independent and preserve the original run deadline.

## What “enable” does

| User intent | PGTB action | Effect on current capture |
| --- | --- | --- |
| Change a panel, sort order, display filter or ranking threshold | Re-render or re-evaluate stored data | No new database work. Record rule and filter settings on export. |
| Enable or disable a check | Record the analysis preference, show missing evidence and update future evaluations | No source changes, server mutations or baseline resets. Earlier results retain their original scope. |
| Change cadence, pause sizes or enable blocker checks | Reschedule eligible sources within the configured budget | Only affected streams change. A stricter source scope can require a new baseline. |
| Start collecting from an already usable extension | Verify columns, access and effective tracking. Activate its adapter. | Take a fresh baseline. Exclude accumulated work from before activation. |
| Add a missing database extension | Open [selective setup](capabilities.md) from F2. Use a separate, explicitly authorized setup session on a self-managed target, or show operator instructions. | Ordinary observation continues. Recheck privileges and availability after setup. Never imply success just because SQL objects exist. |
| Enable an unavailable server feature | Explain required package, configuration, workload-session change, preload, reload or restart using [pg_settings](https://www.postgresql.org/docs/18/view-pg-settings.html). | Keep existing data flowing. Recheck after external changes. A real PostgreSQL restart requires a reconnect and a new segment. |
| Reduce observability | Cancel schedules, remove dependent collection or mark it unavailable and stop expensive work | Leave installed extensions and server settings alone. Disabling polling cannot remove instrumentation overhead on PostgreSQL. |
| Change database, storage path, trust roots, credential source or hard safety limits | Explain which boundary changes and offer a new run | Keep these outside live collection edits. Secret rotation at the configured path follows the existing reconnect policy. |

For example, [pg_stat_statements](https://www.postgresql.org/docs/18/pgstatstatements.html) can be selected immediately if usable. Its library requires preload. A missing preload requires a server restart. If only database objects are missing and prerequisites are present, separate setup may suffice. Turning on timing in PGTB's session alone does not enable it for other clients. [Tracking settings](https://www.postgresql.org/docs/18/runtime-config-statistics.html) can add workload overhead.

## Example · start a B-tree investigation halfway through a run

Use **F2 → B-tree WAL evidence → Investigate** or start from an index. The extension name is [pg_walinspect](https://www.postgresql.org/docs/18/pgwalinspect.html). It can inspect records from across the instance. Its default privileges are much broader than ordinary monitoring needs.

1. Recheck metadata. Show the selected physical index, current permissions, server version, prerequisites, scope and [probe limits](btree.md). If missing, offer the separate setup review when eligible or an operator handoff. Never grant a server-file role to the collector.
2. Offer **Import operator result** or, once the lab and version checks pass, **Run once with operator authorization** in the TUI. The latter uses a separate short-lived connection, independently verifies the same primary and database, and requires explicit confirmation. No stored operator credentials. Regular metrics continue in the original session.
3. Bracket new writes for up to the chosen duration and WAL budget. Show elapsed time and bytes, allow cancellation, then run one bounded server-side aggregate with payloads disabled. Refuse an over-budget, changed or unverifiable target. Show the true range inspected. Do not schedule recurring scans.
4. Save only reviewed aggregate fields and coverage. Close the operator session even on timeout, cancellation or disconnect. Return to **off**. A new investigation needs a new confirmation. If the operation is unavailable, the normal buffer and table observations remain useful.

## One change path for Rust

A single coordinator owns the effective settings and revision. Use a bounded [Tokio command channel](https://docs.rs/tokio/latest/tokio/sync/mpsc/index.html) with individual acknowledgements for changes. A [watch channel](https://docs.rs/tokio/latest/tokio/sync/watch/index.html) can publish the current state to the UI. Retain the full change history in the store.

1. **Validate the draft.** Compare its base revision with the active one. Resolve prerequisites, source support, safe min/max intervals, concurrency, timeouts, row limits and required capabilities. Reject stale or invalid drafts as a whole with a field-specific reason. Offer to apply a revised subset explicitly. Never silently enable a prerequisite with additional privileges.
2. **Apply at a scheduling boundary.** Stop dispatching affected work. Finish a short in-flight read under its original revision or cancel it within budget. A delayed result must never seed a newer source generation. Commit the sanitized configuration change and effective UTC time before scheduling new work. Keep unaffected sources running. A database installation or operator probe is a separate action outside this transaction.
3. **Account for changes.** Persist revision, origin, previous/new values, reason, source generations, effective and expiry times and result. Keep rejected drafts out of the active timeline. Record sanitized rejection reasons in service status. Do not log full configuration files. Follow [interval continuity rules](measurement.md) for historical comparisons.
4. **Expire safely.** A temporary override carries a monotonic deadline. A later edit to an overlapping field replaces that override. Expiry removes only still-owned fields. Never replay a previous whole profile over newer edits. End focused overrides on disconnect, failover or process restart. An overload backoff stays in force even if the user requests faster polling.
5. **Observe actual behavior.** Report desired vs effective cadence and the reason for throttling. Refuse conflicting updates while a change is pending. Recheck after privilege or deployment changes. Unexpected capability loss disables affected evidence and records a gap. Never auto-resume operator probes.

## Headless evolution

**First release.** Resolve flags, environment, startup file and defaults once. Document which values came from each layer. No prompt, administrative action or implicit live reload. Keep credentials in separate mounted Secrets.

**Later opt-in.** Mount a single non-secret TOML document from a ConfigMap as a directory. Poll by reopening the configured path every 10 s as a starting point. Compare content digests, debounce changes and retry transient read failures. Events can accelerate detection, but rereading the file must work after projected-volume replacement. No Kubernetes API access is required.

[Kubernetes ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/#mounted-configmaps-are-updated-automatically) propagate mounted updates eventually. Environment variables require pod replacement, and a `subPath` mount misses updates. The poll period starts to matter only after kubelet projects the new content. Expose a revision and last applied timestamp so a rollout can verify adoption.

- Restrict reload to per-check preferences validated against the catalog, safe source toggles, cadences, scope filters and soft budgets within startup limits. Replace the complete live layer on each accepted file. Removed settings fall back to the immutable launch defaults. Explicit flags and environment pins win. Identify shadowed edits. Reject unknown keys, unsafe sources and restart-only changes atomically. No SQL, credentials, privilege changes, extension installation, sensitive text, one-shot WAL capture or new destinations in the reloadable file.
- Keep the last accepted settings on invalid, empty, unreadable or missing files. Show a sanitized error, observed revision, active revision and reload timestamp. Rate-limit duplicate errors. Reapplying equivalent content is a no-op. Publishing the previous valid document rolls back through the same checks. Require an absolute expiry for a temporary high-frequency profile so a pod restart cannot rearm it indefinitely.
- Report **reload degraded** independently of liveness and database availability. Validate startup configuration afresh on a new pod. Do not assume in-memory state survives. In-cluster configuration change is a later deployment feature. The local TUI controls only its own capture.
