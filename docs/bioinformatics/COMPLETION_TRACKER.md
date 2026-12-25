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
