# Open items

> [!WARNING]
> AI-generated (Claude). Collected while cross-checking the materials in December 2026.

## Inconsistencies in the materials

| Item | Detail | Source |
|---|---|---|
| Layer polarity in figures | Cube-structure figures draw common-cathode layers; the real cube is common-anode | `Materials/Cube-structure-*.png` vs [Report] §5.2.1.1 |
| SPI clock | Report text says SPI PWM at 5 MHz; code uses 4 MHz | [Report] §5.2.1.2, [Code] |
| Max cube current | DOCX 0.54 A / 3.3 W; PDF 0.43 A / 2.75 W | [DOCX], [Report] |
| Figure captions | PDF captions for the new schematic/PCB say "25/01/2025" (should be 2026) | [Report] Fig. 5.4–5.5 |
| EasyEDA BOM CSV | Missing the two 4700 µF capacitors; 1x14 header listed as "2.54-1*11P" | `Materials/BOM_LED-Cube-6x6x6-V1_2025-11-17.csv` |
| First schematic | 02/11/2025: SN74LS07 power pins unconnected (fixed 17/11/2025) | [Sch] |
| MOSFET spec | Report: −2 V ≤ VGS ≤ −4 V, RDS(on) < 20 Ω; Sheet: −1.8 V > VGS > −5 V, Rds < 10 Ω | [Report] Table 5.3, [Sheet] |

## Not implemented / known limitations

- Score display (`renderChar()` empty; font exists). [Code]
- Residual refresh jitter; planned timer interrupt + NVIC priorities + SPI DMA. [Code], [Report]
- No hardware PWM in MBI5026. [Report]
- Locked to esp32 core 2.0.14 by DabbleESP32. [Sheet]
- Unused SN74LS07 inputs left floating on the built board. [Code comment]
- Image/video/GIF playback dropped at the idea stage. [Report] Table 3.2
- `effect 0` (CLEAR) stops refreshing, so the last layer drawn may stay lit until `restart`. [AI, from reading the code]

## AI tips in the README (approved)

Marked 🤖 in the README: USB driver CH340/CP210x, BOOT button, partition scheme, flashing STM32 off-board, putting LEDs upside down in the jig, spacer blocks, testing each LED before soldering. Reviewed and approved by the author (16/12/2026); the 🤖 markers stay in the README to show they came from the AI.

## Answered by the author (16/12/2026)

- DabbleESP32 version: 1.5.1 (comment at the top of the `.ino`).
- STM32 (Bluetooth-only) mode: tested on the final hardware.
- Power: max 0.55 A per the report, 0.14 A measured; USB-C into the ESP32 (charger or laptop) runs the cube; bench supply plus laptop USB together is safe.
- License: free for any use including commercial, with credit → MIT (code) + CC BY 4.0 (hardware design, docs, media).
- LED testing: the team tested LEDs and layers with a multimeter (VOM) in diode-test mode, not with a battery + resistor as the Sheet's task note says. The README now gives the multimeter method.
- ESP32 board package 3.x: confirmed broken (the code does not compile/upload with DabbleESP32).
- Holding the columns in Step 5: many alligator clips keep the 36 rods upright and at the right height while the layers are soldered on.

## Still open

- Which USB-UART chip is on the ESP32 board used (for driver instructions).

## Found in README review (16/12/2026)

- Steel rods: RESOLVED (author, 16/12/2026, and Drive build photos). All 36 columns are 2 mm steel rods. The cube (columns + 6 layers, layer 0 first) is built off the board; then the cube and the board are both turned upside down, the board is laid on top, and each column is soldered from above, one at a time, onto a single male header pin on the board (author, 16/12/2026; Drive photo "Khối LED đã hàn hoàn chỉnh lên board").
- Food never spawned at coordinate 5 (`random(0, 5)`). FIXED 16/12/2026: `random(0, 6)` in the .ino and `RNG(0, 6)` in STM32 game_mechanics.c. Not yet re-tested on hardware.
- STM32 firmware runs at `.fps = 180` (config.c), ESP32 at 60.
- `initSnake()` spacing: body segment i was placed at `snake[i-1] + i × direction` (offsets 0, 1, 3, tail could start off the grid for one step). FIXED 16/12/2026 to `snake[0] + i × direction` in the `.ino` and STM32 `game_mechanics.c`. Not yet re-tested on hardware.
- Jig pitch rule: the Sheet measures the leg from 3 mm below the LED body; the report says the pitch is 0.5 mm shorter than the leg (20.3 mm). Ask the author which rule to give builders using other LEDs.
- "First-year students / first semester": now back in the README ("4 sinh viên năm nhất", HK251 = semester 1 of 2025–2026). The report's motivation section speaks of what an Electrical-faculty first-year needs; the team's year is not stated outright in the Sheet.
- Jig holes: author reports LEDs are still loose in 5.05 mm holes; 5.03 mm suggested but untested.
