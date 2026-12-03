# PCBA notes - devboard (d181_fab)

| field | value |
|---|---|
| board | `d181_fab.kicad_pcb` (7,118,947 Git/LF bytes; 7,371,549 CRLF checkout bytes) |
| SHA-256, CRLF checkout | `45050C788B198330C37F2A16A1B60F8759E5F485A6B2A9FA02500132659728BD` |
| SHA-256, Git/LF | `cef291b4e635a44536a48cbd1e0a812eedc65be4e2a4731fe18ed2d5c24f95e1` |
| copper layers | 4 |
| thickness | 1.6 mm |
| surface finish | ENIG |
| vias | 1903, all through |
| drill tools | 13, min 0.150 mm, 2047 hits, 16 slots |
| opens | 0 |
| violations | 20 (20 excluding library rows) |
| shorts / crossings | 0 / 0 |
| rows below 0.0762 mm | 0 |
| hand-soldered jumpers | Not verified; the board has an unresolved SWDIO jumper annotation |

## Fabrication

**Fabrication hold.** The current board has zero clearance rows below the listed 3/3 mil floor in the cited check; the old grid-cell and net counts do not support a verdict. Native [independent verification](INDEPENDENT_D181_CHECK.md) found 20 warnings and no reported opens, but schematic parity did not run. Do not release the existing outputs without a source match and same-revision assembly checks.

## Assembly

Placed parts and the BOM are regenerated from the board itself. Parts without a `Manufacturer_Part_Number` property are flagged `MPN MISSING - needs a human` rather than guessed. No order has been placed.

The BOM/CPL include seven wholly netless placements. The populated COUT2 uses an unresolved footprint placeholder; validate the assigned capacitor, land pattern and assembly coordinates before release. Do not guess or mark these entries DNP to hide the discrepancy.
