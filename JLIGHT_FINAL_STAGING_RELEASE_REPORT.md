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

 
## Current execution addendum — 25 December 2026

This addendum supersedes earlier blocker statements where the current evidence below is newer. It does not authorise production promotion.

### Repository and production protection
- Unified staging head before this documentation update: `797477e363711ee5a3e0e2a29e9c1a2ec3d99d51`.
- Production `main` remains `2e2c25aedc7f1d47af0592afaed7ae4bdfcc77b6`; no production branch, deployment, database or SSO change was performed.
- Staging remains 31 commits ahead of main and 0 behind before the PR #99 merge; PR #99 is now merged into staging.

### CORS and staging backend
- Added the permanent Netlify branch origin `https://staging-unified-main-20261101--jlight-health.netlify.app` to the existing staging API CORS allowlist.
- Added an anchored allowlist pattern for JLIGHT-owned Netlify branch/deploy-preview hosts only: `^https://[a-z0-9-]+--jlight-health\\.netlify\\.app$`.
- Added regression coverage for the permanent staging origin, an approved deploy preview and unapproved external origins in `jlight-backend/tests/test_api_security.py`.
- CORS implementation commits: `8cd978d017acf16b1474859096b20860c2da85c1`, `6caea257a345a842890893b04f27e43845c3b9e4`, and final regex correction `cb9dc5426b3a7aeabe6dfede4b9b528e46536318`.
- Safe regression on `cb9dc54`: run `51819607120`, passed. Bioinformatics patient-link workflow on `cb9dc54`: run `51819607200`, passed. Authenticated RLS workflow on `cb9dc54`: run `51819607103`, passed.
- Render staging deployment of the corrected CORS commit `cb9dc54` reached `live` (deployment `dep-dcna6gbn8cts738oh8dg`).

### Workspace-permission correction
- PR #99 was reconciled and merged into unified staging as merge commit `797477e363711ee5a3e0e2a29e9c1a2ec3d99d51`.
- Its migration filename now matches the already-applied staging migration version: `20261117105025_workspace_approval_owner_only_data_grants.sql`. No migration was reapplied during the merge.
- Staging Supabase project `ampkysrzliwjtvbigsvu` reports `ACTIVE_HEALTHY`.
- Read-only database checks confirm migration `20261117105025` is recorded, `jl_entries_jl_id_key` remains unique, all four AMR evidence columns exist, and `jl_review_workspace_access_request` denies EXECUTE to `anon` while allowing the intended authenticated and service roles.
- The PR #99 head tests passed before merge (safe regression `51820022334`; authenticated RLS `51820022333`). After merge, safe regression `51820210443` and authenticated RLS `51820210454` both passed on `797477e`.

### Synthea archive validation — completed
- The repository validator source blob `9afd3e5c217b43354f89a0949753b40c742d2a7b` and test source blob `db115e09d8c30b1dee16213c8e03b0fdcb134456` were checked against the local executed copies.
- Validator unit tests: 6/6 passed.
- `synthea_sample_data_fhir_latest.zip`: 24,052,464 bytes; SHA-256 `66141b772671452f590f9b7bb999eb201f1f16beb94a84ab0885ed723b36b315`; 114 bundles; 98,573 resources; 112 Patients; 5,087 Encounters; 34,024 Observations; 9,281 DiagnosticReports; 0 errors; 0 warnings.
- `synthea_sample_data_fhir_r4_nov2021(1).zip`: 94,887,125 bytes; SHA-256 `6d3c5433bcae4791bc5c30469d1445b430fb4894d5c13bda15fee0584bbd7778`; 557 bundles; 409,973 resources; 555 Patients; 27,812 Encounters; 131,703 Observations; 45,020 DiagnosticReports; 0 errors; 0 warnings.
- Combined result: 671 bundles; 508,546 resources; 667 Patients; 32,899 Encounters; 165,727 Observations; 54,301 DiagnosticReports; 0 errors; 0 warnings.
- Both archive checksums match `test-data/synthea/SHA256SUMS` on the existing data-support branch. Validation was read-only; no import or database operation occurred.

### Remaining release blockers
- PR #100 (Bioinformatics/AMR integration) remains open and GitHub reports merge conflicts. Do not merge until its overlapping frontend, backend, workflow, test and migration changes are reconciled semantically. The PR still contains additional worker/pipeline files not present in unified staging.
- The permanent Netlify branch deployment has been configured and a JLIGHT login page was confirmed in the owner's signed-in browser. However, the project visibility settings observed were Private for production and deploy previews; approved external tester access and the intended production-only SSO context have not been verified. Do not make the project public.
- Render deployment of merge commit `797477e` reached `live`. The latest authenticated health payload and hosted CORS preflight still require direct hosted verification.
- The hosted Netlify-to-Render browser walkthrough remains outstanding. The earlier local-browser and live staging database evidence is retained but does not substitute for hosted URL acceptance.
- The three reserved HTTP 503 endpoints remain deliberately fail-closed pending the existing unused-caller disposition; do not enable them without a separate scoped security design.

**Current decision:** staging has additional verified CORS, workspace-security, CI and Synthea evidence, but is still **NOT READY FOR FINAL STAGING SIGN-OFF** until PR #100 is reconciled, Netlify tester access is correctly configured, and the hosted frontend-to-backend browser acceptance passes. Production remains unchanged.

 
## Final integration execution addendum — 26 December 2026

This addendum records the latest staging-only implementation and hosted verification. It supersedes earlier statements that the hosted API/CORS check was still outstanding, but it does not declare full staging acceptance.

