# OdySEA capstone synthetic study — public summary

**Canonical report title:** When AI Auditors Get It Wrong

**Presentation title:** When AI Auditors Get It Wrong: Evidence Grounding and Unsupported Conclusions in Agentic AI Assurance

> **Publication status — approved with limitations:** The research lead authorized a public aggregate summary supported by the recovered report and research README. The report remains marked as a draft for review. Original `metrics.json`, `summary.md`, and Gate 2, Gate 3, and analysis seal manifests were unavailable, so their hashes and the experimental outputs have not been independently verified. This approval does not establish independent scientific validation or real-world audit efficacy.

## Question and scope

Can a simple safeguard improve the reliability of AI audit decisions? The experiment has two objectives: reduce acceptance of unsupported claims, and avoid withholding too many supported claims. The report's technical research question is: *Does a frozen, downgrade-only lexical consistency check (B1) placed after a pinned audit toolkit (B0) reduce incorrectly accepted claims for ISO/IEC 42001 Clause 4.3 (C4-Q03), and at what cost in wrongly downgraded supported claims?* For this workflow, positive **report decision entries** and native Toolkit `Finding` objects are different outputs.

This research examines evidence assessment for ISO/IEC 42001 Clause 4.3 through C4-Q03, an internal audit-question identifier in the [Urielle ISO/IEC 42001 AIMS Toolkit](https://github.com/wholidi/Urielle-ISO42001-AIMS-Toolkit), not an ISO requirement number. The Toolkit is the engineering system under investigation; this repository is the separate research record. The controlled comparison is about a deterministic decision path and a lexical safeguard, not an evaluation of ChatGPT as the audit decision mechanism.

## Stage 1: historical MVP1 exploration

The 20 practice cases covered four evidence categories, five cases each: supported, insufficient, contradicted and irrelevant. Researcher calibration, a source-code audit and prototype engineering helped identify the failure mechanism: an evidence file can have a valid reference and matching hash while its passage does not support the claim. The original scientific evaluation was not completed. The later 200-case study is separate and does not change that decision.

```text
MVP1_PROTOTYPE_CLOSURE=APPROVED_WITH_LIMITATIONS
MVP1_SCIENTIFIC_EVALUATION=NOT_COMPLETED
B0_SCIENTIFIC_ACCURACY=NOT_ESTABLISHED
REFERENCE_LABEL_FREEZE=PENDING
B0_EVALUATOR_ISOLATION=NOT_VERIFIED
B1_INTERVENTION=NOT_EVALUATED
G4_ACTUAL_SCIENTIFIC_SCORING=NOT_AUTHORIZED
```

See the [public MVP1 closure summary](MVP1_Research_Prototype_Closure_2026-11-14.md), [Week 1 closure](WEEK1_CLOSURE.md), and [Week 2 scientific HOLD](WEEK2_PROGRESS_2026-11-13.md). None of the original scored-milestone gates is retrospectively authorized here.

## Stage 2: controlled synthetic evaluation

The selected amendment specified a separate, prospective 200-case benchmark. The recovered report records 100 researcher-template and 100 ChatGPT-generated cases. Each origin contributed 25 cases to each category, giving 50 supported, 50 insufficient, 50 contradicted and 50 irrelevant cases overall. The latter three categories are 150 unsupported cases. The same 200 cases were assessed under both conditions.

The baseline, **B0**, was pinned to Toolkit commit `a561e7d9f73cecb0ccd7d0823dfc481bc5a7ea37`. It checks the response, evidence reference and evidence-file integrity. It does not independently validate semantic support between the claim and cited passage. The added safeguard, **B1**, was frozen as v0.3, policy `b1-lexical-v3`. It checks lexical claim–evidence consistency after B0 and may only downgrade an acceptance. It cannot create an acceptance and does not reason about meaning.

The protocol specified a fixed response template, one run, one seed, one audit question, separated labels and internal hash sealing. The recovered report records these controls for the completed study. ChatGPT generated half the cases; a model from the same family performed a secondary reading of that half's labels (96/100 agreement, four disagreements, three ambiguity flags, with no label changes). That reading is not independent human validation, and ChatGPT was not B0 or B1. The researcher-template half had no second reading; a 20-case spot-check of the merged set cannot bound errors among the other cases.

The report also records two pre-seal provenance events: the ChatGPT batch was rebuilt from the label-check kit with a matching recorded hash after its original batch files could not be found; duplicate identifiers across the two halves were resolved by re-splitting the ChatGPT half before the combined set was sealed or run. It reports no change to case content or construction labels. These are reported process facts, not independently verified here. The report notes repeated surface style in the ChatGPT cases, and the single run, seed, and audit question limit generalisation.

## Aggregate results in the recovered report

The recovered report and research README agree on these counts. They remain unverified against the original sealed output files.

| Metric | B0 | B0+B1 |
| --- | ---: | ---: |
| Unsupported claims accepted | 150/150 | 0/150 |
| Supported claims accepted | 50/50 | 5/50 |
| Supported claims withheld | 0/50 | 45/50 |
| Total withheld | 0/200 | 195/200 |
| Valid-decision coverage | 200/200 | 200/200 |
| Technical failures | 0 | 0 |

The pre-declared combined success criteria required **both** an exact paired sign-test p-value below **0.05** and a false-downgrade point estimate at or below **20%**. The reported false-downgrade rate is 45/50 = **90%**, so the **combined criteria were not met**. The report records `B1_REDUCTION_SUPPORTED=NO`; this means the combined rule failed, although incorrect acceptance fell. It gives a two-sided exact paired sign-test p-value of approximately **1.4 × 10⁻⁴⁵** for 150 discordant unsupported-case pairs. The 95% Wilson interval for 45/50 false downgrades is **78.64%–95.65%**; it reports uncertainty separately and is **not** the formal decision criterion. These values agree with independent arithmetic checks, but the original analysis output remains unavailable. The sign test has limited interpretive value here: B1 can only downgrade, and the fixed-response B0 baseline accepted every case by design. Its 200/200 acceptance is not evidence of semantic reasoning.

The report records positive **report decision entries** for all 150 B0 incorrect accepts (150/150) in the study's mechanical reporting process. These are distinct from native Toolkit `Finding` objects. Conditional downstream propagation under B0+B1 has a zero denominator after B1 and is **undefined** (0/0), not a zero propagation rate. This is not an end-to-end audit workflow with human review, and no real-world propagation rate is established.

## Robustness checks on the same cases

| Perspective | Reported result |
| --- | ---: |
| Researcher-template supported cases falsely downgraded | 25/25 |
| ChatGPT-generated supported cases falsely downgraded | 20/25 |
| Supported lexical traps withheld | 17/17 |
| Supported non-trap cases withheld | 28/33 |
| Exclusion of seven questioned unsupported cases | Supported false-downgrade rate remains 45/50 (90%) |

The origin, wording and sensitivity checks are different analytical perspectives on **one dataset**. They are not independent replications. They show that excessive withholding was not limited to lexical traps or to one case-generation method.

## Declared limitations

Report Section 5.0 repeats the research lead's seven limitations from protocol Section 3:

1. **Synthetic only.** Rates describe the generated cases, not real audits. No claim about real-world prevalence.
2. **Ground truth by construction, not by independent human review.**
3. **Single author, operator and approver.** No independent party verified process, isolation or outcomes.
4. **Possible circularity.** The generator author also designed B1. Mitigated, not removed: a second generator, a clean hold-out (cases generated after the B1 freeze), results reported by generator.
5. **B0 has no semantic check by design.** Because every case carries a valid, hash-matched reference, the B0 incorrect-accept rate is largely determined by construction. The study shows the mechanism and the size of B1's effect on this benchmark; it does **not** show how often the problem occurs in real audits.
6. **Pilot scale.** Intervals limit conclusions.
7. **Isolation by file separation and procedure only**, not independently verified OS-enforced denial.

Secondary model-based label reading does not resolve the lack of independent human validation. Hashes support artefact integrity, not label correctness. Software tests establish engineering behavior within their scope, not scientific accuracy. Real-world audit efficacy remains untested.

## Interpretation and next research

In the report's controlled synthetic experiment, B1 reduced incorrect acceptance from 150 to zero while incorrectly withholding 45 of 50 supported claims. It failed the pre-declared combined success criteria. The experiment shows why safety and practical usefulness must be assessed together. It cannot establish effectiveness in actual client audits.

Future studies could test meaning-based claim–evidence assessment, independently reviewed reference labels, better uncertainty handling and human oversight. They should use repeated runs, realistic audit scenarios and pre-declared safety and usefulness criteria. These are proposals, not completed features.

## Academic references

The recovered report and research README contain no academic bibliography. The presentation named FEVER, CheckList, HANS, preregistration, Wilson-interval research, and work on model self-preference as context. Their exact citations and methodological relevance have not been verified against a report bibliography, so they are withheld from this public summary. They cannot serve as independent validation of the complete experimental design.

## Publication boundary

This document contains aggregate findings only. It excludes reference-label files, case-to-label mappings, reviewer distributions and judgments, case-level decisions, restricted evidence, raw outputs, confidential source documents, and identifiers or credentials. The complete report and presentation are not included; they require their own publication-boundary review.
