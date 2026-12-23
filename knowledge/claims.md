# Claim and method directory

[Research index](README.md) · [Check directory](checks.md) · [Experiments](experiments/README.md) · [Change log](log.md)

Search an ID within its linked page. Each row points to one canonical section. The last column gives representative downstream questions for impact analysis, not an exhaustive dependency list. A blank marked “shared” concerns the wider research process.

**Evidence at import.** No local trials. The basis column describes the reasoning. An interpretation of a documented mechanism can still be wrong. Check the original section and dated results for later evidence. On correction, mark the entry here, preserve the counterexample and link any successor.

| ID | Topic | Basis | Related checks |
| --- | --- | --- | --- |
| [AGENT-01](systems/agent-access.md) | One historical query model, several clients | Design alternatives | shared |
| [AGENT-02](systems/agent-access.md) | Questions beyond the diagnostic catalog | Design inference | shared |
| [AGENT-03](systems/agent-access.md) | Authority and uncertainty | Design inference | shared |
| [AGENT-04](experiments/agent-investigations.md) | Judge the answer against independent evidence | Hypothesis | [D01](investigations/indexes.md#d01) · [T02](investigations/transactions.md#t02) |
| [BT-01](internals/btree-locality.md) | Scattered writes without splits | Hypothesis | [B01](investigations/indexes.md#b01) |
| [BT-02](internals/btree-locality.md) | Key arrival order and short-term reuse | Hypothesis | [B01](investigations/indexes.md#b01) |
| [CODE-01](systems/code-mode.md) | Discovery and execution solve different problems | Source synthesis | shared |
| [CODE-02](systems/code-mode.md) | Where the program should run | Design alternatives | shared |
| [CODE-03](systems/code-mode.md) | What a script may see and do | Design inference | shared |
| [CODE-04](experiments/code-mode.md) | Distinguish workload mix from within-family change | Synthetic example | [D01](investigations/indexes.md#d01) |
| [CODE-05](experiments/code-mode.md) | Measure value against a strong direct baseline | Hypothesis | shared |
| [CONTROL-01](systems/observer.md) | Four independent states | Design inference | shared |
| [DELTA-01](statistics/intervals.md) | Identity comes before subtraction | Derivation | [D01](investigations/indexes.md#d01) · [D04](investigations/indexes.md#d04) · [O01](investigations/operations.md#o01) |
| [DELTA-02](statistics/intervals.md) | Which denominator answers the question? | Derivation | [D01](investigations/indexes.md#d01) · [D04](investigations/indexes.md#d04) · [O01](investigations/operations.md#o01) |
| [FK-01](schema/catalog-analysis.md) | Referencing-side path | Hypothesis | [P05](investigations/oltp.md#p05) |
| [FRAME-01](systems/analysis-frameworks.md) | Separate the runtime, session, document and recipe | Design alternatives | shared |
| [FRAME-02](systems/analysis-frameworks.md) | Existing agent and notebook integrations | Source synthesis | shared |
| [FRAME-03](systems/analysis-frameworks.md) | One investigation from exploration to clean replay | Design inference | shared |
| [FRAME-04](systems/analysis-frameworks.md) | Which candidate earns its operational cost? | Hypothesis | shared |
| [HIST-01](systems/history.md) | The independent variable is changed identities | Derivation | shared |
| [HIST-02](systems/history.md) | Resolution and recoverability | Design inference | shared |
| [MONTY-01](systems/monty.md) | Maintenance, use and dependence on Pydantic | Source synthesis | shared |
| [MONTY-02](systems/monty.md) | Where Rust, Python and DuckDB each contribute | Design alternatives | shared |
| [MONTY-03](systems/monty.md) | A new investigation without a new built-in check | Synthetic example | [D01](investigations/indexes.md#d01) |
| [MONTY-04](systems/monty.md) | Cross-client contract and decision test | Hypothesis | shared |
| [MONTY-05](systems/monty.md) | Why build Monty when full Python exists? | Source synthesis | shared |
| [HOT-01](internals/heap-only-updates.md) | Changing an included value | Hypothesis | [P04](investigations/oltp.md#p04) · [D03](investigations/indexes.md#d03) |
| [IDX-01](schema/catalog-analysis.md) | Prefix overlap is asymmetric | Hypothesis | [D05](investigations/indexes.md#d05) · [Q05](investigations/plans.md#q05) · [Q10](investigations/plans.md#q10) |
| [IDX-02](schema/catalog-analysis.md) | When apparently identical indexes differ | Hypothesis | [D05](investigations/indexes.md#d05) · [Q05](investigations/plans.md#q05) · [Q10](investigations/plans.md#q10) |
| [IO-01](statistics/compatibility.md) | Byte attribution | Interpretation | [C02](investigations/resources.md#c02) · [P06](investigations/oltp.md#p06) |
| [LAB-01](experiments/method.md) | Three comparisons | Method | shared |
| [OBS-01](statistics/providers.md) | Availability has several dimensions | Interpretation | [D01](investigations/indexes.md#d01) · [O06](investigations/operations.md#o06) · [B01](investigations/indexes.md#b01) |
| [OPS-01](systems/observer.md) | A service address is not a server identity | Interpretation | [O04](investigations/operations.md#o04) · [O10](investigations/operations.md#o10) |
| [PLAN-01](statistics/plan-evidence.md) | Four kinds of evidence | Method | [Q01](investigations/plans.md#q01) · [Q02](investigations/plans.md#q02) · [Q05](investigations/plans.md#q05) · [P08](investigations/oltp.md#p08) |
| [RECIPE-01](systems/recipes.md) | Expressiveness depends on the data and the runtime | Source synthesis | shared |
| [RECIPE-02](systems/recipes.md) | Saving source and reproducing a finding are separate tests | Method | shared |
| [REMOTE-01](systems/remote-access.md) | The ordinary operator experience | Design alternatives | shared |
| [REMOTE-02](systems/remote-access.md) | One application service behind several clients | Design inference | shared |
| [REMOTE-03](systems/remote-access.md) | Reaching a collector inside Kubernetes | Design alternatives | shared |
| [REMOTE-04](systems/remote-access.md) | Failure modes and the smallest useful trial | Hypothesis | shared |
| [REPORT-01](systems/reporting.md) | Two clocks and three questions | Method | [D01](investigations/indexes.md#d01) · [T01](investigations/transactions.md#t01) |
| [REPORT-02](systems/reporting.md) | Comparisons and business impact | Derivation | [D01](investigations/indexes.md#d01) · [T01](investigations/transactions.md#t01) |
| [REPORT-03](systems/headless-reports.md) | Separate report requests from collection changes | Design alternatives | shared |
| [RES-01](systems/resource-evidence.md) | Attribute the sample before sizing | Method | [C01](investigations/resources.md#c01) · [C02](investigations/resources.md#c02) · [C03](investigations/resources.md#c03) · [C04](investigations/resources.md#c04) |
| [SPACE-01](statistics/index-usage.md) | Two ways of accounting for size | Derivation | [D03](investigations/indexes.md#d03) · [S04](investigations/schema.md#s04) |
| [STAT-01](statistics/statement-counters.md) | Successful calls before rollback | Hypothesis | [D01](investigations/indexes.md#d01) · [T02](investigations/transactions.md#t02) |
| [TUNE-01](configuration/pgtune.md) | Reproduce a reference calculation | Model | [G01](investigations/settings.md#g01) · [G02](investigations/settings.md#g02) · [G03](investigations/settings.md#g03) · [G04](investigations/settings.md#g04) · [G05](investigations/settings.md#g05) · [G06](investigations/settings.md#g06) |
| [TUNE-02](configuration/pgtune.md) | Same settings, different exposure | Hypothesis | [G01](investigations/settings.md#g01) · [G02](investigations/settings.md#g02) · [G03](investigations/settings.md#g03) · [G04](investigations/settings.md#g04) · [G05](investigations/settings.md#g05) · [G06](investigations/settings.md#g06) |
| [USE-01](statistics/index-usage.md) | Searches, rows and calls use different units | Interpretation | [D04](investigations/indexes.md#d04) · [Q05](investigations/plans.md#q05) · [P09](investigations/oltp.md#p09) |
| [WAL-01](internals/wal-evidence.md) | A record can describe several blocks | Interpretation | [B01](investigations/indexes.md#b01) · [P06](investigations/oltp.md#p06) |
| [WAL-02](internals/wal-evidence.md) | Event classification depends on the build | Build-specific hypothesis | [B01](investigations/indexes.md#b01) · [P06](investigations/oltp.md#p06) |
