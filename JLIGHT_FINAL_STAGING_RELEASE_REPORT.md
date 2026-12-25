# JLIGHT Final Staging Release Report

**Date:** 25 December 2026  
**Repository:** `Fiadatumelo/jlight-health`  
**Target branch:** `staging/unified-main-20261101`  
**Release decision:** **NOT READY FOR STAGING SIGN-OFF**

## 1. Executive decision

The staging application-code repairs have been published, Render has deployed the staging branch successfully, and the CI gates for safe regression, Bioinformatics patient-link tests and authenticated Supabase RLS have passed. The authenticated backend verification also established that the core staging workspace, Patient Journey and canonical Bioinformatics paths work and preserve tenant boundaries.

JLIGHT is **not yet a fully accepted staging release**. Both original Synthea archives passed the existing read-only validator, and the three HTTP 503 endpoints have been inspected and explicitly classified as reserved, inactive, fail-closed stubs with no frontend callers. The remaining staging acceptance blockers are the permanent Netlify branch deployment and authenticated cross-module browser walkthrough.

No production promotion is recommended.

## 2. Staging commits and production baseline

| Item | SHA / state |
|---|---|
| Staging baseline before final repairs | `306fd594e3686ae86e621d735bfebde15ea66568` |
| Staging repair commit | `8afbba534a0cda6d58db93f3606067e54ef1951c` |
| Final application/test code commit validated by safe regression | `799035ddf4092c90f915dc2add9b847a9f0570c6` |
| Production `main` checked after staging publication | `2e2c25aedc7f1d47af0592afaed7ae4bdfcc77b6` (unchanged) |

The six-file repair commit aligned the three CI workflow branch filters, added Synthea validator unit coverage, corrected the canonical patient/Bioinformatics request helper to use the environment-aware API resolver and fail closed on unapproved hosts, added a regression assertion for that routing rule, and updated the Bioinformatics completion tracker. A follow-up staging-only commit fixed the regression assertion's newline matcher. Both ref updates were fast-forward-only; no force-push, reset or rebase was used.

## 3. CI execution evidence

| Workflow | Run ID / run | Commit tested | Result | Evidence |
|---|---|---|---|---|
| JLIGHT safe regression checks | `51799201060` / 874 | `799035ddf4092c90f915dc2add9b847a9f0570c6` | **PASS** | All workflow steps completed successfully, including frontend syntax/contract, privacy guards, parser, backend/security/JC, interoperability, Bioinformatics mapping, TBProfiler fixtures, analytics, WHO TB, Patient Journey reconciliation and Synthea validator unit tests. |
| Bioinformatics patient-link tests | `51799007954` / 128 | `8afbba534a0cda6d58db93f3606067e54ef1951c` | **PASS** | 8 tests passed. The later child commit changed only the frontend regression-test guard; no Bioinformatics application source changed after this run. |
| Authenticated Supabase RLS release gates | `51799007970` / 367 | `8afbba534a0cda6d58db93f3606067e54ef1951c` | **PASS** | 20/20 authenticated tenant, patient-match, report-permission and Trial-isolation tests passed against the configured staging database; staging project-ref precondition passed. |

The first safe-regression attempt (`51799007927`) failed because the newly added guard searched for a literal escaped newline. That test defect was corrected in the follow-up commit, and the full safe-regression run above passed.

The Priority-1 live SQL assertion suite passed 3/3 in the authenticated staging verification session. These earlier live results are retained; they were not needlessly rerun.

## 4. Render staging deployment

