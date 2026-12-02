# Dev Board

RP2350 + STM32H7 sensor and reference board. 105 x 105 mm, 4 copper layers, ENIG, every via through-hole.

> **Engineering candidate only. Do not order.** The sole current layout is
> `boards/devboard/d181_fab.kicad_pcb` with the matching `.kicad_pro`. The root
> `dev-real-production-fab.zip`, root `dev-real-production-fab/`, and legacy
> `release/final/` are historical and must not be ordered. The CI merge check
> is error-only; it does not establish schematic parity, resolve netless pads,
> or approve the fabrication package.

## Boards of record

| board | file | opens | violations | shorts | crossings | vias | finish |
|---|---|---|---|---|---|---|---|
| `devboard` | `boards/devboard/d181_fab.kicad_pcb` | 0 | 20 | 0 | 0 | 1903 | ENIG |

These are the only boards in this repository that are current. Everything else is under `deprecated/` with a note naming what replaced it, kept for provenance and not to be fabricated.

## The defect that blocks ordering

Each layout carries footprints whose pads have **no `(net ...)` clause at all** - not a net of zero, an absent clause. A pad outside every net is invisible to connectivity checking, so a board can report `opens: 0` while a part is wired to nothing. Measured on these boards:

| board | footprints | pads | un-netted pads | entirely un-netted footprints |
|---|---|---|---|---|
| `devboard` | 320 | 1507 | 105 | 7 |

The affected references are named in `PLACEHOLDERS.md` in each board directory. Resolving them needs the schematic this layout came from, so it is a human decision per pad; nothing is guessed here. Mounting holes, fiducials and test points are excluded because they are legitimately net-free. The root `dev-real.kicad_sch` is available as a historical source to reconcile, but this repository does not carry a same-stem d181 schematic. Prove correspondence before using the root schematic to assign missing nets.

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
