# KiCad 10 read-only ERC/DRC report

Generated with KiCad CLI 10.0.7 on 2026-12-22 from commit `d4767b9` (rev 3 with the GNDA, buck and Qwiic changes). It replaces the 2026-09-26 baseline, which was taken before the rev 3 layout was finished. No repair, zone refill, board save, or design-file write was requested.

## ERC

- Source: `nest-mini-v2-drop-in-pcb.kicad_sch`
- Active errors: 0
- Excluded errors: 29
- Warnings: 117 (4 of them excluded)

| Type | Count |
| --- | ---: |
| Missing symbol library | 69 |
| Missing footprint library link | 29 |
| Power input not driven (excluded) | 27 |
| Pin-to-pin rule conflict | 13 |
| Symbol differs from library copy | 4 |
| Input pin not driven (excluded) | 2 |
| Multiple net names | 2 |

## DRC

- Source: `nest-mini-v2-drop-in-pcb.kicad_pcb`
- Active board-rule violations: 0
- Excluded violations: 3
- Unconnected items: 0
- Schematic parity findings: 0

| Excluded violation | Count | Reason |
| --- | ---: | --- |
| `touch` netclass clearance, ELEC0 to REXT, 0.25 mm instead of 0.5 mm | 2 | Fan-out at the MPR121 (U7) pins |
| Courtyard overlap, J1 and J3 | 1 | Pogo pads, not populated |

## Notes

- DRC included schematic parity and all track errors.
- All severities and excluded findings are included in the raw reports.
- Zones were not refilled and the board was not saved.
- KiCad could not find the `Agency FB` font and used `DejaVu Sans Bold` while checking.
- The missing library warnings come from symbol and footprint libraries that are not registered on the machine that ran the check.
