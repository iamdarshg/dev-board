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

## Recovered repository-library subset (02:22 IST)

The review-checkpoint creation commit `99d4b5f77f286561361f0890334bc3d1f0cb2c72` omitted the corresponding project-local library directories while retaining the table. Versioned generic library directories were found in the pinned original repository revision. Thirteen ordinary connector/passive files were recovered in an isolated tooling copy; one unresolved placeholder and all unrelated/custom libraries were excluded. Each recovered file was verified against its pinned Git blob; the PCB, project, schematic, rules and checkpoint table remained byte-identical.

The recovered-subset diagnostic reported **889 findings (701 errors, 188 warnings, zero opens)**, versus 895 with the stock-library configuration and 986 with missing paths. Library-unavailable findings remained 101; mismatch findings were 2 versus 8 with stock. This is a partial tooling restoration, not a complete original checkpoint bundle or geometry-equivalence certification. No additional board design closures are claimed.

- Recovery manifest SHA-256: `6300c02b8bc07aeb815bd2f139267543f6450224aa18deda9a185cbcc22fe971`
- Report SHA-256: `ff25abdee1975930d20ffb87b30ab3d211e63ccd7595841670d582b7655946b6`

All outstanding findings stay held, release FAIL.

## Additional generic repository-library restoration (02:31 IST)

Eight additional pinned original generic files across five complete directories were recovered in a separate isolated copy. The board and original library table remained byte-identical. Native reported findings fell from 889 to **870** (701 errors, 169 warnings, zero opens). All 19 targeted unavailable-library rows disappeared (101 → 82); mismatch warnings remained at 2. No additional design change, geometry equivalence, warning waiver or manufacturing approval was established.

- Per-blob manifest SHA-256: `bce8a871b6bd24048dc434999732f0847174028060160a21e9128a403186f894`
- Report SHA-256: `db31a19e14a2711a672743fac8ffb2ee129b5a6cd78b20d95d3a7e03cdf8339c`

The remaining generic library obstacles include unresolved placeholders and incompatible external library references. Preserve them as unresolved, not hidden. Release stays FAIL.

## Third exact generic-library subset (03:03 IST)

Three additional pinned ordinary generic library blobs were restored in an isolated tooling copy, excluding a named custom part and an unresolved placeholder. The PCB, project, rules, library table, schematics and earlier recovered files remained byte-identical. Reported findings fell from 870 to **861** (701 errors, 160 warnings, zero opens; parity 1). Unavailable-library rows fell from 82 to 73; mismatch rows remained 2. These nine changes are library availability only, not design closure. The generic archive-recovery lane is held on missing or incompatible references; no substitution or warning suppression was made.

- Manifest SHA-256: `d9b44b2fd4d6ce0119f393b88a6a3b9cda7ee7504743822b88db20a21307eb49`
- Report SHA-256: `7c2b3744fd8bf8021c80f70e55db0cc8a2417fe2c9f1e9ac3f51ad2af60ac752`
- Receipt SHA-256: `2ced43b2c7070490f616c001060286be5358e34f8c839f48505e24d8e86d83e4`

Release remains FAIL; no fabrication approval.
