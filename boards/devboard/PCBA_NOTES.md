# PCBA notes - devboard (d181_fab)

| field | value |
|---|---|
| board | `d181_fab.kicad_pcb` (7371549 bytes) |
| SHA-256 | `45050C788B198330C37F2A16A1B60F8759E5F485A6B2A9FA02500132659728BD` |
| copper layers | 4 |
| thickness | 1.6 mm |
| surface finish | ENIG |
| vias | 1903, all through |
| drill tools | 13, min 0.150 mm, 2047 hits, 16 slots |
| opens | 0 |
| violations | 20 (20 excluding library rows) |
| shorts / crossings | 0 / 0 |
| rows below 0.0762 mm | 0 |
| hand-soldered jumpers | 0 of a 10 allowance |

## Fabrication

Not buildable at any trace/space tier: 0 clearance rows sit below the 0.0762 mm (3/3 mil) floor, worst 0.0000 mm, spread over 183 grid cells and 127 nets. A narrower tier does not rescue this; the copper has to move.

## Assembly

Placed parts and the BOM are regenerated from the board itself. Parts without a `Manufacturer_Part_Number` property are flagged `MPN MISSING - needs a human` rather than guessed. No order has been placed.
