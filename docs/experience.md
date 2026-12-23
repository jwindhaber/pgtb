# From first connection to a workload report

[Plan](README.md) · [Capability decisions](capabilities.md) · [Metric definitions](measurement.md)

The same person may spend two minutes chasing a lock, ten minutes comparing a new index, or the next morning investigating an overnight spike. Keep **now**, **selected window** and **since start** visibly distinct. All examples below are proposed interactions with illustrative data.

## CLI contract

The commands below concern local operation. [Remote clients](#remote-clients) use the existing collector in Kubernetes.

| Proposed invocation | Result |
| --- | --- |
| `pgtb doctor --profile shop` | Read-only connection and capability table. Also available as JSON for deployment checks. |
| `pgtb collect --profile shop --duration 10m --store run.db` | Take a baseline, collect headlessly, finish with a ranked summary and a durable capture. |
| `pgtb top queries --store run.db --format json` | Reopen a closed capture read-only and reproduce its full-run ranking and coverage without database access. |
| `pgtb collect --config /config/pgtb.toml --continuous` | Run until signalled. Require an explicit store and retention policy for continual collection. |
| `pgtb tui` or `pgtb tui --profile shop` | Start the connection wizard or prefill it. Run the same collector locally. |
| `pgtb setup --profile shop` | Interactive review of selected setup actions. Never apply on redirected input. |
| `pgtb report --store run.db --last 10m --format html --out run.html` | Analyze stored data offline. End at the latest retained sample unless explicitly anchored. |
| `pgtb report --store run.db --window after --compare before --format json` | Compare two saved, named time ranges. Also accept explicit UTC start and end times. |
| `pgtb analyze --store run.db --last 10m --describe` | Discover available observations, coverage, analytical runtimes and inputs for a new [investigation](agent-analysis.md). |
| `pgtb analyze --bundle sample --file study.py` | Run an analytical program over a frozen export. Accept SQL or Python, with structured results and artifact references. |
| `pgtb recipe replay --run example-run` | Reproduce an existing run from the recorded procedure and preserved inputs. Explain anything that has expired. |
| `pgtb recipe apply burst-recovery --bundle next-day` | Check compatibility and apply the saved method to different evidence. |

Offer non-secret connection flags including host, port, database, user, CA and password-file path. Do not require a saved profile. Resolve explicit flags over PGTB environment settings over the selected TOML profile over defaults. Reject contradictory modes, invalid intervals and ambiguous targets. Show the effective settings without credentials. A short run with fewer than two observations reports insufficient coverage.

Direct data to stdout or the selected output file, and diagnostics to stderr. Headless mode must never wait for input. Distinguish invalid configuration, authentication failure, unmet required capability, storage failure and successful partial coverage in structured status. Optional omissions are warnings. Let a caller require statement rankings explicitly.

## Remote clients

Select a remote profile with a verified PGTB service identity, expected target and caller credential reference. Connect via a loopback port forward or a private endpoint. Never fall back to a local capture if the service is unreachable.

| Example | Behavior |
| --- | --- |
| `pgtb --remote shop status` | Discover permissions, target, segment, freshness and sampling gaps. |
| `pgtb --remote shop tui` | Open the existing history directly. Admin and F2 show effective state and why changes are unavailable. Closing the terminal leaves collection running. |
| `pgtb --remote shop top queries --last 1h` | Rank the hour ending at server time. A database outage leaves a visible gap at the end of the hour. |
| `pgtb --remote shop investigation open --from 2026-12-22T09:00:00Z --to 2026-12-22T09:20:00Z` | Pin exact evidence and return an investigation ID and expiry. |
| `pgtb --remote shop report --investigation inv_42 --format html --out shop.html` | Verify and save the artifact locally. The same ID can be used by the TUI, JSON export and an authorized agent. |

In either terminal, **f** freezes only the display. Offer **Pin evidence** and **Save investigation** in the window menu. Export pins the displayed revision on demand. On expiry, explain what was lost and ask before refreshing. See [the shared contract](architecture.md#freeze-pin-and-save). The wizard and editable collection controls below apply to local observation.

## Wizard

1. **Connect** · Select a profile or enter connection details. Mask secret input. Show verified endpoint, database, role, PostgreSQL version, primary/standby and declared management type. A failed connection returns to the form without echoing the secret.
2. **Check coverage** · Show the [preflight table](capabilities.md). Group ready, recommended, optional and blocked features. On focus explain what a missing feature hides, who can enable it, potential workload impact and whether a restart is involved. Offer **Continue with available data**, **Review selected actions** and **Recheck**.
3. **Review changes** · Space toggles individual options. Selecting an administrator request adds it to the handoff summary. Executable actions require a separate confirmation showing the target and proposed SQL. Return to the observer role and recheck. Cancelling leaves the read-only path available.
4. **Profile** · Start with a ten-minute capture or choose a custom duration or until stopped. Display activity 5 s, counters 30 s, relations 60 s and sizes 15 min. Explain that a ten-minute run normally yields one size inventory. Let users request a second bounded pass at the end if growth matters. Review storage, observer exclusions and SQL visibility, then select **Start**. For continuous runs preview the expected detailed and summarized history. If supplied, review workload labels, critical reads, latency budgets and the identity of the database metrics source. All are optional.

Default to IDs only. Support aliases such as “checkout lookup” keyed to the full statement identity within the capture. A deliberate **Preview representative SQL** action can fetch text for a still-present entry, after warning about sensitive values and checking privileges. Keep preview ephemeral and clear it when leaving the detail view. If the entry has gone, explain why. PostgreSQL [groups statements and may retain representative text](https://www.postgresql.org/docs/18/pgstatstatements.html). A representative statement may differ from the actual execution.

## Workload first

### Portable mockups

Open the local HTML files in a browser. They use fictional data and simulate selected interactions. The [Admin console](mockups/pgtb-admin.html) is the latest combined sketch with all 58 check cards. The [workload console](mockups/pgtb-workload-console.html) isolates the query table and the [layout comparison](mockups/pgtb-terminal.html) preserves the earlier alternative. Workload first is the selected design. The earlier sketches predate Admin. Sorting and filtering in the sketches operate on ten example rows. The product ranks the full eligible population.

**Agreed layout.** After the wizard, open **2 · Queries** with the ten largest contributors to execution time in the selected window. Keep Overview one keystroke away. Borrow [K9s command and filter modes](https://k9scli.io/topics/commands/), contextual key hints and a [configurable table layout](https://k9scli.io/topics/columns/). The resource here is a PostgreSQL query, session, table or index. Navigation stays within the connected database.

The reference below shows the accepted layout with fictional aliases, one application role and a selected query. The 600 execution seconds include the remaining 32 queries. Show the fingerprint in place of each missing alias. The Other row is a non-selectable aggregate. Dashes in this example mean the remaining inputs were omitted from the illustration. In the product compute all supported totals and weighted ratios over the remaining eligible identities.

```text
Database  shop           <↑↓>    Select       </>   Filter                         PGTB
Server    shop-rw        <Enter> Inspect      <:>   Go to
Role      primary        <Esc>   Back         <?>   Help
Postgres  18.7           <m>     By mean      <F2>  Collection

● LIVE    842 tx/s    24 active    3 blocked    WAL 8.4 MiB/s (instance)    10:00–10:10 UTC

1 Overview  [2 Queries]  3 Waits  4 I/O  5 Tables  6 Indexes  7 Space  8 Findings  9 Resources  0 Admin
┌────────────────────────── Queries · Top 10 of 42 by execution time ────────────────────────┐
│ QUERY ALIAS             CALLS      MEAN ms     EXEC s ↓      SHARE %  READS/CALL  TEMP MiB │
│ › Checkout lookup     120,000            3          360        60.00           2         0 │
│   Order history            30        2,000           60        10.00       1,600       240 │
│   Reserve stock         9,000            6           54         9.00           3         0 │
│   Insert order          5,000            9           45         7.50           1         0 │
│   Cart summary         12,000            2           24         4.00           4         0 │
│   Price lookup         15,000            1           15         2.50           2         0 │
│   Order status         10,000            1           10         1.67           1         0 │
│   Payment insert        2,000            4            8         1.33           2         0 │
│   Address lookup        3,000            2            6         1.00           1         0 │
│   Stock count           1,000            4            4         0.67           7         0 │
│   Other (32)                —            —           14         2.33           —         — │
├────────────────────────────────────────────────────────────────────────────────────────────┤
│ Checkout lookup    200 calls/s · Check calls per checkout before testing batching.   Enter │
└────────────────────────────────────────────────────────────────────────────────────────────┘
shop › Queries                                 SQL 30 s · activity 5 s · 20/20 intervals · r1
```

### Screen hierarchy

1. **Context and keys.** Keep the database, safe server label, primary/standby status and version visible. Show only actions that apply to the focused view. Replace the decorative wordmark with useful context on smaller screens.
2. **Workload strip.** Display capture state, throughput, active and blocked clients, instance WAL rate and the UTC window. Selecting the blocked count opens Waits. Mark stale values and distinguish current activity from window rates. When inspecting history, label the time of the last included activity sample.
3. **Numbered navigation.** Highlight the active view. All nine workload views and **0 · Admin** remain discoverable even when a source is missing. Explain the missing evidence and offer F2. While waiting for the second SQL sample, show baseline status. If ranking is unavailable at startup, open Overview and explain how to enable Queries.
4. **One main table.** Put scope, row count, active filter and ordering in the frame and column headings. Use a high-contrast selection band plus a cursor marker. Keep aliases or IDs left-aligned and numeric values right-aligned with units. Show one observation or next check below the table for the selected row. Open details in the same space. Reserve graphs for on-demand Trends in a detail view and for reports.
5. **Footer.** Put the breadcrumb path on the left and effective cadences, interval coverage and collection revision on the right. Surface throttling, gaps or an expiring probe ahead of ordinary status.

### Navigation and keyboard contract

The numbered keys and command aliases open the same views. Accept the full names case-insensitively and `:io` for I/O.

| Key | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| View | Overview | Queries | Waits | I/O | Tables | Indexes | Space | Findings | Resources | Admin |
| Command | `:ov` | `:q` | `:w` | `:io` | `:t` | `:ix` | `:sp` | `:f` | `:r` | `:admin` |

| Input | Effect |
| --- | --- |
| `:` then a name or alias, Enter | Jump directly, for example `:indexes` or `:ix`. Offer matching names. Unknown input leaves the view intact. The prompt accepts navigation commands only. |
| `/` then text, Enter | Narrow this view by case-insensitive text in visible, permitted fields. Show the filter and matching count. Esc cancels an edit or clears the applied filter at the list level. |
| ↑ / ↓ or `k` / `j` | Move the cursor and update the summary. Keep selection attached to the underlying identity as new samples reorder rows. |
| Enter or `d` | Inspect the selected object. Follow a link from an Overview or Findings row to its evidence. |
| Esc | Close the innermost prompt, overlay or detail first. Restore the preceding view with its selection, scroll position, sort, filter and window. At the root, leave the capture running. |
| `s` | Choose a sort column. Repeat the active sort to reverse direction. Show the direction and any minimum-call threshold. |
| `c` · `m` · `e` | In Queries, rank by calls, mean time or total execution time respectively. |
| `w` · `f` · `E` | Choose a time window, freeze/unfreeze the display or export the selection. Uppercase **E** distinguishes export from elapsed-time sorting. |
| `?` · F2 | Open context-sensitive help or [Collection](live-controls.md). F2 is available from every live view, including a frozen one. |

In command and filter prompts, printable keys edit text. An overlay owns its own shortcuts. Provide mouse equivalents for tabs, column headers, rows, breadcrumbs and the blocked count while preserving full keyboard operation. A direct view jump, filter, sort or column change operates on captured data and never requests a new database sample.

**Ranking and refresh.** Apply filters and eligibility rules to the complete observed set before ranking and selecting ten. Recalculate execution shares over the same eligible population and identify that scope. Keep the [rare-call list](diagnostics.md) separately accessible. If the selected row leaves the top ten, indicate that it moved out of view. Never silently replace the object in an open detail screen. Preserve its last observation with its timestamp until the user returns.

**Terminal sizes.** Keep the full header and columns when they fit. At 80×24, compact the header, shorten key hints and hide lower-priority columns first. Preserve target, capture state, time scope, cursor, object identity, active sort metric, units and a path to help. Use a scrollable row viewport. Make hidden values available in details. Offer per-view column order and visibility preferences after the default layouts work. Use a text marker and words as well as color for selection, warnings and stale data.

**Example journey.** Filter Queries with `/stock`, inspect **Reserve stock**, then open the related wait chain. The footer reads `shop › Queries › Reserve stock › Waits`. Press F2 to increase blocker sampling briefly. Closing Collection returns to Waits. Two Esc presses return to the filtered query list. One more clears the filter.

### View contents

| Panel | First screen | Drill-down and next question |
| --- | --- | --- |
| 1 · Overview | Transactions/s, rollbacks, current active and blocked clients, sampled average active sessions, top SQL share, temp and WAL rates, data gaps | Highlight the busiest interval. Select it to change the window across panels. Show connection usage against the server limit with instance scope. |
| 2 · Queries | Switch between total work, frequency, mean, rare slow calls, CPU and other [rankings](diagnostics.md). Always show counts. | Open trends, rows/call, read and write counts, CPU source, planning, waits sampled with this ID, workload labels and linked plans. Keep nested SQL separate. |
| 3 · Waits | Current long-running and idle-in-transaction sessions, wait classes and lock chains | Show blocker, oldest observed wait, transaction age, affected sessions, sample count and last sighting. Distinguish samples from measured duration. No terminate button. |
| 4 · I/O | Database buffer reads and hits, temp volume. Separate instance read/write bytes/s, WAL generation and checkpoints. | Split by backend type, object and context. Display timing availability and distinguish writes from dirtying. |
| 5 · Tables | Largest measured tables, sequential tuples read, index activity, modification rates, estimated dead rows | Inspect partitions, update mix, HOT fraction, vacuum/analyze history and associated indexes. Mark stale estimates. |
| 6 · Indexes | Largest indexes, scans, last scan, size share per table and write-heavy tables | Pin an index or inspect the whole set. Show overlaps, protected paths, low-use history, unknown read dependencies and tested alternatives. |
| 7 · Space | Table, index and TOAST breakdown by tablespace, largest objects and growth | Show measurement time, objects covered and physical vs logical partition totals. Disable growth with only one sample. |
| 8 · Findings | [Review](static-review.md) for a single snapshot and Workload for interval findings, each showing confidence and missing evidence | Inspect a schema relationship or supporting interval, alternatives and a suggested test. Link to relevant objects and the full check card in Admin. |
| 9 · Resources | Effective settings, editable profile assumptions, mapped pod, peak demand, CPU throttling, memory and storage pressure | Preview reference values and recalculate locally. Align throughput and waits with pressure. Explain what would justify resizing and what is missing. |
| 0 · [Admin](admin.md) | PostgreSQL inventory with usage, Collection and Checks | Review installation, compare available vs running observations, inspect a check and change its enabled preference. |

**0 · Admin** is always visible. Tab cycles between **PostgreSQL**, **Collection** and **Checks**. Try `:admin checks B01` for the [UUID explanation](admin.md). The Checks list includes disabled entries and those without findings. The inventory shows every installed extension, including those unused by PGTB. Installation requires a separate target-specific review. Use the same context and breadcrumb behavior as other views.

**F2 · Collection** opens the [live control panel](live-controls.md) for sources, intervals and investigations. From a finding, preselect the [smallest useful next check](evidence-map.md) for review. Keep collection running during editing. Esc discards uncommitted changes. Require confirmation before stopping the capture. In PGTB, `:q` opens Queries. Use Ctrl+C to request a stop.

This combines the fast activity view of [pg_activity](https://github.com/dalibo/pg_activity), the workload rankings of [pganalyze](https://pganalyze.com/docs/query-performance) and the [active-session breakdown by wait](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PerfInsights.Overview.ActiveSessions.html). Samples catch ongoing work. Completion counters capture short repeated calls missed between samples.

## Investigate a table without losing the workload window

Select a table in **Tables** and open **Write cost**. Show its row changes and index traffic, plus per-row execution time only for a linked operation. Pick a baseline with similar demand. A dedicated comparison view might read as follows.

```text
orders     paid checkout    matched rates     32 clients     same row batch
                          Earlier        Now        Evidence
Insert elapsed / row        3 ms         9 ms       workload label + counters
PK reads / table insert     0.1          0.8        mixed reads possible
Lock wait observations      1%           1%         sampled
Storage latency              —            —         no volume metrics

Inspect key order    Compare index sets    Check resources    Save comparison
```

Open **Compare index sets** to see a matrix of reads and their known access paths. Select a smaller candidate set to inspect protected dependencies, unverified reads and observed fallback plans. A candidate with no experiment shows *write saving unknown*. Load a [lab comparison](oltp.md) to see measured write capacity alongside read budgets, including failed budgets. Offer no drop action.

Provide recovery actions for weak evidence. For an infrequent join, jump to its completion interval and attach a plan locally. For missing CPU data, explain the optional extension. For a memory warning, show pressure and storage coverage or how to import them. A historic window displays its actual resolution, for example *hourly summaries, 31 of 35 days retained*. Disable fine-grained claims where detail has expired.

## Short investigation · no historical baseline

From an index detail view choose **Investigate current writes**. Set a time limit and an optional insert-count target. Show the table and index, observed row changes, batch size, verified workload labels, buffer traffic and competing work. Distinguish *not measured* from *zero observed* for split events. Offer **Import operator evidence** or **Run once with operator authorization** under the [bounded diagnostic rules](live-controls.md). The latter uses a separate session after version qualification. The ordinary collector never receives its credentials.

For example, after a 500-event lab run show *184 original leaf pages touched · busiest page 2% · 0 leaf splits · latency impact unknown*. Offer **Compare equivalent batch** next. For lock queues, HOT changes and other [short investigations](patterns.md), the next step can be an immediate blocker check, a plan review or a targeted lab experiment.

In the storage view show actual bytes/day, detail and summary horizons, active identities, journal overhead and estimated time before pruning. When [archiving](storage.md) is enabled show latest verified publication, pending bytes, destination alias and durability policy. The report footer names the selected source and resolution and identifies any missing archive ranges.

## Report contract

Borrow [Oracle AWR's snapshot and baseline concept](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/gathering-database-statistics.html) and the PostgreSQL precedent of [pg_profile](https://github.com/zubkov-andrei/pg_profile). Keep PGTB history outside the observed database. Never reset shared counters to produce an interval.

1. **Scope and trust.** Target alias, version, roles and exclusions, requested and effective UTC bounds, source coverage, settings changes, gaps, resets, eviction warnings, sampling cost and run ID. Split changes of instance into sections. Include the effective revision timeline and distinguish paused, disabled, unavailable and incomplete evidence. Show the actual start and end of focused sampling. List check policy revisions and counts of evaluated, waiting, disabled, manual and inapplicable checks. Include provider availability separately from observed coverage.
2. **Workload profile.** A concise incident summary, time series with gaps visible, throughput, concurrency, waits, errors visible in counters, I/O, WAL and checkpoints. Link peaks to the relevant time slices.
3. **Largest contributors.** The same SQL rankings as the TUI with totals, per-call values and denominators. Then tables, indexes, space and maintenance. Distinguish measured facts, estimates and hypotheses.
4. **Actions and evidence.** For each finding show the affected object, why it matters, what else could explain it and a specific verification experiment. Include an explicit list of questions the capture cannot answer. Include a read/write trade-off table, resource headroom with peak coverage, and a separate list of hypotheses awaiting tests. Preserve failed experiments alongside wins.
5. **Comparison and appendix.** Show baseline and candidate side by side, plus measurement definitions, exclusions, quality flags, effective intervals and rule versions. Named windows store bounds and filters. Export important windows before retention expires.

**Example comparison.** Over two equally covered ten-minute windows, query 817 went from 120,000 calls at 3 ms to 180,000 at 2.5 ms. Total time rose from 360 s to 450 s (+25%). Calls rose 50% while mean cost fell about 17%. At the new volume the old mean would imply 540 s. Show all three changes so a lower per-call cost is visible even as the system gets busier. Treat the 90 s difference as an estimate conditional on comparable inputs.

Use rates and per-call costs for unequal durations. Mark unmatched queries as new, absent or uncomparable. Suppress percentage changes with a zero baseline. Require compatible identities, scope, coverage, filters and settings for automatic comparisons. Never pair IDs across major upgrades by number alone.

Generate HTML and versioned JSON from one report model. Use local, printable tables and inline charts, with no external requests or executable SQL. Escape all labels including database object names. Omit preview text, connection details and credentials. Offer pseudonymized labels for sharing. JSON should preserve full-width IDs as strings, explicit units and reasons for unavailable fields.

Keep the Workload first layout. From an existing selection, offer a handoff containing the entity, visible window, filters and pinned evidence reference. From Findings, show a returned recipe result with provenance and a clear exploratory label. Link to its supporting tables and static charts. Reviewing a result never executes a program.
