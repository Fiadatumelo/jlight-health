# Bioinformatics completion tracker

**Working branch:** `feature/bioinformatics-integration`  
**Baseline:** `staging/unified-main-20261101` (created from the current staging head)  
**Scope:** Complete and verify the existing JLIGHT Bioinformatics implementation. Do not rebuild the module or change production.

## Architecture boundary

JLIGHT's approved architecture treats specialist bioinformatics tools such as TBProfiler as external analysis engines. JLIGHT imports authorised result outputs, preserves provenance, stores canonical run/accession/QC/AMR records, and exposes permitted evidence to Patient Journey and reporting. Do not restore the removed in-process FASTA/FASTQ analysis endpoints or recreate `engine/bio_engine.py` unless the approved architecture is deliberately changed.

## Inventory confirmed

- [x] PR #69 merged to `main` at merge commit `2512c67c6e42cf0ad0db4df0ac7a5ce0805d38be`.
- [x] The staging baseline contains the PR #69 merge and is 55 commits ahead of that merge.
- [x] Dedicated branch created from the staging baseline; it initially matched staging exactly.
- [x] PR #69 introduced Bioinformatics workspace RLS, TBProfiler public-data validation assets, normalisation and reference fixtures, and Patient Journey/architecture work.
- [x] Current UI includes TBProfiler JSON preview/import, overview, resistance, lineage, variant evidence, QC/provenance, patient-linking and report actions.
- [x] Current backend includes authenticated canonical run/accession upsert and a Patient Journey read path for canonical Bioinformatics accessions, runs, QC and AMR.
- [x] Canonical patient linking is by exact UUID in the same organisation; no demographic matching is intended.

## Confirmed issues requiring correction or explicit disposition

1. **TBProfiler-to-canonical AMR mapping:** corrected on the feature branch. The canonical AMR extension adds nullable `drug`, `mutation`, `annotation_source`, and `source_confidence` fields; the importer now carries these separately. Existing numeric confidence remains numeric-only; textual labels are retained as source confidence.
2. **Mean coverage mapping:** corrected on the feature branch. The canonical payload now receives the normaliser's `meanDepth` value as mean coverage. Median depth is not substituted.
3. **QC/AMR replacement semantics:** confirmed current-snapshot behaviour for a TBProfiler run import. The importer submits the full QC object and full AMR array from one completed result; the API deletes/reinserts each supplied section inside the same database transaction. Separate pipeline executions must use distinct source run IDs. This is replacement, not an append-only evidence history.
4. **Canonical versus compatibility persistence:** traced. JSON import writes the canonical run/accession/QC/AMR API first, then writes the rich `bioRuns` payload to `jl_entries` for the existing Bioinformatics screens and local recovery. A canonical API failure returns before compatibility sync; a compatibility sync failure leaves an explicit pending retry and does not report cloud success. TB Intelligence and genomic reports read the hydrated `bioRuns` domain; Patient Journey reads canonical `jl_bio_*` tables. The published-reference CSV route writes `bioRuns` only and does not create a patient-linked canonical record; that is appropriate for public reference samples, which must remain unlinked. The two stores are therefore separate read models, not interchangeable sources.
5. **Live verification:** authenticated staging import/readback, patient-link readback, Patient Journey/report visibility and cross-organisation/permission denials remain unverified. Mocks/source guards do not satisfy these release gates.


6. **AMR evidence fidelity:** the branch now adds nullable source-evidence columns through `20261113185500_bioinformatics_amr_source_evidence.sql`. Migration is committed but not applied to staging. Existing imported rich payloads remain in `bioRuns`; canonical Patient Journey now reads the added fields.
7. **Mean-depth field mismatch:** frontend import and retry now map `meanDepth` to canonical `coverageMean`; focused source guards were added.

## Latest surgical correction

- The initial JSON import path had retained an obsolete `qc.coverageMean` lookup while the retry path used the normaliser's `qc.meanDepth`. The initial path now uses `meanDepth`, and the regression guard asserts both paths independently.
- Safe regression run `43507116428` passed all steps, including the public reference fixture, normaliser and TBProfiler 6.7.0 schema tests. A subsequent run is executing against the latest workflow-trigger configuration.

## Completion loop

