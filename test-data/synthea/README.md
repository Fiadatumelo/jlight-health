# JLIGHT Synthea FHIR R4 validation datasets

This directory tracks the identity, integrity metadata and read-only validation results for the two owner-supplied synthetic Synthea FHIR R4 archives used by JLIGHT interoperability validation.

## Source archives

| Archive | Size (bytes) | SHA-256 |
|---|---:|---|
| `synthea_sample_data_fhir_latest.zip` | 24052464 | `66141b772671452f590f9b7bb999eb201f1f16beb94a84ab0885ed723b36b315` |
| `synthea_sample_data_fhir_r4_nov2021(1).zip` | 94887125 | `6d3c5433bcae4791bc5c30469d1445b430fb4894d5c13bda15fee0584bbd7778` |

The two source archives were retrieved from the owner's controlled file library for validation. Their file sizes and SHA-256 checksums match the manifest above. ZIP integrity tests passed. The original ZIPs remain outside the source tree and are intentionally not committed to Git.

## Validation status — PASS (25 December 2026)

Both complete archives were processed by `jlight-backend/scripts/validate_synthea_archive.py` in read-only mode. Results:

- 671 FHIR Bundles and 671 JSON documents.
- 508,546 FHIR resources.
- 667 Patients; 32,899 Encounters; 165,727 Observations; 54,301 DiagnosticReports.
- Zero parse errors and zero structural warnings.

The November 2021 archive contains one explicit directory entry in addition to 557 non-directory entries; the validator excludes directories from document counts.

Full outputs:
- `validation-results/jlight-synthea-validation-report.md`
- `validation-results/jlight-synthea-validation-report.json`
- `validation-results/SHA256SUMS` (checksums for the report artifacts)
- `validation-results/INPUT_ARCHIVES.SHA256SUMS` (checksums for the original archives)

The validator is structural FHIR JSON/Bundle validation. It is not clinical validation, regulatory approval, validation against South African real-world health data, or proof of full FHIR profile/business-rule conformance. The validator source identifies itself as newly implemented on 18 November 2026, not as a recovered original.

## Handling

- Keep original ZIP files outside the normal source tree and do not add them to Git history.
- Keep validation read-only. Do not import either dataset into staging or production.
- Do not include synthetic patient-like fixture content in production.

## Why this branch exists

This is a data-support branch only. It is not a production or staging release branch and must not trigger application deployment.
