# Dev Board

RP2350 + STM32H7 sensor and reference board. 105 x 105 mm, 4 copper layers, ENIG, every via through-hole.

## Boards of record

| board | file | opens | violations | shorts | crossings | vias | finish |
|---|---|---|---|---|---|---|---|
| `devboard` | `boards/devboard/d181_fab.kicad_pcb` | 0 | 20 | 0 | 0 | 1903 | ENIG |

This is the canonical board of record, not an approved fabrication release. Separate review checkpoints are held under `boards/devboard/review-checkpoints/`; earlier layouts under `deprecated/` and archived release bundles are historical only. See the [current release gate ledger](docs/pcbway-release-gate-ledger.md). **Overall release status: FAIL — not for fabrication or order.** Table values above describe the recorded canonical results, not the held review checkpoint.

## Revision status

**Current revision: `boards/devboard/d181_fab.kicad_pcb`** (with its rules file
`boards/devboard/d181_fab.kicad_pro`, which `kicad-cli` pairs by stem). It entered the
history at commit `1bd4bf2` (2026-12-01). The four earlier layouts still present in this
repository are **DEPRECATED — historical reference only; do not fabricate**. They were
moved here unchanged, so their bytes and history are intact.

| status | path in this repo | last upstream commit | blob at that commit | replaced by |
|---|---|---|---|---|
| **current** | `boards/devboard/d181_fab.kicad_pcb` | `1bd4bf2` (2026-12-01) | — | — |
| DEPRECATED — do not fabricate | `deprecated/dev-real-production.kicad_pcb` | `392eedf` (2026-12-01) | `621c711` | `boards/devboard/d181_fab.kicad_pcb` |
| DEPRECATED — do not fabricate | `deprecated/dev-real.kicad_pcb` | `392eedf` (2026-12-01) | `9ea6378` | `boards/devboard/d181_fab.kicad_pcb` |
| DEPRECATED — do not fabricate | `deprecated/dev_board.kicad_pcb` | `392eedf` (2026-12-01) | `cc346c3` | `boards/devboard/d181_fab.kicad_pcb` |
| DEPRECATED — do not fabricate | `deprecated/dev-real-production-fab/dev-real-production.kicad_pcb` | `392eedf` (2026-12-01) | `5513cc4` | `boards/devboard/d181_fab.kicad_pcb` |

All fabrication and assembly instructions in this README point at the current revision and
nothing else: Gerbers, drill file, job file, position file, BOM and CPL are the ones beside
`d181_fab.kicad_pcb` in `boards/devboard/`. There are no obsolete variants in any default
release path, and no tags exist in this repository, so the commit ids above are the
reference points. Per-variant details are in `deprecated/DEPRECATED.md`.

## The defect that blocks ordering

Each layout carries footprints whose pads have **no `(net ...)` clause at all** - not a net of zero, an absent clause. A pad outside every net is invisible to connectivity checking, so a board can report `opens: 0` while a part is wired to nothing. Measured on these boards:

| board | footprints | pads | un-netted pads | entirely un-netted footprints |
|---|---|---|---|---|
| `devboard` | 320 | 1507 | 105 | 7 |

The affected references are named in `PLACEHOLDERS.md` in each board directory. Resolving them needs the schematic this layout came from, so it is a human decision per pad; nothing is guessed here. Mounting holes, fiducials and test points are excluded because they are legitimately net-free.

## What each board directory holds

- `<stem>.kicad_pcb` and `<stem>.kicad_pro` - the design of record and its rules. `kicad-cli` pairs board and project **by stem**, so both must keep the same basename.
- `drc_<stem>.json` - the full `kicad-cli pcb drc --severity-all` output for that pair
- `GATE_<stem>.json` - opens, violations by type, shorts, crossings, via census, finish
- `PLACEHOLDERS.md` / `PLACEHOLDER_SUMMARY.json` - the un-netted-pad finding
- `fab/` - Gerbers, Excellon drill file, `.gbrjob`, and the KiCad position file
- `PCBWay_BOM.csv`, `PCBWay_CPL.csv`, `PCBA_NOTES.md` - assembly data

## Repository layout
```
boards/devboard/        the one current board and its whole fabrication set
deprecated/             four earlier layouts, kept for provenance
README.md
```

## Reproducing the gate

```
"C:\Program Files\KiCad\9.0\bin\kicad-cli.exe" pcb drc \
  --format json --severity-all --units mm \
  --output <board-dir>/drc_<stem>.json <board-dir>/<stem>.kicad_pcb
```

`kicad-cli` reports an `--output` path but resolves the project from the board's basename, so a renamed copy silently falls back to the board's own stored rules.