- [ ] Trace every Bioinformatics UI action to its API/database source and back to its read path.
- [x] Resolve the confirmed result-mapping contract without weakening tenant/workspace controls (AMR migration still awaits staging review/application).
- [x] Document QC/AMR upsert as current per-run snapshot replacement: a complete TBProfiler result represents the current run result; API replacement is transaction-scoped. Historical pipeline reruns remain separate run IDs.
- [x] Add focused API and frontend source-guard tests for AMR evidence preservation and mean-depth mapping (safe regression passed; initial-import and retry paths are now independently asserted).
- [x] Run relevant API/frontend and broader safe regression workflow (passed 2026-11-13).
- [x] Run the deterministic published TBProfiler reference, normalisation and 6.7.0 schema fixture suite separately (passed in safe regression run `43507116428`; raw FASTQ re-analysis is a separate 90-minute validation job and has not been run).
- [ ] Perform authenticated staging end-to-end verification using authorised test records only.
- [ ] Verify Patient Journey and reports show the canonical, provenance-backed results.
- [ ] Verify cross-organisation and insufficient-permission requests fail closed.
- [ ] Repeat affected tests until clean; then prepare a PR into staging for review.

## Change controls

- No direct changes to `main`, the Render staging deployment branch, or production.
- No database migration or staging data mutation without explicit release review; the AMR extension migration is committed to the feature branch only and is not applied to staging or production.
- Preserve existing branches, worktrees, PRs, backups and completed work.
- Do not add a new workflow engine or recreate primary sequencing analysis inside JLIGHT.


---

## Authenticated staging verification update — 25 December 2026

This dated update supersedes earlier pending-state statements above where they conflict with the later authenticated staging evidence. It does not erase the historical investigation record.

### Confirmed staging results

- The canonical staging target remains `staging/unified-main-20261101`, based on `306fd594e3686ae86e621d735bfebde15ea66568` before this release-repair commit. Production `main` remains `2e2c25aedc7f1d47af0592afaed7ae4bdfcc77b6`.
- The staging Render service is configured to deploy from `staging/unified-main-20261101` with commit-triggered auto-deploy. Its latest live deployment at the checkpoint used `306fd594e3686ae86e621d735bfebde15ea66568`.
- The staging backend health endpoint returned HTTP 200 with API, Bioinformatics engine, ML engine and database all healthy.
- The Priority-1 SQL assertion suite passed 3/3 and the authenticated RLS suite passed 20/20 during the authenticated staging verification. Preserve those results; do not rerun without a change or a reason.
- Authenticated workspace checks confirmed Hospital, Laboratory and Bioinformatics access for the synthetic test organisation. Clinical Trials remained denied for the test member, as expected.
- Patient Journey and Intelligence summary returned HTTP 200 for the authorised workspace.
- Canonical TBProfiler import, readback, idempotent retry and provenance visibility in Patient Journey were verified. Numeric confidence remained numeric; source confidence, drug, mutation, annotation source and database version were retained. Conflicting patient linking failed closed.
- The `/api/cards`, `/api/cards/acknowledge` and `/api/audit` endpoints returned HTTP 503 with an explicit fail-closed unavailable-permissions response. The browser frontend did not call these endpoints in the inspected flow. Do not weaken their permission checks to make them return success; keep this as a documented API disposition/open integration item.
- Clinical Trials intelligence summary returned HTTP 403 for the workspace without the relevant entitlement, as expected.

### Release gates still open

- The staging Netlify branch deploy is not configured. The intended staging URL returned HTTP 404 at the checkpoint. The production frontend remains SSO-protected.
- The authenticated cross-module browser walkthrough is not complete. An OTP was issued during the attempt, but the available execution log does not contain a completed browser acceptance result. Do not mark this gate passed.
- The two original Synthea archives remain unavailable: `synthea_sample_data_fhir_latest.zip` and `synthea_sample_data_fhir_r4_nov2021(1).zip`. Archive validation is a separate BLOCKED data-dependent gate; validator unit tests do not substitute for validation of those archives.
- GitHub CI must run against the newly published staging commit after these workflow changes. Record actual run IDs and outcomes in the final release report.

### Production protection

No production database write, production migration, production schema/configuration change, production SSO weakening, or staging-to-production promotion was performed. The production branch and database remain outside this staging-only change.


---

## Final staging execution checkpoint — 25 December 2026

This section is the current release-state record. It supersedes earlier pending statements above where later evidence explicitly closes the gate; historical investigation notes are retained.

### Applied staging-only fixes

- [x] Published the staging-only API routing correction. `jlightCanonicalApiRequest` now uses `resolveJlightApiBase()` and fails closed when the host has no approved environment mapping. It no longer contains a hardcoded staging-backend fallback that could route production canonical writes to staging.
- [x] Added a frontend regression assertion preventing that fallback from returning.
- [x] Updated the safe-regression and Bioinformatics workflow push filters to include `staging/unified-main-20261101`; added manual dispatch to those workflows.
- [x] Updated the authenticated RLS workflow push filter from the obsolete release branch to `staging/unified-main-20261101`.
- [x] Added Synthea archive-validator unit tests to safe regression. These tests validate the validator with small synthetic fixtures only; they do not validate the missing original archives or import any records.