- **Service:** `jlight-backend-staging` (`srv-dbdsbd1srm7s73cqv0sg`)
- **Repository/branch:** `Fiadatumelo/jlight-health` / `staging/unified-main-20261101`
- **Auto-deploy:** enabled on commit.
- **Latest observed deployment:** commit `799035ddf4092c90f915dc2add9b847a9f0570c6`, status **live**.
- **Backend URL:** [https://jlight-backend-staging.onrender.com](https://jlight-backend-staging.onrender.com)
- **Health route:** `/api/health`.

The health endpoint returned HTTP 200 with the API, Bioinformatics engine, ML engine and database all `ok` during the 25 December staging verification before these code/CI commits. The post-deploy HTTP fetch could not be repeated from this session because outbound DNS resolution was unavailable. Render's deployment record confirms the latest deployment is live; do not interpret that alone as a fresh endpoint-level health response.

## 5. Authenticated staging verification

The authenticated staging checks used a synthetic organisation and synthetic records only.

| Area | Verified result |
|---|---|
| Workspace authorization | Hospital, Laboratory and Bioinformatics permissions confirmed for the test workspace; Clinical Trials remained unentitled and denied. |
| Patient Journey | Authenticated endpoint returned HTTP 200 with organisation-scoped source events. |
| JC Intelligence | Authorised Intelligence summary returned HTTP 200 with organisation-scoped output. |
| Clinical Trials Intelligence | HTTP 403 for the member without the Clinical Trials workspace permission; expected fail-closed result. |
| Authentication | Forged bearer token rejected with HTTP 401. |
| Patient identity boundary | Random/nonexistent patient UUID rejected with HTTP 404. |
| Canonical patient linking | Conflicting patient link rejected with HTTP 404; exact in-organisation UUID accepted. |
| Bioinformatics import | TBProfiler 6.7.0 payload imported into canonical staging records; QC and AMR provenance remained linked to the exact canonical patient. |
| Idempotency | Repeating the same import returned the same canonical run and did not create duplicate AMR rows. |
| Evidence fidelity | Numeric confidence remained numeric; source confidence, drug, mutation, annotation source and database version were preserved. |

The staging migration history showed `20261113185500_bioinformatics_amr_source_evidence.sql` already applied, with the four nullable AMR source-evidence columns present. No migration was executed during this final execution.

## 6. HTTP 503 endpoint disposition

**Disposition: RESERVED / NOT ACTIVE IN THE CURRENT STAGING FRONTEND. Not a blocker for current UI acceptance.**

A focused source inspection was completed on the staging branch:

- The complete frontend source set (`index.html` plus the frontend-related source paths in the repository tree) was searched for `/api/cards`, `/api/cards/acknowledge` and `/api/audit`. No frontend call sites were found.
- In `jlight-backend/api/app.py`, each route handler is explicitly a fail-closed stub protected by `@require_auth`:
  - `GET /api/cards` returns HTTP 503 until decision-card reads have organisation-scoped permissions.
  - `POST /api/cards/acknowledge` returns HTTP 503 until decision-card writes have organisation-scoped permissions.
  - `GET /api/audit` returns HTTP 503 until audit-log reads have organisation-scoped permissions.
- Those three handlers perform no database read or write and contain no tenant/workspace authorisation or persistence implementation. They are reserved routes, not functional active endpoints.
- A separate `log_audit()` helper is called by the authenticated CSV analysis flow to write non-identifying metrics, with `organisation_id` and `user_id` metadata in its details. That is distinct from the disabled `GET /api/audit` route; the latter has no frontend caller.

**Release disposition:** retain all three routes fail-closed and leave them out of the current active frontend scope. Do not enable them or weaken authorisation to make the HTTP 503 responses disappear. If Decision Cards or an Audit Log UI is introduced later, implement dedicated organisation/workspace-scoped read/write permission checks, database/RLS enforcement and persistence tests before enabling the endpoints. No endpoint implementation changes were made in this release pass.

## 7. Netlify staging frontend

- **Existing Netlify site:** `jlight-health`.
- **Required branch:** `staging/unified-main-20261101`.
- **Intended permanent staging URL:** [https://staging-unified-main-20261101--jlight-health.netlify.app](https://staging-unified-main-20261101--jlight-health.netlify.app).
- **Latest available check:** HTTP 404 / `page_not_found`; permanent branch deploy is not configured.
- The Netlify dashboard could not be inspected or changed in this session because the browser-automation wallet had insufficient funds. No Netlify setting was changed.
- Production SSO was not removed or weakened; prior verification found the production frontend remained protected.

**Required owner action:** configure the branch deploy on the existing `jlight-health` site for `staging/unified-main-20261101`, ensuring the branch uses staging environment values and production-only SSO continues to protect production. Do not create a duplicate site or publish staging to the production domain.

## 8. Cross-module browser walkthrough

**Status: NOT COMPLETED.**

Backend verification is not a substitute for a user-facing browser walkthrough. The available sign-in log shows an OTP was issued, but it does not contain evidence of a completed cross-module acceptance run. Do not reuse the OTP from the prior attempt.

Once the permanent staging frontend is deployed and the browser session is available, verify Hospital, Laboratory, Bioinformatics, Patient Journey, Clinical Trials, JC Intelligence and Interoperability in the authenticated UI, including navigation, data-source provenance, role entitlements, empty/error states and cross-module hand-offs. Use only synthetic/test records and the staging environment.

## 9. Synthea archive validation

**Status: PASS — both original source archives were found, integrity-checked and processed by the existing repository validator on 25 December 2026.**

The exact canonical files were selected from the controlled file library (not the numbered duplicate uploads). Their byte sizes and SHA-256 checksums match the source manifest on `data/synthea-fixtures-20261119`. ZIP integrity tests passed.

| Archive | Size | SHA-256 | Bundles | Resources | Parse errors | Warnings |
|---|---:|---|---:|---:|---:|---:|
| `synthea_sample_data_fhir_latest.zip` | 24,052,464 bytes | `66141b772671452f590f9b7bb999eb201f1f16beb94a84ab0885ed723b36b315` | 114 | 98,573 | 0 | 0 |
| `synthea_sample_data_fhir_r4_nov2021(1).zip` | 94,887,125 bytes | `6d3c5433bcae4791bc5c30469d1445b430fb4894d5c13bda15fee0584bbd7778` | 557 | 409,973 | 0 | 0 |
| **Total** | — | — | **671** | **508,546** | **0** | **0** |

Key resource totals across both archives: 667 Patients, 32,899 Encounters, 165,727 Observations and 54,301 DiagnosticReports.

The existing read-only validator `jlight-backend/scripts/validate_synthea_archive.py` was run against both exact archive files. The November 2021 ZIP has one explicit directory entry in addition to its 557 non-directory entries; the validator intentionally excludes directory entries. No source ZIP was committed to Git, no database was contacted, and no records were imported.

The full JSON and Markdown results, plus checksums for both source archives and the generated reports, are stored on the dedicated data-support branch (not the app deploy branch):
- [Synthea validation report](https://github.com/Fiadatumelo/jlight-health/blob/data/synthea-fixtures-20261119/test-data/synthea/validation-results/jlight-synthea-validation-report.md)
- [Full validator JSON](https://github.com/Fiadatumelo/jlight-health/blob/data/synthea-fixtures-20261119/test-data/synthea/validation-results/jlight-synthea-validation-report.json)
- Data-support evidence commit: `cfc0d049b729a0defd0beb94284e165fc269f82b`

This is structural FHIR JSON/Bundle archive validation only. It is not clinical validation, regulatory approval, validation against South African real-world patient data or proof of conformance to every FHIR profile/business rule.

## 10. Remaining owner actions

1. Configure the existing Netlify site's permanent branch deploy for `staging/unified-main-20261101`, keeping production SSO intact.
2. Restore/fund the browser-automation wallet or use an owner-authorised browser session to complete the authenticated cross-module walkthrough; obtain a fresh OTP through the sign-in flow when required.
3. No owner action is required for the three reserved HTTP 503 endpoints for this release: they have no active frontend callers and remain safely disabled. Treat scoped implementation as a separate future feature requirement.

## 11. Production protection and final release decision

The production branch remained `main @ 2e2c25aedc7f1d47af0592afaed7ae4bdfcc77b6`. No production database write, migration, schema change, configuration weakening, SSO removal, staging-to-production routing or promotion was performed.

**Decision:** staging code, tested backend workflows and Synthea archive validation pass. The three inactive API stubs have an explicit safe disposition and do not block the current frontend scope. The complete integrated staging release is **NOT READY FOR SIGN-OFF** until the permanent Netlify staging frontend is accessible and the authenticated cross-module browser acceptance walkthrough passes. No production release is authorised by this report.
<!-- Netlify staging branch deployment activation -->
