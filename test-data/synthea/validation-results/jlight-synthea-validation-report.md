# JLIGHT Synthea FHIR R4 Archive Validation Report

**Validation date:** 25 December 2026  
**Method:** Existing repository validator, read-only  
**Validator source:** `jlight-backend/scripts/validate_synthea_archive.py`  
**Validator source Git blob SHA:** `9afd3e5c217b43354f89a0949753b40c742d2a7b`  
**Database impact:** None. No data was imported, and no database was contacted or modified.

## Integrity checks

| Archive | Size (bytes) | SHA-256 | ZIP integrity |
|---|---:|---|---|
| `synthea_sample_data_fhir_latest.zip` | 24,052,464 | `66141b772671452f590f9b7bb999eb201f1f16beb94a84ab0885ed723b36b315` | PASS |
| `synthea_sample_data_fhir_r4_nov2021(1).zip` | 94,887,125 | `6d3c5433bcae4791bc5c30469d1445b430fb4894d5c13bda15fee0584bbd7778` | PASS |

Both file sizes and SHA-256 checksums match `test-data/synthea/SHA256SUMS` on branch `data/synthea-fixtures-20261119`.

## Validator results

| Metric | Latest archive | November 2021 archive | Total |
|---|---:|---:|---:|
| ZIP entries (non-directory) | 114 | 557 | 671 |
| JSON documents | 114 | 557 | 671 |
| FHIR Bundles | 114 | 557 | 671 |
| Resources | 98,573 | 409,973 | 508,546 |
| Patient | 112 | 555 | 667 |
| Encounter | 5,087 | 27,812 | 32,899 |
| Observation | 34,024 | 131,703 | 165,727 |
| DiagnosticReport | 9,281 | 45,020 | 54,301 |
| Parse errors | 0 | 0 | 0 |
| Structural warnings | 0 | 0 | 0 |

**Overall result: PASS.** Both complete archives were processed by the existing repository validator. It reported 671 bundles, 508,546 resources, zero parsing errors and zero structural warnings.

The November 2021 ZIP contains one explicit directory entry in addition to the 557 non-directory entries reported by the validator. The ZIP integrity check passed; this directory entry is not treated as a document and does not affect bundle/resource counts.

## Resource-type inventory

The complete per-archive resource-type inventories, key counts, SHA-256 values and zero-error/zero-warning arrays are retained in `jlight-synthea-validation-report.json`.

## Scope and limitations

- This is structural FHIR JSON/Bundle archive validation using the repository validator. It is not clinical validation, regulatory approval, validation against South African real-world patient data, or proof that every FHIR profile/business rule is supported by JLIGHT.
- The archives are synthetic Synthea datasets.
- Validation was read-only. The ZIPs remain outside the source tree and were not committed to Git.
- The validator source labels itself as newly implemented on 18 November 2026; it is not represented as a recovered original script.