### Published code and CI evidence

- Application/test code commit: `799035ddf4092c90f915dc2add9b847a9f0570c6`.
- Earlier staging repair commit: `8afbba534a0cda6d58db93f3606067e54ef1951c`.
- Safe regression run `51799201060` (run 874), on `799035ddf4092c90f915dc2add9b847a9f0570c6`: **SUCCESS**. The inline JavaScript syntax check, frontend contract, Patient Journey privacy guards, CSV parser, interoperability, backend API/security and JC tests, canonical Bioinformatics connection tests, TBProfiler fixture/schema/normalisation tests, analytical-engine tests, WHO surveillance tests, Patient Journey reconciliation, and Synthea-validator unit tests all passed.
- Bioinformatics patient-link run `51799007954` (run 128), on `8afbba534a0cda6d58db93f3606067e54ef1951c`: **SUCCESS**, 8 tests passed. The later `799035d` commit changed only the frontend regression test guard; no Bioinformatics application source changed after this run.
- Authenticated Supabase RLS run `51799007970` (run 367), on `8afbba534a0cda6d58db93f3606067e54ef1951c`: **SUCCESS**, 20/20 tests passed against the configured staging database. The staging project-ref precondition passed.
- Priority-1 live SQL assertions: 3/3 passed in the authenticated staging verification session.
- The initial safe-regression attempt `51799007927` failed due to an incorrectly escaped newline in the added test guard; this was corrected in the child commit and the full safe-regression rerun above passed.

### Staging deployment and runtime evidence

- Render service: `jlight-backend-staging` (`srv-dbdsbd1srm7s73cqv0sg`), configured for `staging/unified-main-20261101` with commit-triggered auto-deploy.
- Render deployment for `799035ddf4092c90f915dc2add9b847a9f0570c6`: **live**.
- The staging backend health endpoint had returned HTTP 200 with API, Bioinformatics engine, ML engine and database all `ok` during the 25 December verification before these staging code/CI commits. A separate post-deploy HTTP health fetch could not be completed from this session because outbound DNS resolution was unavailable; the Render deployment itself is confirmed live.
- The previous authenticated staging walkthrough verified Patient Journey and Intelligence summary HTTP 200; expected Clinical Trials entitlement denial HTTP 403; rejected forged bearer credentials with HTTP 401; rejected a random patient UUID with HTTP 404; and rejected a conflicting canonical patient link.
- Bioinformatics canonical TBProfiler 6.7.0 import, readback, idempotent retry, exact canonical patient link and Patient Journey provenance were verified. Numeric confidence stayed numeric and source-evidence fields (drug, mutation, annotation source, source confidence and database version) were retained.
- Staging database AMR source-evidence migration `20261113185500_bioinformatics_amr_source_evidence.sql` was already recorded as applied in staging migration history during the authenticated verification. The four nullable AMR evidence columns were confirmed. No migration was run as part of this final execution.
- `/api/cards`, `/api/cards/acknowledge` and `/api/audit` each returned HTTP 503 with an explicit fail-closed “organisation-scoped permissions are not configured” response. The inspected frontend does not call these endpoints. They remain an API integration/disposition item; do not weaken access controls just to turn these into HTTP 200.

### Gates still open — not accepted as complete

- [ ] Permanent Netlify branch deployment for `staging/unified-main-20261101`. The intended URL `https://staging-unified-main-20261101--jlight-health.netlify.app` returned HTTP 404 in the latest available check. The Netlify owner dashboard could not be inspected/configured in this session because the browser automation wallet had insufficient funds; no Netlify changes were made.
- [ ] Full authenticated cross-module browser acceptance across Hospital, Laboratory, Bioinformatics, Patient Journey, Clinical Trials, JC Intelligence and Interoperability. Backend checks are not a substitute for this browser walkthrough. An OTP was issued during the prior attempt, but the available logs do not show completion; do not reuse that code.
- [ ] Actual Synthea archive validation. Both original files are unavailable: `synthea_sample_data_fhir_latest.zip` and `synthea_sample_data_fhir_r4_nov2021(1).zip`. The validator unit tests passed; the archive-validation gate remains **BLOCKED** until the exact source ZIPs are supplied. Do not import the data and do not create a Synthea migration.

### Production protection

- Production `main` was independently rechecked at `2e2c25aedc7f1d47af0592afaed7ae4bdfcc77b6`; no production branch update occurred.
- No production database writes, migrations, schema changes, configuration weakening, SSO removal, staging-to-production routing, or promotion were performed.
- No staging changes were promoted to `main`.

### Current release decision

