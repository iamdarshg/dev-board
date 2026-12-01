# Dev Board

RP2350 + STM32H7 sensor/reference board. 105 x 105 mm, 4 layers, ENIG.

## Focus board

| board | file | status |
|---|---|---|
| devboard | `boards/devboard/d181_fab.kicad_pcb` | focus |

Only the board(s) in the table above are current. Every other `*.kicad_pcb` in this
repository has been moved to [deprecated/](deprecated/) with a note naming what replaced
it; those files are retained for provenance and must not be fabricated.

## What "current" means here

Each focus directory contains the whole fabrication set, not just the layout:

- `<board>.kicad_pcb` and `<board>.kicad_pro` - the design of record and the design rules
- `drc_<board>.json` - full `kicad-cli pcb drc` output for that exact pair
- `GATE*.json` - the gate summary: unconnected count, violations by type, shorts,
  crossings, layer count, finish, drill census
- `fab/` - Gerbers, Excellon drill file, `.gbrjob` job file
- `pos_kicad.csv`, `PCBWay_BOM.csv`, `PCBWay_CPL.csv` - assembly position and parts data
- `PCBA_NOTES.md`, `README.md` - what is fabricated and what is still open

## Known defect that blocks ordering

Every board here carries pads that belong to **no net at all** - the pad has no `(net ...)`
clause in the file rather than a net of zero. A pad outside every net is invisible to
connectivity checking, so a board can report zero unconnected items while carrying parts
wired to nothing. The affected references are listed in `PLACEHOLDERS.md` in each focus
directory. Resolving them needs the schematic owner and is the main reason these boards are
not yet orderable.

## Reproducing a DRC run

```
"C:\Program Files\KiCad\9.0\bin\kicad-cli.exe" pcb drc \
  --format json --severity-all --output drc.json boards/<name>/<board>.kicad_pcb
```

`kicad-cli` pairs a board with its project file **by stem**, so the `.kicad_pcb` and
`.kicad_pro` must share a basename and sit in the same directory - which is how they are
stored here.