### Repository and production boundary
- Staging head before this documentation update: `8fcfd6b1ff2743feb61906bb7ec8fdbd387c661a`.
- Production `main`: `2e2c25aedc7f1d47af0592afaed7ae4bdfcc77b6`; it remains unchanged.
- GitHub compare reports unified staging 47 commits ahead of `main` and 0 behind.
- No production branch, service, database, configuration, SSO setting or deployment was changed.

### Selective PR #100 Bioinformatics integration
- PR #100 remains open and GitHub reports it is not mergeable as a whole; its source branch is significantly diverged from unified staging. It was not blindly merged.
- The unique, current components required for the staging integration were selectively reconciled into unified staging:
  - Isolated research-only TB FASTQ pipeline, pinned environment, worker Dockerfile and usage documentation.
  - Worker unit tests and a worker-image build/security workflow.
  - Canonical TBProfiler persistence helper with canonical run/accession UUID validation before compatibility sync.
  - Patient-link and import/retry payload mapping now preserve drug, mutation, annotation source, textual source confidence and numeric confidence separately.
  - Mean depth fallback uses the provided coverage mean contract; median depth is not substituted.
  - Updated Bioinformatics tests and workflow paths.
- The isolated worker is research/technical only. It is not wired to the JLIGHT UI, queue, private object store or hardened production worker service, and is not represented as a clinically validated or production sequencing service.
- Latest Bioinformatics workflow: run `51929248253` on code commit `40a5d34a79b9b6c19332783da6753d68cf06058d`; passed. Its canonical-patient connection, 12 isolated worker tests, 13 AMR mapping tests and 11 Bioinformatics/Patient Journey release guards all passed.
- Latest safe regression workflow: run `51929248242` on `40a5d34`; passed all job steps.
- Worker image workflow: run `51928954174` on `b589272`; passed image build, non-root runtime, private data directory mode 0700 and no exposed ports.

### Hosted staging API, database and CORS
- Hosted smoke workflow: run `51929537384` on workflow-only commit `8fcfd6b1ff2743feb61906bb7ec8fdbd387c661a`; passed.
- The hosted health endpoint returned HTTP 200 with API, database, Bioinformatics engine and ML engine all reporting `ok`.
- The permanent staging Netlify origin passed the hosted CORS preflight.
- An unapproved external origin did not receive `Access-Control-Allow-Origin`.
- Unauthenticated `GET /api/cards` returned HTTP 401, preserving the fail-closed authentication boundary.
- Render staging service remains attached to the unified staging branch. Latest application-code deployment is `40a5d34`, deployment `dep-dcnoln942hec73cegd8g`, status `live`. The later commits only updated workflows/release documentation, outside the Render service root.
- This hosted smoke verifies the backend, CORS and authentication response. It is not a full browser sign-in or cross-module acceptance test.

### Staging Supabase verification and migration caveat
- Staging project `ampkysrzliwjtvbigsvu` reports `ACTIVE_HEALTHY`.
- Read-only schema assertions pass: `jl_entries_jl_id_key` remains unique; workspace approval migration `20261117105025` is recorded; all four AMR evidence columns exist; all five core Bioinformatics tables have RLS enabled.
- The workspace-approval migration source filename and applied version match.
- **Migration-source parity is not fully reconciled for two earlier Bioinformatics migrations:** the live migration ledger records `20261109132502` for `bioinformatics_patient_identity_access` and `20261114095423` plus `20261114132711` for `bioinformatics_amr_source_evidence`. The current unified repository contains `20261108170100_bioinformatics_patient_identity_access.sql` and `20261113185500_bioinformatics_amr_source_evidence.sql`; no matching source files/history for the live ledger timestamps were found in the checked repository branches.
- Resulting schema and RLS assertions pass, but the exact SQL-to-ledger provenance for those versions has not been established. No migration was reapplied, no migration ledger row was edited and no database schema was changed to conceal this difference. This remains a migration-reconciliation release caveat requiring owner/DBA review against the original applied migration artifacts.
- Supabase security advisors also report existing warnings: leaked-password protection disabled, four RLS init-plan performance findings and 37 authenticated-executable SECURITY DEFINER function findings. These were not broadly altered; their intended RPC access must be reviewed individually rather than revoked indiscriminately.

### Remaining sign-off blockers
1. The complete PR #100 is still open/non-mergeable. Required unique worker and canonical AMR/persistence changes were selectively integrated and tested, but ancillary PR-only documentation/benchmark/schema-inspection artifacts were not wholesale copied.
2. Netlify branch deploy exists and the owner previously confirmed the JLIGHT login page in an owner-signed-in browser. Project visibility was observed as Private for production and deploy previews. External tester access and the intended production-only SSO separation have not been independently verified. Do not make the whole site public.
3. A full hosted browser walkthrough using a separate approved tester session has not been completed. The hosted backend smoke does not prove OTP, module navigation, real cross-module writes/readback, Patient Journey reports or Clinical Trials positive-path access.
4. The TinyFish browser wallet remains below zero, so the authenticated browser session cannot currently be run.

**Current decision:** the unified staging code has passed the current safe-regression and Bioinformatics workflows; the isolated worker image passed its build/security check; Render is live; and hosted API/CORS/auth smoke passed. However, **FINAL STAGING SIGN-OFF IS NOT GRANTED** until migration provenance is reconciled and Netlify tester access plus authenticated hosted browser acceptance are verified. No production promotion is authorised.
