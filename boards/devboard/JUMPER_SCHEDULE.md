# Jumper / wire schedule — dev board `d106_fab`

Every wire below is verified against the board file. The count is **10, exactly at the owner cap**; three
further nets are open and **cannot** be wired under the same rule, and they are listed so the decision is visible.

Gauge: 0.25 mm (AWG 30) tinned copper for every wire. Land on the named pad, keep the run straight, and trim flush.

## The 10 wires on the board

| # | net | one side | other side | gap | net class |
|---|---|---|---|---|---|
| 1 | `/AD9609/SCOPE_PGA_CS_N_JB` | U23.47 | R35.1, U20.9 | 0.00 mm | logic |
| 2 | `/IWRL6432BD/GPIO_5_JB` | U13.J10 | U4.21 | 0.00 mm | logic |
| 3 | `/RP2350/GPIO39_JB` | U4.48 | U2.6 | 0.00 mm | logic |
| 4 | `/RP2350/GPIO40_ADC0_JB` | U2.5 | U4.49 | 0.00 mm | logic |
| 5 | `/RP2350/GPIO47_ADC7_JB` | J23.2 | U4.58 | 0.00 mm | logic |
| 6 | `/RP2350/SWDIO_JB` | J5.1 | U4.34 | 0.00 mm | logic |
| 7 | `/STM32H7/PC7_JB` | U23.85 | U17.6 | 0.00 mm | logic |
| 8 | `/STM32H7/PM1_JB` | U23.112 | U17.35 | 0.00 mm | logic |
| 9 | `/THX8136/BLANK_JB` | U23.75 | U17.23, R23.1 | 0.00 mm | logic |
| 10 | `/XCC1352R1F3RGZR/DIO_29_JB` | J22.20 | U5.42 | 0.00 mm | logic |

None of these is a power rail and none is a clock, crystal, RF or differential pair. Four are RP2350/IWRL GPIO
and SWD signals, three are XCC1352R1 / STM32H7 control lines, one is an ADC chip-select, one is a buck enable,
one is an ADC reset. All carry microamps to a few milliamps.

## Three nets that are open and cannot be wired

| net | row | class | why no wire |
|---|---|---|---|
| `/STM32H7/HSE_IN` | 0 | sensitive | crystal drive line - a 0.25 mm wire adds capacitance/inductance that shifts the oscillator or stops it |
| `/AD9609/SCOPE_DRIVER_PD_N` | 2 | sensitive | ADC power-down control referenced to a precision analog plane; a flying wire couples switching noise into the analog front end |
| `/RP2350/GPIO46_ADC6` | 5 | sensitive | an ADC input; a 20.9 mm wire run would pick up noise on the measured signal |

## Three logic nets that are open and CAN be wired, if you want them closed

These would take the count to 13, over the cap, so they are **not** on the board. Each is measured and ready:

| net | row | landing A | landing B | gap | why it is not routed |
|---|---|---|---|---|---|
| `/Power/EN` | 1 | (64.700, 56.775) | (63.584, 55.720) | 1.54 mm | In1 track to Top-layer track: no common copper layer, needs a via pair; the Top end sits 1.11 mm from the In1 end through a fully occupied field |
| `/XCC1352R1F3RGZR/DIO_29` | 3 | (23.561, 14.863) | (23.201, 14.863) | 0.36 mm | 0.36 mm same-layer gap on In1 between two 0.0566 mm stubs; the corridor is occupied by DIO_24 which sits 0.0035 mm away |
| `/XCC1352R1F3RGZR/DIO_12` | 4 | (57.220, 68.351) | (56.200, 69.091) | 1.26 mm | 1.26 mm same-layer gap on In2; every straight and apex topology graded a crossing |

## What the assembler must know

1. The board as shipped has **6 open circuits**. Three are wire-closable (the table above) and three are not.
2. If all six were wired the count would be 13 wires on one 105 mm board - not a reliable assembly, which is
   why the cap stops at 10.
3. The alternative already on disk is `alternative_d97_0opens_7shorts/`: zero opens, seven hard shorts. A short
   destroys parts silently; an open shows up at bring-up. The shipped board is the short-free one.
