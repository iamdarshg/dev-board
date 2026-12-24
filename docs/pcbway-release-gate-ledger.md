# PCBWay release gate ledger — Dev Board

**Overall: FAIL. NOT FOR FABRICATION OR ORDER.** Documentation only. No approved process class, rule waiver, design change, or release authority is implied.

## Exact revision and process evidence

- Canonical main at audit start: `46079a8265abfdc75fe9b4ef362ee06798ae3785`.
- Held [PR #11](https://github.com/iamdarshg/dev-board/pull/11) head `165991c35bb23db84ffc021c6dc0e34577352b06`: review-checkpoint PCB SHA-256 `5913c2d7071d969132fddd84b9e8b249f35aef23132eb69244b569e3566dd6c4`.
- Original review project blob `be2b69d416eb3bee8497a009cb23d1685ab23f1a`; custom rule blob `e136bbd1303d967e7e56e96cf23f3ec9d01762b5`.
- Review PCB stack-up declares four copper layers, ENIG, outer copper 0.035001 mm and inner copper 0.015189 mm. These are CAD design declarations, not an approved fabrication stack-up.
- Canonical PCBA notes specify four-layer, 1.6-mm, ENIG for a **different** PCB hash. Old 3/3-mil screening is NOT proof PCBWay accepted the review revision or its process. Older release bundles are not interchangeable.
- Selected Standard/Advanced, exact copper-weight build, selected via/pad/finish method, supplier quote or written process acceptance: **FAIL — missing**.

## Published PCBWay requirements and conditional diagnostic

Source: [PCBWay capabilities](https://www.pcbway.com/capabilities.html), Standard PCB table and detailed manufacturing table. The Standard published headline limits include 0.10 mm copper trace and spacing, 0.15 mm minimum CNC drill/finished hole, 0.15 mm legend stroke and 0.8 mm legend height. CNC holes under 0.20 mm attract additional charges, not an automatic manufacturing failure. The listed 0.15 mm annular ring applies specifically to pads with vias in the middle, not every ordinary via. Detailed advanced limits depend on process and copper thickness; obtain the selected service requirements rather than imposing a recommended conventional margin. None of these general pages are acceptance of this exact design.

In an isolated copy, the Standard-headline screening profile changed clearance 0.08→0.10, trace 0→0.10, CNC drill 0.127→0.15 and legend stroke 0.08→0.15 mm. Legend height already 0.8. Other original limits were retained as unverified pending supplier clarification; retention is NOT a pass for those dimensions. All nine previously ignored DRC and four previously ignored ERC categories were enabled as review warnings. Zero configured exclusions. Board, schematic and custom rules unchanged.

| Gate | Status | Evidence |
|---|---|---|
| Published standard trace/spacing floor | FAIL | 499 clearance and 199 track-width markers reported under conditional 0.10-mm floor. Not exhaustive: category ceilings appear reached. |
| CNC drill and finished hole | FAIL | No new native drill marker at published screen floor; actual drill tool, finished plated dimensions, tolerance and quote acceptance not verified. |
| Ordinary via annular, via-in-pad, holes/spacing, copper layer process | FAIL | Actual service and supplier-specific criteria unverified; generic 0.15-mm via-in-pad constraint cannot be generalized. |
| Legend | FAIL | 3 stroke warnings; assembly artwork acceptance not verified. |
| Connectivity | PASS | Native zero reported opens on this exact held board only. |
| Schematic parity | FAIL | One newly enabled footprint-filter warning. |
| Native DRC | FAIL | 991 reported markers: 701 error, 290 warning. Three inherited interface-screen errors remain. |
| Native ERC | FAIL | 1234 reported findings, including 68 native errors. One newly enabled footprint-filter warning; no evidence-based waivers granted. |
| Assembly revision / source / placement | FAIL | Canonical BOM/CPL not same as PR11 review; reviewed draft has 316 corresponding references, five netless placements and one unresolved placeholder; manufacturer orientation and actual sourcing remain unapproved. |
| Fiducials | PASS | Six alignment marks on PR11, geometry-only candidate check; not a supplier assembly acceptance. |
| Final order release | FAIL | No accepted same-revision production package and no selected process confirmation. |

Prior 1562-marker run used a deliberately conservative normal-process profile (including 5/6-mil margins globally). It is a **conditional diagnostic**, not the actual requirement count, and must not replace the published Standard-floor count or a supplier-approved service-specific gate. The current 991 reported markers similarly are conditional, incomplete, and not all manufacturing defects. The native CLI exit code was 0 for successful JSON generation, not a design pass.

## Warning / exception disposition

No blanket ignores. Footprint-library/filter/courtyard/track-centering/visual and other review warnings retain FAIL until exact evidence and impact disposition exists. No individual warning has been declared nonblocking in this ledger. Teardrops are not universally required by the cited headline PCBWay table; absence alone is not a proven defect, but no engineering waiver is granted and process-specific requirements must be confirmed. Native inherited ERC/DRC findings cannot be excused by older releases. Rule or marker classification must bind to exact board hash, rule/profile, applicable process, stable marker fingerprint, evidence, decision and reviewer.

For exact reported marker identity, the private audit index includes all 2226 report rows from DRC, parity and ERC, 2224 unique fingerprints (duplicate identities retained). Fingerprint is SHA-256 of canonical sorted JSON containing report family, native type, native description, and sorted item UUID/position/description. No claim of exhaustive inventory; category output appears capped. This is an evidence index, not a waiver ledger.

## Audit receipt hashes (SHA-256)

| Artifact | Hash |
|---|---|
| Isolated Standard floor project | `784e60cd28a655ee87f4ebcd14ce0139bd4e2ee7b60c154c67fcc9d9c3a98acd` |
| Standard floor patch | `d7a3cb7170aec990287798242246658d46c35ce3b9006eb4f4c272a7dc85a63d` |
| DRC JSON, KiCad 10.0.8 | `d18c938972e403af074beb21c6aa34dca455db38b0ab30da4a3efb99ee2ff6c7` |
| ERC JSON, KiCad 10.0.8 | `8a4439e10f50e68b815693b46fb91e97818f357d573ab4a6161c01c354e1192a` |
| Stable marker index CSV | `219c827cf2c1d7421553e9eedc3325678b0c212e3ac815799c5ba7d40b97f467` |
| Unchanged custom rules | `91e147b79537e0ca5cb4269deae766a0bceaddf6409579ffd20c7fea825a18c1` |

Artifacts are isolated audit records; no physical source or rules are changed on main by this ledger. Release requires selected service agreement, same-revision review, complete artifact checks and explicit release authorization.
