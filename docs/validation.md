# Validation from the first milestone

[Plan](README.md) · [Measurement rules](measurement.md) · [Finding criteria](diagnostics.md)

Start with a small Docker Desktop fixture **before** building the UI. What did PostgreSQL actually do? Did PGTB measure and explain it correctly? How much did observation change the workload? Everything below is proposed work. No benchmark results are assumed.

Use the [prototype exit tests](prototype.md#exit-tests) for steps 0 and 1. Begin with STAT-01. The other experiments below apply as their features enter scope.

## Verify assumptions alongside implementation

For each change that depends on PostgreSQL behavior, identify the relevant [research claim](../knowledge/README.md) or write down the missing one. Specify the prediction, control and counterexample before running the fixture. Establish the expected result independently of PGTB. Repeat the workload with the implementation and compare against independent evidence from that same run. Keep the two verdicts in the [experiment record](../knowledge/experiments/README.md).

| First experiments | Independent database evidence | What to check in PGTB |
| --- | --- | --- |
| [STAT-01 · Calls and rollbacks](../knowledge/statistics/statement-counters.md) | Compare client completions, committed rows and direct statement snapshots across commit, rollback and error phases. | Match observed call deltas exactly. Keep calls distinct from committed operations. Show unavailable coverage when the extension is absent. |
| [BT-01 and BT-02 · B-tree locality](../knowledge/internals/btree-locality.md) | Inspect bounded lab WAL, confirm a known split and compare page reuse under sorted and shuffled arrival. | Count each split once, distinguish page spread from splits and avoid inferring latency from either alone. |
| [HOT-01 · Included columns](../knowledge/internals/heap-only-updates.md) | Compare physical row locations and independently sampled table counters with and without the included column. | Reconcile HOT, same-page non-HOT and new-page updates where counters permit. Keep possible explanations separate from measured counts. |

If evidence contradicts an assumption, preserve the counterexample, mark the claim **contradicted in scope** and link the versioned result. Review affected checks. For an implementation error, add a regression case, correct the behavior and link the rerun. If controls fail, mark the finding inconclusive. A synthetic replay can test calculations while the database question remains open.

## A bounded local lab

Plan for Docker Compose with a PowerShell-friendly launcher, versioned schema and seed files, workload scripts, and an independent results checker. Later add a collector container to the same lab. Keep the first loop convenient for running a native Windows binary against the published loopback port.

- Use the [official PostgreSQL image](https://hub.docker.com/_/postgres) pinned to a patched 18 release first. Add 16, 17 and 19 as separate test runs. Respect the image's volume layout change at 18. Use a disposable named volume per run with a lab-specific identity. Never accept an arbitrary external connection string for destructive fixture operations.
- Start with 10,000 customers, 100,000 orders, 300,000 line items and 2,000 products, fixed-width or bounded values and skewed customer popularity. Give orders a timestamp, status, customer and total. Include one deliberately unindexed selective lookup, a useful primary key and a redundant-looking but protected unique constraint. Analyze after seeding.
- Aim for **under 250 MiB** of seeded user data including indexes. Measure both relation totals and actual volume use. Fail seeding at or above the target and reduce scale. Monitor total database volume including WAL and temporary files, stop generating load at 1 GiB and keep headroom. This guard is sampled. Use an enforced volume quota where available. Keep client logs and history bounded separately.
- Start with two CPUs, 1 GiB of database container memory, four clients, a ten-minute time limit, fixed request rates and bounded transactions. Reuse existing rows for the write mix and cap inserts. Set a small per-process [temporary file limit](https://www.postgresql.org/docs/18/runtime-config-resource.html#GUC-TEMP-FILE-LIMIT) and bound each scenario. [Docker resource limits](https://docs.docker.com/engine/containers/resource_constraints/) alone do not bound database growth.
- Separate fixture admin, workload, observer and independent checker roles. Generate disposable credentials. Support native-only, preloaded-but-uninstalled and fully enabled profiles plus restricted permissions. Record effective settings, seed, image, data size and scenario times alongside the results. Clean up only resources created for that lab run.

Use [pgbench custom scripts](https://www.postgresql.org/docs/18/pgbench.html) for weighted, rate-limited dispatch with a repeatable random seed and transaction logs. Use separate coordinated sessions for lock contention. A seed makes inputs repeatable, while concurrency and timings will still vary. Avoid a custom Rust load generator until a scenario needs one.

## Review before workload dispatch

Run the [static review](static-review.md) on an idle, extension-free PG18 fixture with empty user tables. Compare with fixture declarations and a separate checker session. Keep the profile examples synthetic and the database inside the normal lab limits. Reuse the [experiment record](../knowledge/experiments/README.md) for surprising results and version differences.

| Test | Independent reference and controlled variation | Required behavior |
| --- | --- | --- |
| [TUNE-01](../knowledge/configuration/pgtune.md) | Compare pinned upstream examples, hand arithmetic and explicit vs inferred slots. Test missing inputs, fractional CPUs and unusually small budgets. | Match the supported reference subset including units and rounding. Label intentional differences and unsupported fields. Never apply the example settings to the lab. |
| Effective settings | Use different observer and application defaults and an isolated session override. Compare direct readings including block units. Supply synthetic pending-restart cases. | Distinguish scope, origin and pending state. Treat a masked source as unknown. Recalculate a profile without changing the server. |
| G01–G06 | Vary memory budget, server-side pool counts, reserves, worker ceilings and WAL space one at a time. Include an unmapped volume and a different observer pod. | Explain the arithmetic. Suppress unsupported conclusions and show missing inputs. Run [TUNE-02](../knowledge/configuration/pgtune.md) separately under bounded load. |
| [IDX-01, IDX-02 and FK-01](../knowledge/schema/catalog-analysis.md) | Independent fixture DDL for duplicate, prefix, reverse, mixed direction, unique, included, partial, expression, protected and child paths. Add a table with 15 indexes and 20 live columns plus a dropped attribute. | Correctly distinguish paths, count columns and show protections. No unused-index verdict, automatic drop or ratio warning. Compare plans only in a separate populated phase. |
| S01–S04 | Compare validated and staged constraints, per-table maintenance overrides, insert-only and update publications with differing identities, and intentional sibling differences. Include a parent index awaiting attachments. | Show the precise catalog state. Exclude valid alternatives and intentional exceptions from definitive errors. No publication subscriber or replication slot is needed for metadata tests. |
| Coverage and controls | Limit schemas, interrupt the catalog scan, disable one check, change one index and repeat. Reopen the stored review offline. | Preserve original evidence and timestamps. Distinguish newly absent, changed and no longer covered objects. Unrelated checks still run. |

Check query logs in the disposable fixture for unintended user-table reads or writes during review. Time the scan separately. A database with many small objects should hit explicit coverage limits before it harms normal collection.

## Step 1 ten-minute capture

Run against one enabled database, then repeat without statement statistics. Start with a historical leader that receives no further calls. Use distinct workload shapes and an independent checker. Keep checker statements out of the selected workload by using a separate control database where possible. If visible, identify them separately and include them in the reference totals under exactly the same eligibility rules as the CLI.

| Elapsed | Workload | Acceptance |
| --- | --- | --- |
| Before capture | Warm tracked shapes, run the historical leader and allow counters to settle. Take independent snapshots during quiescence. | Record identities and entry lifetimes. No shared resets. |
| 0–1 min | Connect, baseline and leave workload clients idle. | Show no rate from the initial sample. Preserve idle coverage and disclose observer traffic. |
| 1–7 min | Mix frequent primary-key reads, slower history searches and bounded updates. | Compare execution totals and counts across the full population. Never assume a particular timing winner. |
| 7–9 min | Dispatch a distinct counted batch with retries disabled. | Reconcile eligible completed calls with the independent ledger. |
| 9–10 min | Stop dispatch, wait for flush, take independent closing readings and close the capture. | Confirm no new work for the historical leader. Compare settled statements over matching bounds, then reproduce the result with `pgtb top queries --store run.db` offline. |

Verify database throughput with paired readings and recorded elapsed time. Isolate the exact 1,000-call assertion in a separate run. If a counter boundary or delayed flush prevents comparison, repeat with working controls. In native-only mode require database throughput and an explicit unavailable ranking.

## Step 2 extended ten-minute demo

Replay the workload with the additional sources below. This scenario starts after the first CLI passes. Live here means the running collector's output. HTML and the interactive terminal have separate later tests.

| Elapsed | Harness activity | Expected observation |
| --- | --- | --- |
| Before capture | Warm up. Run a large amount of unrelated historical work and let counters settle. | The old lifetime leader contributes no new work. |
| 0–1 min | Connect and take a baseline. Leave workload clients idle. | Activity appears first. No synthetic statement rate. Note the collector's own database transactions. |
| 1–3 min | Run many primary-key lookups plus a slower periodic customer order-history search. | Frequency and mean time have different leaders. Check execution share against independent readings. |
| 3–5 min | Update order status and stock in short transactions. Hold one row lock for 20 s while another client waits. | Row changes, WAL and repeated lock samples appear. The chain disappears after release. |
| 5–7 min | Sort a bounded order report with low session-local work memory. | Confirm a spill in the fixture and look for temporary traffic. Do not expect every sort to spill. |
| 7–9 min | Return to lookups. Run a known batch with a distinct statement shape. | The short window changes, the full run retains earlier work and the batch count reconciles. |
| 9–10 min | Stop dispatch, let clients finish and allow statistics to flush. Capture the closing window and save the summary. | Offline and live results match for the same bounds, source coverage, exclusions and filters. |

**Separate index experiment.** Repeat the same customer-history lookup mix before and after the fixture owner creates a customer-and-time index and refreshes statistics. Keep warm-up and measurement windows separate. Take a fresh index baseline before replay. Independently inspect a representative plan in the lab. Compare scans, reads per call, execution time, storage and write cost. Do not require a fixed speedup or force a planner decision. If it chooses a scan, PGTB must represent that result faithfully.

## OLTP experiments and counterexamples

Run these as separate small scenarios, reusing the same storage guard. Where possible build one fixture at a time from identical seeds. First verify the intended condition independently. If the scenario fails to induce it, mark it **inconclusive**. The assertions concern which conclusions are justified, regardless of which variant wins.

| Question | Controlled change | Positive and negative checks |
| --- | --- | --- |
| Can we detect a slow decline? | Replay gently rising cost per row and a fixed healthy baseline. Repeat with only a volume increase, larger batches or lower demand. | Flag a sustained cost change against the fixed reference. Separate a higher total driven by more calls. Show weak comparability for unmatched batches. |
| Do random keys explain slower inserts? | Compare native UUIDv4 and UUIDv7 on PG18 with the same payload, fillfactor and secondary indexes. Pre-generate keys to separate generation cost, then repeat end to end. Build via inserts in small growth stages. | Compare per-row cost, primary-index reads and size, WAL and latency at low and higher writer concurrency. Also switch generators on a prefilled random index. Repeat with identical random keys and a blocking writer. PGTB should prioritize lock evidence when it dominates. |
| Is the hot set too large? | Within the small fixture vary shared buffers, then separately container memory. Warm each restarted instance. Hold keys, concurrency and offered load constant. | Compare PostgreSQL misses with observed storage reads, refaults and latency. A small buffer pool over a warm OS cache should block a confident disk-pressure diagnosis. Use recorded or synthetic pressure traces if Docker Desktop hides the needed signals. |
| Which index set should stay? | Exercise [A+B+C, B+C and B](oltp.md) on matched data, including large and small customers and rare statuses. Add a separate many-index variant with a protected unique key, a partial index, an overlapping prefix and a frequently changed included column. | Confirm actual plans in the lab. Measure HOT updates, size, WAL, write capacity, errors and per-read p95. Include a case where **all indexes see scans** but fewer may suffice. A failing read budget rejects a faster write variant. A protected or unverified lookup must remain visible. |
| Has a read disappeared? | Model a release that retires a lookup, a monthly job, a replica-only lookup and a reset. Accelerate history using synthetic time. | Flag reduced use across comparable windows. Suppress retirement advice when the business cycle, replica evidence, visibility or index lifetime is incomplete. |
| Which query needs attention? | Replay a single selective join, a broad reporting join, a recurring fast lookup and a lock-delayed statement. Use synthetic time for ten-hour frequency. Import a generic and a parameter-specific plan. | Keep the rare join in view alongside the frequency leader. A full scan alone cannot imply a missing index. A blocked query should not inherit CPU time from elapsed duration. Missing or ambiguous CPU keys must suppress CPU ranking for those rows. |
| Is memory the bottleneck? | Force a sort spill with small session memory and spare container headroom. Separately replay reclaim, OOM, I/O saturation, checkpoint bursts and CPU throttling telemetry. | Match the right layer or abstain. A full but reusable cache, a transient bulk scan or a spill alone must not trigger a RAM increase. Use synthetic OOM events to keep the developer machine within its limits. |
| Can capacity be reduced? | Replay a low-usage week both with and without a short peak, then remove the peak interval entirely. Change pod UID or quota mid-series. | Propose a smaller tier only with confirmed coverage and headroom. Never treat a missing peak as low demand or join metrics from the collector to the database. Test the rollback conditions with injected latency regressions. |

**Experiment discipline.** Use separate capped read and write streams with recorded offered/completed counts, queue delay, errors and per-operation latency logs. Use the same mix and parameter classes for each alternative. Define sustainable capacity as the highest tested rate meeting all budgets without growing backlog. Randomize trial order, repeat and report spread. A small lab validates the detection logic. Reproducing a production-scale performance effect requires representative data, storage and concurrency.

## Short-capture release checks

- **Default access.** Run the UUID test without any WAL extension. Confirm the result says *split count unavailable*. Run 100, 500 and 1,000 insert batches in equivalent prefilled trees. Include a small tree where all writes fit on one page. No threshold should flag that case as evidence of key ordering.
- **Operator-only lab.** Follow the [B-tree test protocol](btree.md). Compare distinct target pages and split counts to independent WAL inspection, once per record. Include zero splits with scattered writes, many splits during ordered growth, full-page images, unrelated writers and a changed physical identity. Ensure export contains no raw block data or identifiers from unrelated databases. Verify time, byte and permission failures leave the normal capture running.
- **Counterexamples.** Turn the [nine workload playbooks](patterns.md) into paired cases. Start with a queued DDL lock, covering-index update cost and a missing child index. Then add vacuum horizons, checkpoint images, conditional UPSERT, prepared plans and visibility-map changes. Test acknowledgement delays in the replicated lab. Record the evidence that should suppress each finding.

## Workload first TUI acceptance tests

Use [the reference screen](experience.md) as a reproducible snapshot fixture. Drive it with synthetic data and a fixed clock before connecting to Docker. Check both rendered cells and resulting navigation state.

| Scenario | Expected behavior |
| --- | --- |
| Start with statement visibility, waiting for a baseline, then without the extension | Queries opens by default and shows its waiting state until two comparable readings exist. With no ranking capability, Overview opens and Queries explains how to recover. |
| Visit the nine workload views and Admin by number, full name and alias | Every path opens the same view. `:q` opens Queries. Unknown names preserve the current screen. Typing `q`, `e`, digits or `f` in a prompt never triggers a view shortcut. |
| Filter `/stock`, inspect Reserve stock, open Waits and press F2 | Header hints reflect focus. Esc closes Collection, then returns through detail to the filtered list with the original sort, cursor, scroll and window. The next Esc clears the filter. No navigation action polls PostgreSQL. |
| Sort or filter while rows reorder | `c`, `m` and `e` switch the query ranking. `E` opens export. A matching query previously outside the top ten can enter the filtered result. Totals and shares use the matching population. A detail view never silently switches identities. |
| Refresh, freeze and reconnect | Distinguish stale and current data with text. Health and collection status stay current during freeze. After a segment change, never attach the old selection to a reused query ID or PID. |
| Resize from 120×32 to 80×24 and restore | Keep the target, scope, status, active sort and selected identity readable. Test long Unicode names, monochrome output, hidden columns and an empty filter result. No graph occupies the default table. |
| Follow links with mouse enabled, then repeat entirely by keyboard | Both routes have the same behavior. Test Windows Terminal and a Linux terminal. Ctrl+C requests confirmation during an interactive capture. Cancelling leaves the run active. |

## Admin acceptance tests

1. **Inventory.** On a target with an unrelated extension, a readable adapter switched off, a partially used provider and a permission denial, verify PostgreSQL and PGTB columns independently. Check counts, freshness and the difference between *unknown*, *off* and *no adapter*. Viewing inventory performs no privileged reads.
2. **Installation.** From Admin select an eligible missing extension. Verify target, dependency and privilege review. Exercise cancel, successful install, concurrent drift, partial failure, recheck and operator handoff. A newly installed extension with its collector off remains unused. A collector toggle cannot install or remove anything.
3. **One editor.** Open Collection through Admin and F2. Both reflect the same revision, effective cadence, baseline status, last good sample and errors. Disable a shared source and verify affected checks remain enabled but lose current evidence.
4. **Catalog.** Check unique IDs and complete explanatory fields for every registered card, including ones with no findings. Search for UUID and open B01. Confirm that missing WAL evidence stays unknown, enabling B01 never invokes a WAL scan, and the general explanation still works offline.
5. **Opt-out.** Disable D01 while another check uses statement data. Confirm unchanged top ten, polling and source generation, no new D01 results and intact historical findings. Restore it and verify distinct evaluation and evidence timestamps. Follow a finding into Admin and back without losing selection.
6. **Persistence.** Compare current-run changes with a saved profile, a reconnect and a later ConfigMap edit. Reject invalid IDs atomically. Reproduce the original report after policy changes. Clearly label an explicit reanalysis.

## Live-control acceptance tests

Test the coordinator with synthetic time before building the terminal. Replay identical commands through the TUI and the later file reload adapter where both permit them. Compare stored revisions and report results, including the actual effective timestamp.

| Exercise | Required result |
| --- | --- |
| Open F2 from each live view, edit while frozen, escape and apply | Draft edits and frozen rendering cause no extra polls. Esc discards edits. Only an accepted change alters collection. |
| Apply a 1 s burst over a 5 s activity profile, then expire it | No overlapping polls or catch-up burst. The [weighted activity example](measurement.md) returns four active clients. Include jitter, missed ticks and a quiet period. |
| Pause and resume statement statistics while database counters run | Reproduce the four-minute example in [measurement](measurement.md). Ignore work completed while paused. Never display zero calls for the gap. |
| Change scope or permissions during a slow scan | The old result cannot appear under the new scope. Preserve the old evidence and unaffected source continuity. Demonstrate a denied privilege and a successful recheck. |
| Enable an available adapter, encounter a missing extension, then an unmet preload | Only the available adapter begins polling. The TUI distinguishes installation from activation and pending restart. A failed setup cannot discard a running capture. |
| End a focus early, change one overridden value, reconnect, or restart the app | Expiry never overwrites newer edits. Stop scheduling expensive work on cancellation. In-flight work is accounted for. Operator sessions never resume automatically. |
| Run a separately authorized B-tree investigation and cancel halfway | Original observer continues. No raw WAL, privileged credentials or sensitive SQL reach the store. A refused, expired or changed target yields an explicit outcome. |
| Apply a ConfigMap update, repeat it, publish malformed content, then roll back | Same pod UID. One revision per distinct effective change. Keep last valid settings on failure. Observe eventual projection, environment pins, missing file and directory replacement. Privileged and restart-only edits are rejected. |
| Roll up and export across all transitions | Verify effective rates, skipped work, paused time, source generations and findings against the TUI. A higher sampling rate alone must not create a spike in the report. |

### Coverage of the 28 additional cases

Track fixtures by stable case ID from the [evidence map](evidence-map.md). Each needs a positive example, an alternative explanation and a missing-evidence result. Start with Q02/Q03/Q08 on similar small result sets, O01/O02/T01 on the same apparent application delay and T03/T04/T05 on transactions that require live evidence. Confirm that each finding proposes the right next data source. Use synthetic replay for near-exhausted sequences, notification-queue pressure, archive failures, unsafe transaction ages and storage exhaustion. Keep replicated tests separate from the single-instance Docker loop.

## History acceptance tests

1. Replay 35 days of synthetic time in small fixtures. Include a weekly peak, once-a-month index scan, quiet hours, new query keys, role changes, source gaps, resets and clock boundaries. Compare detail against rollups for identical complete spans. Verify weighted means, rates, visibility, extrema and last scan. Averages of averages and averages of percentiles fail the test.
2. Interrupt aggregation before and after the watermark commit. Resume while a report reads across the detail/summary boundary. Verify no double counts or missing contributions after recovery, and explicit warnings for partial edges or pruned history.
3. Benchmark bounded chunks at 500 and 5,000 changed keys per tick using synthetic replay. Measure bytes per fact and index, report time for top ten and single-key history, writer latency, memory, journal growth, checkpoint behavior and space reuse. Project long retention from measured costs. Avoid materializing a month of high-cardinality data.
4. Force a small budget and a long reader for each [policy](storage.md#retention-policy). Adaptive sheds summarized detail before shortening summaries. Strict preserves both minimum horizons and stops when necessary. Archive retains unpublished data through an outage and stops at the spool limit. Check bounded writer behavior, visible coverage changes, a consistent offline backup and suppression of history-dependent advice. Reject a second writer or different target. Run two isolated collectors against different databases on one lab instance to verify target filtering and duplicate instance scope.
5. Run the [storage decision experiment](storage.md) before coupling a new engine to the collector. For S3, inject interrupted uploads, repeated manifests, a missing object, schema mismatch, stale watermarks, credential failure and pod loss. Require identical metrics across local and archived periods. Report a gap or fail the report explicitly if coverage cannot be recovered.

## Open-ended investigation acceptance tests

Use [the recovery study](agent-analysis.md) on a small synthetic observation export first. Record independent burst ends and expected event-level results. Then add a bounded workload with randomized bursts, quiet controls and a second periodic process. The live effect may be absent. Judge it against the driver and independent observations.

- With 30-second bins and a 5 ms matched baseline, define recovery as the start of three consecutive bins at or below 5.5 ms. Inject 9, 7, 5.4, 5.1 and 5.2 ms from burst end. Expect 60 seconds, confirmed at 150 seconds. Then remove the 5.1 ms bin, retain the gap and stop at 150 seconds. Report insufficient follow-up. Never close a gap by concatenating observations.
- Try an unforeseen study, a nonleader statement and a new external input. Explore it in a Jupyter kernel, then verify the saved SQL and Python method in clean processes. Require no new collector method. Test large result streaming with generated history instead of increasing the database size.
- Replay from clean scratch via CLI and two MCP clients. Vary batch boundaries, check counts, numeric tolerances and plots, interrupt a worker and verify the next sample commits. Reject silent substitution of newer evidence for an expired snapshot.
- Apply the frozen recipe to a later day with a changed workload mix and no true recovery delay. Preserve contradictory results. Carry one candidate through [the development cycle](agent-analysis.md) with a fixture and traceable research verdict.

## Independent checks

- **Known counts.** In an isolated test bracket a fixed batch of 1,000 successful single-statement transactions with complete readings. Use a unique workload role, no retries and stable visibility. Wait for counters to settle with a bounded timeout. Compare exact calls to the driver log and independent database snapshots. Compare timings to server counters within rounding tolerance. Client transaction latency includes other costs.
- **Synthetic replay.** Unit-test weighted means, unequal intervals, concurrent work, idle periods, undefined ratios, very large integers, partial windows, out-of-order input, reset-and-regrowth and statement eviction. Include a steady query outside each interval's top ten that wins over the entire run. Check invariants such as nonnegative deltas and invariant aggregate work when an interval is split.
- **Integration matrix.** Test each supported major with the extension present and absent. Cover stale extension schemas, timing off, masked IDs, a shared login, negative query IDs, new and dropped objects, partial inventories, partition leaves, TOAST, a second tablespace and WAL generated in another database. Run expensive cases separately. Verify scope and uncertainty labels.
- **Faults.** Interrupt a scan, revoke visibility, restart PostgreSQL, reset counters in the lab, deny a write to history and kill the collector during commit. Each invalid boundary must create a visible gap or baseline. Confirm prior complete intervals remain usable.
- **Privacy and setup.** Use synthetic sensitive literals, unusual schema names, terminal escape sequences and HTML markup. Inspect logs, files, crash paths and exports for leaks or unsafe rendering. Test wrong CA and hostname, read-only startup, cancelled selection, partial setup failure, drift and uncertain commit. Verify zero unapproved changes.
- **Interfaces.** Check structured output and exit status under redirected input. Use [Ratatui's TestBackend](https://docs.rs/ratatui/latest/ratatui/backend/struct.TestBackend.html) for resizing, keyboard navigation, stale data and snapshots. Test real Windows Terminal and Linux terminal recovery on errors and interrupts. Validate printable offline HTML and the versioned JSON schema.
- **Cluster gate.** In a later disposable CNPG lab, rotate a mounted secret, restart the pod, interrupt connectivity, switch the primary and retrieve a report. Confirm one writer, separate segments, no liveness loop, no install attempts and no need for Kubernetes write privileges.

### Remote access acceptance

- **Step 4.** Use a manual loopback forward with a verified service identity. Compare offline, CLI, JSON and HTML for one pinned selection against the driver ledger. Drop the database connection while the API stays healthy. History remains available and a relative window shows the growing gap. Restart a pod and verify target identity and revision before resuming.
- **Step 4a.** Reuse the same ID through MCP. Test an interrupted download, duplicate job request, denied execution by a report reader, an expired revision and cancellation during collection. Reconnect without duplicating jobs. Slow downloads must release database reads before streaming.
- **Step 5.** Compare remote TUI totals and exclusions with the same authorized revision. Confirm read-only Admin and F2. Freeze, prune history and attempt to pin an unavailable revision. Require an explicit stale result. Repeat with a pin acquired before pruning and verify replay through its expiry. Saving metadata alone must not extend it. Closing the TUI leaves one collector running.

## Measure the observer

Compare matched runs with no collector, native counters only, standard collection and a faster activity setting. Keep PostgreSQL instrumentation constant within each comparison. Test the cost of enabling optional instrumentation separately. Alternate run order, repeat at least three times and record run-to-run spread.

Use a rate-limited workload for latency and a separate bounded capacity test for throughput. Measure client p95 from **harness transaction logs**, plus server and collector CPU, memory, collected rows, bytes/day, poll durations, missed ticks and database transaction noise. Include an idle database and a synthetic high-cardinality replay without growing the physical dataset.

Provisional review triggers are a repeatable throughput loss above 3%, client p95 increase above 5%, or a source regularly taking over 10% of its interval. Treat noisy results as inconclusive. Tune sampling, projections and inventory budgets before claiming production readiness. Publish the tested versions, machine limits, workload and actual results with any recommended defaults.
