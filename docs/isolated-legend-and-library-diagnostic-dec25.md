# December 25 isolated review status

**Status: HOLD / FAIL.** This note records two distinct diagnostics on a held PR #11 candidate, not the canonical board and not an approved fabrication release.

## Verified nonfunctional legend changes

The isolated review sequence decreased reported warnings from 290 to 285 (five verified nonfunctional printed-label findings removed). Reported errors remained 701 and unconnected items remained zero. The canonical board and manufacturing rules were not changed.

- Held baseline board SHA-256: `5913c2d7071d969132fddd84b9e8b249f35aef23132eb69244b569e3566dd6c4`
- Final isolated board SHA-256: `41d00284e54a1287341faa13a87b9be652c9dc1e0f00afe6c53f4a7abd29fe76`
- Corresponding report SHA-256: `b4e65b6a64a5290fde202b995079459ed3f6496a1c928440ba3dd2c42b50a750`

## Tooling-only diagnostic

The same isolated board was checked using a separate generic library-availability configuration. The board hash and rules were unchanged.

| Reported category | Before | Diagnostic |
|---|---:|---:|
| Errors | 701 | 701 |
| Warnings | 285 | 194 |
| Library unavailable | 199 | 101 |
| Library mismatch | 1 | 8 |
| Unconnected items | 0 | 0 |
| Total DRC findings | 986 | 895 |

Diagnostic report SHA-256: `9e126a0cf9c90acc4c9feed6f665e97712c4b396e59daf4138ab2027d772459d`.

The 91-finding difference is a tooling/reporting change, **not 91 resolved design defects**. Seven additional mismatch findings surfaced. The earlier unavailable-library count was capped; changing availability changes what is visible. No identical-geometry equivalence or waiver was established, and the alternative configuration is not an exact restored library set. All outstanding mismatches and release gates remain held.

Do not compare these mixed profiles as if they were one canonical release history. No order, assembly approval, or manufacturing signoff was issued.
