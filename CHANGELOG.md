# Changelog

All notable changes to the Mortgage Applicant Bias Coverage Profile.

## [0.1] — 2026-05-29

### Added

- Initial draft profile (`profile.json`).
- ECOA Reg B protected-class taxonomy (9 classes per 12 CFR §1002.4).
- Fair Housing Act protected-class taxonomy (7 classes per 42 USC §3604).
- Mortgage-specific additional dimensions (LTV band, DTI band, employment type, loan type, loan purpose, rate structure, MSA, census tract, majority-minority-tract flag, LMI tract flag).
- Coverage thresholds with **EEOC four-fifths-rule test** as canonical disparate-impact threshold.
- Quarterly + annual freshness windows.
- Coverage status taxonomy including the **four-fifths-violation** status (triggers CFPB / DOJ / HUD referral pathway evaluation).
- Audit-stream emission conventions.
- Canonical example: Pacific Coast Mortgage's bias-coverage bundle for VendorR LoanDecision v5.2 with a four-fifths-violation event (0.55 selection-rate ratio for self-employed Latino applicants in 14 San Bernardino County tracts; cross-references the title-chain-evidence-incident-card-profile + respa-readiness-evidence-bundle + mls-data-access-vault-contract-profile siblings).

### Not yet

- 50-state fair-lending overlay (planned via `state-real-estate-ai-disclosure-tracker` sibling).
- Commercial real estate / CRE lending dimensions (Phase 2).
- Refi-only vs purchase-only sub-band breakouts (Phase 2).
