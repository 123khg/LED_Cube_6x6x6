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

## Unverified (AI) statements in the README

Marked 🤖 in the README: LED test resistor 150–220 Ω, USB driver CH340/CP210x, BOOT button, partition scheme, flashing STM32 off-board, putting LEDs upside down in the jig, spacer blocks, testing each LED before soldering. Confirm or replace with the team's own practice.

## Answered by the author (16/12/2026)

- DabbleESP32 version: 1.5.1 (comment at the top of the `.ino`).
- STM32 (Bluetooth-only) mode: tested on the final hardware.
- Power: max 0.55 A per the report, 0.14 A measured; USB-C into the ESP32 (charger or laptop) runs the cube; bench supply plus laptop USB together is safe.
- License: free for any use including commercial, with credit → MIT (code) + CC BY 4.0 (hardware design, docs, media).

## Still open

- Which USB-UART chip is on the ESP32 board used (for driver instructions).
- Confirm the 🤖 tips above with the team's own practice.

## Found in README review (16/12/2026)

- Steel rods: RESOLVED (author, 16/12/2026, and Drive build photos). All 36 columns are 2 mm steel rods, soldered onto single male header pins on the board; layers are then soldered onto the rods bottom-up.
- Food never spawned at coordinate 5 (`random(0, 5)`). FIXED 16/12/2026: `random(0, 6)` in the .ino and `RNG(0, 6)` in STM32 game_mechanics.c. Not yet re-tested on hardware.
- STM32 firmware runs at `.fps = 180` (config.c), ESP32 at 60.
- Jig pitch rule: the Sheet measures the leg from 3 mm below the LED body; the report says the pitch is 0.5 mm shorter than the leg (20.3 mm). Ask the author which rule to give builders using other LEDs.
- "First-year students / first semester" was removed from the README as unsourced; restore if the author confirms.
- Jig holes: author reports LEDs are still loose in 5.05 mm holes; 5.03 mm suggested but untested.
