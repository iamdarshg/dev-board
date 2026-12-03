# d181 independent pre-order check

**Hold. Documentation only; no sign-off or board changes.**

Checked `boards/devboard/d181_fab.kicad_pcb` at `c5cb60e78aff1b57a4d6938718b568b6205c0c35`. SHA-256: `cef291b4e635a44536a48cbd1e0a812eedc65be4e2a4731fe18ed2d5c24f95e1`.

- KiCad CLI 10.0.8, all severities, using the committed project: **0 errors, 20 warnings, 0 reported unconnected items**. Warnings: 19 dangling tracks, one copper sliver.
- The current native board has `/RP2350/SWDIO` on U4.34 while J5.1 has no assigned net. An on-board `JMP /RP2350/SWDIO` annotation is not copper continuity or turnkey assembly. Do not reuse the old `d106_fab` jumper schedule.
- Schematic parity **did not run**: KiCad could not fetch the schematic netlist and no matching `d181_fab.kicad_sch` is in the board directory. A parity JSON with zero entries is not a pass if netlist retrieval failed.
- Read the actual board and both PCBWay CSV files: **320 footprints; 307 unique references in both BOM and CPL, no missing references**. Seven CPL-listed footprints have **all** numbered pads unassigned to a net: J8, J12, J13, U8, U10, U11 and Y4. Across CPL-listed footprints, 53 numbered pads are netless; that includes legitimate no-connects, so the seven all-netless placements are the actionable exception rather than the aggregate.
- The Gerber and drill files exist. That does not establish schematic or assembly equivalence for the exact revision.

Release gate: supply an authoritative matching schematic; run ERC and schematic parity; reconcile each all-netless placement as an explicit intentional exception, remove/DNP it, or connect it as designed; rerun DRC and bind the resulting board, drill/Gerber, BOM and placement artifacts to the same revision.