**Staging code, tested backend CI and Synthea archive validation: PASS. The three inactive HTTP 503 endpoints are explicitly dispositioned and are not part of the current frontend scope. Full staging release acceptance: NOT YET PASSED.** Do not recommend sign-off or production promotion until the permanent Netlify staging frontend is available and the authenticated cross-module browser walkthrough passes. Synthea archive validation is complete and evidence is retained on the separate data-support branch.


### HTTP 503 route disposition — 25 December 2026

The three routes `/api/cards`, `/api/cards/acknowledge` and `/api/audit` were re-inspected in the staging source. Their handlers are authenticated fail-closed stubs, with no route-level persistence or tenant/workspace scope. A search of all frontend source files returned no call sites. They are reserved/inactive endpoints for this release; leave them disabled. A separate CSV analysis `log_audit()` call writes non-identifying metrics with organisation/user context in its detail payload and is not a call to `GET /api/audit`. No code change was made to these routes. Future activation requires a separately scoped permission and RLS/persistence implementation.

 
### Unified staging execution update — 25 December 2026

- Current staging code includes the JLIGHT-specific CORS allowlist for the permanent Netlify branch and approved JLIGHT deploy previews; regression tests cover approved and rejected origins.
- CORS commits: `8cd978d`, `6caea25`, final regex correction `cb9dc54`. Safe regression, Bioinformatics patient-link and authenticated RLS workflows all passed on `cb9dc54`.
- PR #99 (owner-only initial workspace permission and `org_admin` negative-access test) is merged into staging as `797477e`. The migration file is aligned to the existing applied staging version `20261117105025`; no migration was re-run. Safe regression and authenticated RLS both passed on merge commit `797477e`.
- Staging Supabase `ampkysrzliwjtvbigsvu` is `ACTIVE_HEALTHY`; read-only checks confirm the workspace-approval migration record, AMR evidence columns, `jl_entries_jl_id_key` uniqueness, and the intended function ACLs.
- Synthea: validator unit tests 6/6; both original archives validated read-only; 671 bundles, 508,546 resources, 0 parse errors, 0 warnings. Archive SHA-256 values match the data-support manifest.
- PR #100 remains open and conflicted; reconcile its Bioinformatics/AMR worker, frontend, backend, test and migration differences before merging.
- Netlify permanent branch deploy exists and owner-session page load was seen, but external tester access / production-only SSO separation is not yet verified. Render deployment `797477e` is live; hosted health payload and CORS preflight still require direct verification.
- Overall staging sign-off remains open pending PR #100 reconciliation, external staging tester access and hosted cross-module browser acceptance. Production remains untouched.

 
### Final integration execution update — 26 December 2026

- Unified staging includes the selective PR #100 integration: isolated research-only TB FASTQ worker, pinned environment and Dockerfile, worker tests/build workflow, canonical persistence helper, and complete drug/mutation/annotation/textual-confidence mapping for TBProfiler AMR evidence. The worker is not connected to production or presented as a clinical service.
- Bioinformatics workflow `51929248253` on `40a5d34` passed all steps, including canonical patient connection, 12 worker tests, 13 AMR tests and 11 release guards. Safe regression `51929248242` on `40a5d34` passed all steps. Worker image build/security run `51928954174` passed.
- Hosted API smoke run `51929537384` passed on `8fcfd6b`: staging Render health showed API/database/Bioinformatics/ML all OK; the permanent Netlify staging origin passed CORS; an untrusted origin was rejected; protected `/api/cards` returned 401 without a bearer.
- Render staging deployment `dep-dcnoln942hec73cegd8g` for application-code commit `40a5d34` is live. Later commits only changed CI workflow/release documentation.
- Staging Supabase is ACTIVE_HEALTHY. Read-only assertions confirm the unique `jl_entries_jl_id_key`, workspace migration `20261117105025`, four AMR evidence columns and RLS enabled on five core Bioinformatics tables.
- Outstanding migration provenance difference: DB ledger has Bioinformatics versions `20261109132502`, `20261114095423` and `20261114132711`; current Git source files use `20261108170100` and `20261113185500`. Schema checks pass but exact applied-SQL parity has not been proven. No migration was replayed or ledger edited. Owner/DBA review remains required.
- Existing Supabase warnings remain: leaked-password protection disabled; four RLS init-plan performance warnings; 37 authenticated-executable SECURITY DEFINER function warnings requiring function-by-function review.
- PR #100 remains open/non-mergeable as a whole; relevant unique components were selectively integrated rather than merging its stale overlapping full diff.
- Netlify owner-session page load was previously observed; external tester access and production-only SSO separation remain unverified. Hosted API/CORS smoke passed, but full hosted OTP and cross-module browser acceptance has not been performed because browser automation credits are exhausted.
- Production `main` remains unchanged. Final staging sign-off is NOT GRANTED until migration provenance, tester access and authenticated hosted browser acceptance are resolved.
