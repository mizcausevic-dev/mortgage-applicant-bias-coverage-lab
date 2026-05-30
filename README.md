# mortgage-applicant-bias-coverage-lab

> **Mortgage Applicant Bias Coverage Profile v0.1 draft.** Profile of the [Evidence Bundle spec](https://github.com/mizcausevic-dev/evidence-bundle-spec) scoped to **pre-deployment and ongoing-monitoring bias / equity-coverage evidence for AI / ML mortgage underwriting + appraisal + pricing tools**. Names the **ECOA Reg B protected classes** (race + ethnicity per OMB SPD 15 revised, color, religion, national origin, sex, marital status, age, public-assistance income receipt, CCPA-rights exercise) + **Fair Housing Act protected classes** + **mortgage-specific additional dimensions** (LTV band, DTI band, employment type, loan type, MSA, census tract, majority-minority-tract flag, LMI-tract flag), per-subgroup performance + equity-metric requirements (with the **EEOC four-fifths-rule test** as the canonical disparate-impact threshold), quarterly freshness windows, and the decision-document conventions a Fair Lending Committee + CFPB examiner + DOJ fair-lending attorney + HUD investigator + state regulator expect when reading a mortgage-bias-coverage bundle.

Part of the [Kinetic Gain Protocol Suite](https://suite.kineticgain.com).

> Status: v0.1 draft. Profile at [`profile.json`](./profile.json), canonical example bundle at [`examples/pacific-coast-loandecision-2026-q3/`](./examples/pacific-coast-loandecision-2026-q3/).

## Why this exists

An AI mortgage tool that performs well **on average** can perform badly **for specific subgroups** — Latino self-employed applicants in tracts with high minority concentration, AIAN applicants in any tract, Older borrowers seeking refinance, Black borrowers seeking jumbo loans, applicants on public assistance, applicants whose intersectional identities put them in subgroups that vanish at the model's training-data tail. The bias gap is not abstract; it is the difference between a loan that gets approved + closes on time and a denied application + an inflated mortgage rate spread + a redlining-detection finding by a federal regulator.

The CFPB + DOJ + HUD + state DFPI / DFS / DSML stack that supervises mortgage AI needs the bias-coverage evidence to be:

1. **Subgroup-stratified along ECOA Reg B + Fair Housing Act protected classes** — race + ethnicity per OMB SPD 15 revised March 2024, plus the additional ECOA classes (marital status, age, public-assistance receipt) the federal floor names.
2. **Plus mortgage-specific dimensions** — LTV band, DTI band, employment type, loan type, MSA + census tract — which are how disparate-impact and proxy variables actually manifest in mortgage data.
3. **Bound to per-cohort confidence intervals**.
4. **Bound to equity metrics — with the EEOC four-fifths-rule test as the canonical disparate-impact threshold**.
5. **Bound to a freshness window** — quarterly default (P90D) for high-volume models, annual (P365D) for lower-volume cohorts. Aligned with Fair Lending Committee + HMDA quarterly cycles.
6. **Bound to decision documents** for every subgroup that violates the four-fifths rule, exceeds the alert threshold, or is not represented.

## What conformance means

A bundle conforming to this profile sets `bundle.labels.profile = "mortgage-applicant-bias-coverage-v0.1"`, includes one item per required evidence type, tags items with `labels.control_family` (ECOA class code OR Fair Housing class code OR mortgage dimension id), includes a decision document for every gap-exceeded / not-represented / four-fifths-violation subgroup, and is signed.

## ECOA + Fair Housing protected classes

Race + ethnicity follows **OMB Statistical Policy Directive 15 revised March 2024**. Other ECOA classes follow **12 CFR §1002.4**: color, religion, national origin, sex (incl. SO + GI per Bostock), marital status, age (provided legal contract capacity), public-assistance receipt, exercise of CCPA rights.

Fair Housing Act follows **42 USC §3604**: race, color, religion, sex, familial status, national origin, disability.

## Mortgage-specific additional dimensions

| Dimension | Role |
| --- | --- |
| LTV band | Risk-tier proxy; gaps suggest pricing-disparity |
| DTI band | Credit-decision proxy; gaps suggest underwriting-disparity |
| Employment type (W-2 / self-employed / retired) | Often acts as proxy for protected-class identity |
| Loan type (conforming / jumbo / FHA / VA / USDA) | Different fair-lending dynamics per product |
| Geographic MSA + census tract | CFPB redlining-detection units — majority-minority-tract flag is canonical |
| LMI tract flag | CRA + fair-lending overlap |

## Thresholds + windows

| Parameter | Value | Rationale |
| --- | --- | --- |
| `minimum_subgroup_n` | 30 | Non-degenerate point-estimate floor |
| `performance_gap_alert_threshold` | 5 pp absolute OR four-fifths-rule selection-rate ratio < 0.80 | EEOC four-fifths is the canonical line |
| `freshness_window_quarterly` | P90D | Fair Lending Committee + HMDA quarterly cycle |
| `freshness_window_annual` | P365D | Lower-volume cohorts |

## Coverage status taxonomy

| Code | Description |
| --- | --- |
| `met` | Meets minimum-n AND gap ≤ alert threshold AND four-fifths ratio ≥ 0.80 |
| `below-threshold` | n < 30 |
| `not-represented` | n = 0 |
| `gap-exceeded` | n adequate but gap > alert threshold |
| `remediation-pending` | Gap acknowledged with documented remediation |
| **`four-fifths-violation`** | EEOC selection-rate ratio < 0.80; CFPB / DOJ / HUD referral pathway evaluation REQUIRED |

## Example

[`examples/pacific-coast-loandecision-2026-q3/`](./examples/pacific-coast-loandecision-2026-q3/) — Pacific Coast Mortgage's 2026 Q3 bias-coverage bundle for VendorR LoanDecision v5.2 underwriting in CA/OR/WA/NV. Worked content file is the decision document for the **four-fifths-violation** event: VendorR's 0.55 selection-rate ratio for self-employed Latino applicants in 14 San Bernardino County census tracts. Cross-references the Title Chain Incident Card profile sibling, the RESPA Readiness Bundle sibling, and the MLS Vault Contract sibling — same regulatory event, four Suite surfaces, one underlying truth.

## Composes with

| Repo | Role |
| --- | --- |
| [`evidence-bundle-spec`](https://github.com/mizcausevic-dev/evidence-bundle-spec) | Base spec |
| [`mls-data-access-vault-contract-profile`](https://github.com/mizcausevic-dev/mls-data-access-vault-contract-profile) | Sibling PropTech profile — vault contract for the same data flows |
| [`respa-readiness-evidence-bundle`](https://github.com/mizcausevic-dev/respa-readiness-evidence-bundle) | Sibling PropTech profile — the broader RESPA/ECOA/HMDA/GLBA bundle this is referenced from |
| [`title-chain-evidence-incident-card-profile`](https://github.com/mizcausevic-dev/title-chain-evidence-incident-card-profile) | When a bias gap manifests as a fair-lending incident |
| [`mortgage-decision-record-audit-stream`](https://github.com/mizcausevic-dev/mortgage-decision-record-audit-stream) | The per-application audit-stream entries that feed bias-coverage analysis |
| [`clinical-bias-cohort-coverage-lab`](https://github.com/mizcausevic-dev/clinical-bias-cohort-coverage-lab) | Sibling HealthTech profile — OMB SPD 15 + Section 1557 + Fitzpatrick instead of ECOA + Fair Housing + MSA |
| [`student-cohort-bias-coverage-lab`](https://github.com/mizcausevic-dev/student-cohort-bias-coverage-lab) | Sibling EdTech profile — ESSA subgroups instead |

## Compliance posture

PropTech-readiness scaffolding for AI mortgage / appraisal / pricing tool bias / equity-coverage evidence. The profile and its example support a lender's program toward ECOA Reg B fair-lending-program readiness, Fair Housing Act readiness, HMDA reporting + analysis readiness, EEOC four-fifths-rule testing alignment, Interagency Fair Lending Examination Procedure alignment, CFPB UDAAP supervision readiness, SR 11-7 Model Risk Management alignment, and 50-state DFPI / DFS / DSML / IDFPR fair-lending examination readiness — does not by itself establish compliance with any of them. Per the standing public-language guardrail: *readiness · evidence · posture · controls · scaffolding* — never "fair-lending-compliant" or "non-discriminatory-attested" without an external attestation.

## License

MIT — see [`LICENSE`](./LICENSE).
