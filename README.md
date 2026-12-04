# Urielle AIMS Audit Reliability

**Canonical report title:** When AI Auditors Get It Wrong

**Earlier repository subtitle:** Evaluating Evidence Grounding and Unsupported Conclusions in Agentic AI Systems

**Capstone presentation title:** When AI Auditors Get It Wrong: Evidence Grounding and Unsupported Conclusions in Agentic AI Assurance

OdySEA Fall 2026 AI Safety Fellowship research on evidence assessment for ISO/IEC 42001 Clause 4.3. C4-Q03 is an internal Toolkit audit-question identifier, not an ISO requirement number. The [Urielle ISO/IEC 42001 AIMS Toolkit](https://github.com/wholidi/Urielle-ISO42001-AIMS-Toolkit) is the original AI governance and assurance engineering system under investigation. This repository is the separate AI safety research record.

> **Publication status — approved with limitations:** The research lead authorized this report-supported aggregate summary. The recovered report remains marked as a draft for review. The original `metrics.json`, `summary.md`, and Gate 2, Gate 3, and analysis seal manifests were unavailable for independent artefact and hash verification. This approval does not establish independent scientific validation or real-world audit efficacy.

## Research question

**Can a simple safeguard improve the reliability of AI audit decisions?** The test asks whether it reduces acceptance of unsupported claims while avoiding excessive withholding of supported claims.

The report's technical question is: *Does a frozen, downgrade-only lexical consistency check (B1) placed after a pinned audit toolkit (B0) reduce incorrectly accepted claims for ISO/IEC 42001 Clause 4.3 (C4-Q03), and at what cost in wrongly downgraded supported claims?* Here, a positive **report decision entry** is distinct from a native Toolkit `Finding` object. Complete downstream propagation was not established by the historical MVP1 study.

## Two separate research stages

| Stage | Purpose and scope | Status |
| --- | --- | --- |
| 1. MVP1 exploration | 20 practice cases, five in each of `SUPPORTED`, `INSUFFICIENT`, `CONTRADICTED`, and `IRRELEVANT`; researcher calibration; identification of an evidence-grounding failure mechanism; engineering prototype development. | Prototype closure approved with limitations. The original scientific milestone remains incomplete. |
| 2. Controlled synthetic evaluation | A separate set of 200 synthetic cases, with 100 researcher-template and 100 ChatGPT-generated cases; 50 per evidence category; 150 unsupported and 50 supported. The same cases were evaluated under B0 and B0+B1. | Completed in the recovered report; original experimental artefacts remain unavailable for independent verification. |

The synthetic protocol pinned B0 to Toolkit commit `a561e7d9f73cecb0ccd7d0823dfc481bc5a7ea37` and froze B1 at v0.3 (`b1-lexical-v3`). It specified a fixed response template, one run, one seed, one audit question, separated labels and hash-sealed artefacts. ChatGPT generated half the cases; a model from the same family performed a secondary label reading of that half. ChatGPT was **not** the audit decision mechanism evaluated as B0 or B0+B1. File hashes establish integrity, not label correctness.

**B0** checks response and evidence references and evidence-file integrity. Under the fixed-response template, B0 accepted all 200 synthetic cases by design. That acceptance rate is not evidence of semantic reasoning: B0 does not independently check whether a passage supports a claim. **B1** is an additional rule-based lexical consistency check that post-processes B0 decisions. It can downgrade an acceptance to withholding, but cannot create a new acceptance. It is not semantic reasoning.

## Reported results, pending artefact verification

| Measure | B0 | B0+B1 |
| --- | ---: | ---: |
| Unsupported claims accepted | 150/150 | 0/150 |
| Supported claims accepted | 50/50 | 5/50 |
| Supported claims withheld | 0/50 | 45/50 |
| Total withheld | 0/200 | 195/200 |
| Valid-decision coverage | 200/200 | 200/200 |
| Technical failures | 0 | 0 |

The pre-declared combined success criteria required **both** an exact paired sign-test p-value below 0.05 and a false-downgrade point estimate at or below 20%. The report records **90% false downgrades** (45/50 supported claims) and `B1_REDUCTION_SUPPORTED=NO`: the observed reduction did not meet the combined rule. A Wilson confidence interval describes uncertainty separately; it is not the formal decision criterion. The subgroup checks report 25/25 false downgrades in researcher-template supported cases, 20/25 in ChatGPT-generated supported cases, 17/17 in supported lexical traps, and 28/33 in supported non-trap cases. Excluding seven questioned unsupported cases leaves the supported-case false-downgrade rate at 45/50. These are different analyses of the same dataset, not independent replications.

The tested safeguard reduced incorrect acceptance from 150 to zero in this controlled synthetic experiment, but incorrectly withheld 45 of 50 supported claims. The result illustrates why safety and practical usefulness must be evaluated together. It does **not** establish real-world audit efficacy. The downgrade-only design and fixed-response baseline limit what a paired sign test can add to this interpretation. See the [detailed study summary](docs/ODYSEA_CAPSTONE_SYNTHETIC_STUDY.md).

## Historical MVP1 status

These recorded statuses apply to the original 20-case MVP1 study. The later synthetic experiment does not amend them or retrospectively authorize its scored milestone.

```text
MVP1_PROTOTYPE_CLOSURE=APPROVED_WITH_LIMITATIONS
MVP1_SCIENTIFIC_EVALUATION=NOT_COMPLETED
B0_SCIENTIFIC_ACCURACY=NOT_ESTABLISHED
REFERENCE_LABEL_FREEZE=PENDING
B0_EVALUATOR_ISOLATION=NOT_VERIFIED
B1_ENGINEERING=COMPLETE_V0_3_NOT_EVALUATED
B1_INTERVENTION=NOT_EVALUATED
G4_ACTUAL_SCIENTIFIC_SCORING=NOT_AUTHORIZED
```

The research-lead-reported prototype closure has a documented provenance limitation: the local decision copy carried a conflicting draft header, and the typed attestation was not independently authenticated. The historical [Week 1 advisory closure](docs/WEEK1_CLOSURE.md), [Week 2 scientific HOLD](docs/WEEK2_PROGRESS_2026-11-13.md), and [public MVP1 closure summary](docs/MVP1_Research_Prototype_Closure_2026-11-14.md) retain their original scopes. Engineering tests establish software behavior within their test scope, not scientific accuracy.

For the **separate synthetic study**, the `SYNTHETIC_*`, `B1_SYNTHETIC_EVALUATION`, `INDEPENDENT_VALIDATION`, and `REAL_WORLD_AUDIT_EFFICACY` lines below are descriptive summary labels introduced for this README, not original governance decision identifiers. `B1_REDUCTION_SUPPORTED=NO` is the interpretation recorded in the recovered report.

```text
SYNTHETIC_CASES=200
SYNTHETIC_EVALUATION=COMPLETED_REPORT_VERIFIED_ARTEFACTS_PENDING
B1_SYNTHETIC_EVALUATION=COMPLETED_REPORT_VERIFIED_ARTEFACTS_PENDING
B1_REDUCTION_SUPPORTED=NO
INDEPENDENT_VALIDATION=NOT_ESTABLISHED
REAL_WORLD_AUDIT_EFFICACY=NOT_ESTABLISHED
```

## Limits and next steps

The protocol declared seven limitations: synthetic cases only; ground truth by construction; one author, operator and approver; possible circularity between case generation and safeguard development; a baseline without semantic checking by design; pilot scale; and limited independent verification of evaluator isolation. Secondary model review is not independent human validation. Real audit performance remains untested.

Proposed future work includes meaning-based claim–evidence assessment, independent human reference labels, better uncertainty handling, human oversight, repeated runs, realistic audit scenarios, and pre-declared safety and usefulness criteria. These are research proposals, not completed implementations.

## Public research record

- [Detailed synthetic-study summary](docs/ODYSEA_CAPSTONE_SYNTHETIC_STUDY.md)
- [Research methodology](docs/METHODOLOGY.md)
- [Benchmark publication boundary](benchmark/README.md)
- [MVP1 public closure summary](docs/MVP1_Research_Prototype_Closure_2026-11-14.md)
- [C4-Q03 auditor working paper](docs/MVP1_C4Q03_Auditor_Working_Paper_Case_Study.md)
- [Source audit](docs/PHASE1_TECHNICAL_AUDIT.md)

Restricted labels, case-to-label mappings, reviewer judgments, individual decisions, evidence documents, raw outputs, and confidential source material are outside this public documentation update.
