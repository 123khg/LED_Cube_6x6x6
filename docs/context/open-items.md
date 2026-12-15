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
- No LICENSE file. [repo]

## Unverified (AI) statements in the README

Marked 🤖 in the README: LED test resistor 150–220 Ω, USB driver CH340/CP210x, BOOT button, partition scheme, USB/bench-supply back-feed advice, flashing STM32 off-board, putting LEDs upside down in the jig, spacer blocks, testing each LED before soldering. Confirm or replace with the team's own practice.

## Questions only the team can answer

- Exact DabbleESP32 library version used (the library is now at 1.6.x).
- Was the STM32 (Bluetooth-only) mode fully tested on the final hardware?
- Which ESP32 USB-UART chip is on the board used, and was the bench supply connected while using the Serial Monitor?
- Licence the team wants for hardware (e.g. CERN-OHL), code (e.g. MIT) and docs (e.g. CC BY-SA).
