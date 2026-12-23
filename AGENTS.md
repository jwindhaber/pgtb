# PostgreSQL research during implementation

Treat the [research notes](knowledge/README.md) as revisable working knowledge. Product plans live in [docs](docs/README.md).

For research or planning, start with the [question routes](knowledge/open-questions.md) or [check lookup](knowledge/checks.md). Read the relevant section, its alternatives, version scope and linked evidence. Search claim IDs for corrections and dated results. Cite the applicable source and state uncertainty. For wiki updates follow [maintenance](knowledge/maintenance.md), including the source register, cross-links and change log.

For implementation changes that rely on PostgreSQL behavior, identify the relevant claims and verify them in the [bounded Docker lab](docs/validation.md). Establish an independent reference before judging PGTB's measurements and explanations.

Use the [experiment record](knowledge/experiments/README.md) to preserve new evidence, including counterexamples. Keep database and implementation verdicts separate. State what was untested or inconclusive. When an assumption fails, update the claim with its scope and evidence, review affected behavior and add a regression test for any implementation defect.
