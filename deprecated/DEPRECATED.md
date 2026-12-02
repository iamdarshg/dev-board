# Deprecated boards

**DEPRECATED — historical reference only; do not fabricate.**

These layouts are kept for provenance only. They are **not** the design of record and must
not be ordered or sent to any fab house. The focus board lives under `boards/`.

| deprecated file | last upstream commit | blob at that commit | replaced by |
|---|---|---|---|
| `dev-real-production.kicad_pcb` | `392eedf` (2026-12-01) | `621c711` | `boards/devboard/d181_fab.kicad_pcb` |
| `dev-real.kicad_pcb` | `392eedf` (2026-12-01) | `9ea6378` | `boards/devboard/d181_fab.kicad_pcb` |
| `dev_board.kicad_pcb` | `392eedf` (2026-12-01) | `cc346c3` | `boards/devboard/d181_fab.kicad_pcb` |
| `dev-real-production-fab/dev-real-production.kicad_pcb` | `392eedf` (2026-12-01) | `5513cc4` | `boards/devboard/d181_fab.kicad_pcb` |

Each file was moved here unchanged by commit `1bd4bf2` ("reconcile Dev Board to one focus
board", 2026-12-01), so its bytes are identical to the pre-move version and the commit
history is intact. The `blob` column is the git object id of the file as it stood at
`392eedf`, the last commit in which it sat at the repository root; `git show 392eedf:<path>`
still reproduces it. Nothing was deleted.

No fabrication package is archived in this directory: there are no Gerber, Excellon or zip
artefacts under `deprecated/`. The only fabrication outputs in this repository are the
current ones in `boards/devboard/fab/`.

## Why these are not the design of record

Each is a different stage of the same RP2350 + STM32H7 board. Only the current revision has
a recorded `kicad-cli pcb drc --severity-all` result together with its matching `.kicad_pro`
(Gerbers, drill, job file, position file, BOM and CPL all regenerated from that same pair).
Fabricating an older layout would ship a board whose rule file and fabrication outputs no
longer correspond to it.