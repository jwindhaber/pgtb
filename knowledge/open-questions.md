# Open questions and retrieval tests

[Research index](README.md) · [Experiment method](experiments/method.md) · [Run record](experiments/README.md)

Each row gives a starting point for the next investigation. The last column defines a useful first answer even before a local trial. None is a reported outcome.

| Ask in ordinary language | Follow | What a useful answer preserves |
| --- | --- | --- |
| Can 100 random UUID inserts be expensive even with zero splits? | [B01](investigations/indexes.md#b01) → [BT-01 and BT-02](internals/btree-locality.md) → [WAL decoding](internals/wal-evidence.md) | Dispersion, page splits and latency are separate. Verify a positive split control and short-window reuse. |
| Could three indexes become one? | [D05](investigations/indexes.md#d05) → [IDX-01](schema/catalog-analysis.md) → [Q10](investigations/plans.md#q10) | Global ordering and integrity can be lost. Test each removal against named read budgets. |
| Why is the index share above 100%? | [SPACE-01](statistics/index-usage.md) → [D03](investigations/indexes.md#d03) | Compare bytes divided by table storage with bytes divided by total storage. Check for double-counted TOAST or partition children. |
| Can adding payload to speed reads make writes worse? | [P04](investigations/oltp.md#p04) → [HOT-01](internals/heap-only-updates.md) → [P09](investigations/oltp.md#p09) | Same-page placement, HOT eligibility and heap visibility answer different questions. |
| Why does a rejected checkout still show SQL work? | [T02](investigations/transactions.md#t02) → [STAT-01](statistics/statement-counters.md) | Compare successful execution, failed execution, explicit rollback and business success. |
| Can we add memory just because PGTune differs? | [G02](investigations/settings.md#g02) → [TUNE-01 and TUNE-02](configuration/pgtune.md) → [C02](investigations/resources.md#c02) | Calculated slots, actual concurrent operators, mapped pressure and benefit need separate evidence. |
| Why did the top ten change after a toggle? | [DELTA-01](statistics/intervals.md) → [CONTROL-01](systems/observer.md) | Separate new visibility, source generations, changes in cadence and genuine changes in workload. |
| Is the database slow when no query looks slow? | [T01](investigations/transactions.md#t01) → [O02](investigations/operations.md#o02) → [P02](investigations/oltp.md#p02) | Look before backend assignment, after execution and at commit. A fingerprint mean cannot settle the issue. |
| Why are WAL bytes rising while application writes are flat? | [P06](investigations/oltp.md#p06) → [O03](investigations/operations.md#o03) → [O05](investigations/operations.md#o05) | Generation, retention and archival are different. Include instance-wide traffic and scope. |
| Is DuckDB needed for a 500-million-row table? | [HIST-01](systems/history.md) → [storage comparison](../docs/storage.md) | Estimate changed identities, retention tiers and scan costs. Measure before choosing an engine. |
| Can an installed extension be unused? | [OBS-01](statistics/providers.md) → [observer state](systems/observer.md) | Distinguish install, preload, visibility, collection and check policy. |
| Can an agent explain a slowdown when no query in the top ten changed? | [AGENT-02](systems/agent-access.md) → [AGENT-04](experiments/agent-investigations.md) | Compare all retained families, operation volume and unit cost. Verify mapping and retries before inferring application behavior. |
| Can I use a local terminal or fetch HTML while the observed database is offline? | [REMOTE-01 through REMOTE-04](systems/remote-access.md) → [REPORT-03](systems/headless-reports.md) | Keep historical read availability distinct from sample freshness. Reconnect safely and reuse a pinned investigation with the agent. |
| Should an agent use Code Mode, MCP or the CLI? | [CODE-01 through CODE-03](systems/code-mode.md) → [CODE-05](experiments/code-mode.md) | Compare execution placement, tool eligibility and actual bytes moved. Keep a strong direct baseline and recheck permissions inside each call. |
| Is Monty sufficiently independent and can agents invent a new analysis over large Parquet files? | [MONTY-01 through MONTY-04](systems/monty.md) → [HIST-02](systems/history.md) → [CODE-05](experiments/code-mode.md) | Check independent adoption separately from governance. Keep bulk work in DuckDB. Compare a shared recipe across clients and reject inferences finer than the capture. |
| Why use Monty if a full Python kernel is already available? | [MONTY-05](systems/monty.md) → [RECIPE-02](systems/recipes.md) | Compare equivalent session lifetimes. Separate restarts from warm analysis and paused interpreter state from external data. |
| Do agents need Jupyter, marimo or just Python? | [FRAME-01 through FRAME-04](systems/analysis-frameworks.md) → [RECIPE-02](systems/recipes.md) | Compare a persistent kernel with fresh scripts over the same cached data. Test new questions, loss of state and handoff to another client. |
| Can another agent replay a custom analysis without the original chat? | [RECIPE-01 and RECIPE-02](systems/recipes.md) → [Recipe lifecycle](../docs/agent-analysis.md) | Test with clean scratch, pinned inputs and dependencies. Separate reproduction from applying a method to another workload. |
| Can the overall average get worse when every query family improves? | [CODE-04](experiments/code-mode.md) → [AGENT-04](experiments/agent-investigations.md) | Reweight comparable families and verify the denominator. Preserve unmatched populations and alternatives. |

## Priority evidence gaps

1. Establish independent client and server evidence for STAT-01, then test DELTA-01 across reset and eviction boundaries. The same issue affects every query ranking.
2. Compare empty-schema index classification against fixture declarations, then test read budgets on populated data. Resolve HOT-01 separately from IDX-01.
3. Verify PGTune's pinned outputs independently of real memory exposure. Confirm container identity and active concurrency before reasoning about sizing.
4. Validate WAL-01 and WAL-02 for the exact major and build. Retain an explicit unknown when access, byte limits or evidence quality prevent attribution.
5. Measure storage cost and observer overhead across cardinality, polling and deployment profiles. Keep performance findings local to the measured environment.
