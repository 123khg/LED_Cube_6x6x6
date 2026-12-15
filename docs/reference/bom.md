# Bill of materials (BOM)

## Files covered

| File | Notes |
|---|---|
| [BOM_LED-Cube-6x6x6-V1_2025-11-17.csv](../../Materials/BOM_LED-Cube-6x6x6-V1_2025-11-17.csv) | EasyEDA BOM export for the 2025-11-17 schematic. Tab-separated, UTF-16 encoded (open it in a spreadsheet, not a plain text viewer). No prices or suppliers are included. |

The designators are not in the CSV; they were matched from the 2025-11-17 schematic.

## Cleaned BOM (from the CSV)

| # | Part (Name) | Value / type | Designators | Footprint | Manufacturer part | Qty |
|---|---|---|---|---|---|---|
| 1 | Header-Female-2.54_1x20 | 1x20 female header, 2.54 mm | P1, P2 (ESP32), P11, P12 (STM32) | HDR-TH_20P-P2.54-V-F | 2.54-1*20P (female) | 4 |
| 2 | LCKFB-DKX-STM32F103C8T6 | STM32F103C8T6 core board, 40 pins | U17 | CONN-TH_L53.3-W22.9 (STM32 card) | LCKFB-DKX-STM32F103C8T6 | 1 |
| 3 | HEADER-FEMALE-2.54_1X14 | 1x14 female header, 2.54 mm | P5-P10 (sockets for the 3 MBI5026 adapters) | HEADER-FEMALE-2.54_1X14 | "2.54-1*11P" (see note) | 6 |
| 4 | MBI5026GF | 16-bit constant-current LED sink driver, SSOP-24 | U2, U3, U4 | SSOP-24, 1.00 mm pitch | MBI5026GF | 3 |
| 5 | ESP32-DEVKITC | ESP32 dev board (38 pins) | U1 | ESP32-DEVKITC | ESP32-DevKitC | 1 |
| 6 | Female_Headers 1X7-2.54 | 1x7 female header | P3, P4 (socket for the SN74LS07 adapter) | FEMALE_HEADERS 1X7-2.54 | Female Headers 1X7-2.54 | 2 |
| 7 | SN74LS07DR | Hex open-collector buffer, SOIC-14 | U5 | SOIC-14, 1.27 mm pitch | SN74LS07DR | 1 |
| 8 | IRF9Z24NPBF | P-channel MOSFET, -55 V / -12 A, TO-220 | Q1-Q6 | TO-220-3 | IRF9Z24NPBF | 6 |
| 9 | 180 Ohm | Resistor, through-hole | U6-U11 (gate series) | RES-TH, 10.3 mm pitch | MF0207JT-52-180R | 6 |
| 10 | 7.5 kOhm | Resistor 1/2 W 1 %, through-hole | R12-R17 (gate pull-ups) | RES-TH, 10.5 mm pitch | MF1/2WS-7.5K 1 % | 6 |
| 11 | 100 nF | Film capacitor, 5 mm pitch | U12-U15 (decoupling) | CAP-TH 7.0 x 3.5 mm | B32559C3104K000 | 4 |
| 12 | 1.2 kOhm | Resistor 1/4 W 5 %, through-hole | R1-R3 (MBI R-EXT), R4-R11 (pull-ups) | RES-TH, 10.5 mm pitch | CF1/4W-1.2K 5 % | 11 |
| 13 | HDGC2501WV-6P | 6-pin 2.54 mm XH-type connector | U16 (layer wires) | CONN-TH_XH2.54-6P | HDGC2501WV-6P | 1 |

**Totals:** 13 line items, **52 parts**.

| Group | Line items | Parts |
|---|---|---|
| Modules / ICs (ESP32, STM32 board, MBI5026, SN74LS07) | 4 | 6 |
| Discrete semiconductors (MOSFETs) | 1 | 6 |
| Resistors (180 R, 7.5 k, 1.2 k) | 3 | 23 |
| Capacitors (100 nF) | 1 | 4 |
| Headers / connectors | 4 | 13 |

## Not in the CSV but needed

| Item | Qty | Source of the information |
|---|---|---|
| C1, C2 4700 uF electrolytic capacitor (>= 10 V) | 2 | Drawn in the 2025-11-17 schematic and PCB, missing from the CSV |
| 5 mm LEDs (diffused yellow in the photos) | 216 | 6 x 6 x 6 cube |
| SSOP-24 to DIP adapter boards + male pin headers | 3 | MBI5026GF modules plug into the 1x14 sockets (photos) |
| SOIC-14 to DIP adapter board + male pin headers | 1 | SN74LS07 module plugs into the 1x7 sockets (photos) |
| Power input headers for "+5V Terminal" / "GND Terminal" | 2 | PCB silkscreen (3-pad footprints) |
| 6-wire cable with XH female housing (U16 to the cube layers) | 1 | Photos |
| Bare/tinned wire for the cube frame, jumper wire for unrouted PCB links | as needed | Photos |
| 5 V power supply, at least 1 A recommended | 1 | Photos show a bench supply at 5.0 V |
| LED jig plate 121.5 x 121.5 mm | 1 | [khung-cố-định-led.pdf](../../Materials/khung-c%E1%BB%91-%C4%91%E1%BB%8Bnh-led.pdf) |
| **2026-01-25 additions:** R18, R19 7.5 kOhm (I2C pull-ups) | 2 | 2026-01-25 schematic |
| **2026-01-25 additions:** U18-U20 100 nF (+5V), 2x 100 nF on STM32 3.3 V (U21, U22 on PCB) | 5 | 2026-01-25 schematic / PCB |

## Notes on the CSV

- Line 3 (1x14 header) lists the manufacturer part as "2.54-1*11P" (11 pins) while the name and footprint say 1x14. Order
  **1x14** headers (or cut longer strips).
- The Chinese character after "20P" / "11P" in the manufacturer-part column means "female".
- The 7.5 k resistors are specified as 1/2 W and the 1.2 k as 1/4 W; any 1/4 W resistor is enough for both in this circuit.
- Several passives use "U" designators (U6-U15) because of how they were placed in EasyEDA.
