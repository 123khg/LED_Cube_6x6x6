# Fact sheet

> [!WARNING]
> AI-generated (Claude). Each line names its source; check it there before reuse. See [README.md](README.md) for the source tags.

## Identity

| Fact | Value | Source |
|---|---|---|
| Project | LED Cube 6x6x6 with 3D Snake game | [Report] |
| Team | Group NMvKT-L13-05, course *Nhập môn về Kỹ thuật*, HCMUT (VNU-HCM), semester HK251 | [Report] |
| Members and share | Nguyễn Phước Khang 40 % (lead; circuit, PWM, purchasing, integration); Nguyễn Phúc Khang 20 % (snake movement, Dabble); Nguyễn Lưu Gia Huy 20 % (mica jig, fireworks, purchasing); Nguyễn Nhất Huy 20 % (food, game state) | [Report] p.3, [Sheet] |
| Period | Tasks 06/10/2025 – 15/12/2025; report period 03/11/2025 – 25/01/2026 (STM32 revision) | [Sheet], [Report] |
| Repo | https://github.com/123khg/LED_Cube_6x6x6 | [Report] refs |
| Motivation | Creative, covers the skills an Electrical-faculty student needs; decorative lamp; aimed at the BK Science & Engineering Day contest (photo "Ngày hội KHKT BK.jpg" on Drive) | [Report] §2, [Drive] |
| Idea choice | Images/video scored 4/5/5 = 14; Snake 2/4/4 = 10 (complexity/workload/time) → Snake with Dabble app | [Report] Table 3.2 |
| License | Code MIT (`LICENSE.txt`); hardware design, docs, figures, photos CC BY 4.0 (`LICENSE-CC-BY-4.0.txt`); third-party datasheets and ST drivers keep their own. Author's intent: free for any use incl. commercial, with credit | author (thread, 16/12/2026) |

## Hardware

| Fact | Value | Source |
|---|---|---|
| LEDs | 216 yellow 5 mm diffused, long legs (230 bought) | [Sheet] BOM |
| Topology | 6 common-anode layers (P-MOSFET high side) × 36 cathode columns (sink driver). Chosen because no current-sourcing column driver was available in Vietnam | [Report] §5.2.1.1 |
| Joints / lines | 2n³ / n² + n → 432 joints, 42 lines | [Report] Table 3.1 |
| Column driver | 3 × MBI5026GF (SOP-24), daisy-chained U2→U3→U4; R-EXT 1.2 kΩ → 15 × 1.26 / 1200 = 15.75 mA | [Report], [Sheet], [Sch] |
| Column index | 6·y + x; U2 OUT0–15 = 0–15, U3 = 16–31, U4 OUT0–3 = 32–35 | [Sch], [Code] |
| Level shifter | SN74LS07D open-collector; each output pulled to 5 V by 2 × 1.2 kΩ in series; ch1 LATCH, ch2 SCK, ch3 MOSI, ch6 OE; 4A/5A unused | [Sch] |
| Layer switch | 6 × IRF9Z24N; FETn → 180 Ω → gate; 7.5 kΩ gate pull-up to 5 V; active LOW | [Report] Table 5.4, [Sch] |
| MOSFET calc | Qg 3 nC, I_on 18 mA, t_on 163.6 ns, t_off 157.9 ns, Rds 1.25 Ω, P 0.3645 W | [Report] Table 5.4, [Sheet] |
| Scan budget | 48 bits × 0.15 µs = 7.2 µs + 0.5 µs = 7.7 µs per layer update (max 6.67 MHz) | [Report] Table 5.2 |
| PCB line colours | Author's routing convention: red/blue = solder traces, green/cyan = jumper wires, to keep the middle wiring readable. Not binding; use whichever is easier (long red/blue traces may be jumpers) | author (thread, 16/12/2026) |
| Power | 5 V bench supply (NICE-POWER 30 V-10 A) in the report. ESP32 + ICs 0.12 A, cube ≤ 0.43 A → 2.75 W max. Running: 5.0 V / 0.14 A. Author: USB-C into the ESP32 alone runs the cube, from a charger or a laptop; bench supply and laptop USB connected together is safe; a 1 A supply is not required | [Report] §5.2.1.5, [Photo], author |
| Layer current | 36 × 15 mA = 540 mA worst-case design value (Sheet); report gives cube max 0.43 A | [Sheet], [Report] |
| Decoupling | 2 × 4700 µF 16 V; 100 nF per IC; 3 × 100 nF on +5V and 2 × 100 nF at STM32 (25/01/2026) | [Sch] |
| Jig | Mica 121.5 × 121.5 × 3 mm, 6 × 6 holes Ø5.05 mm, pitch 20.3 mm (0.5 mm shorter than the leg); hole = LED Ø + 0.05 mm | [Report] §5.2.1.6, [Sheet] |
| Layer spacing | Equal to horizontal pitch | [Sheet] jig task |
| Board | Hand-built on FR4 perfboard 15 × 20 cm; min 14 × 14 cm (pitch ≈ 8 holes, footprint ≥ 124.34 mm) | [Sheet] |
| Rods | 42 × steel 2 mm × 120 mm (36 columns + 6 layers) | [Sheet] |
| Build and mounting | Layers soldered in the jig, then the 36 rod columns raised (held upright and at height by many alligator clips) and the layers soldered onto them (layer 0 first), off the board. Cube and board are then both flipped, the board laid on top, and each column soldered from above onto a single male header pin on its pad | author (16/12/2026), [Drive] |
| Layer connector | XH2.54 6-pin; pin 1 = layer 0 (bottom) … pin 6 = layer 5 | [Sch] |
| Cost | 631,410 VND hardware (Sheet total 666,410 incl. a 35,000 snack row) | [Sheet] |
| Shops | Thegioiic, Icdayroi, Linhkienthuduc | [Sheet] |
| STM32 board | LCKFB-DKX-STM32F103C8T6 (40-pin); not in the purchase list | [Sch] BOM CSV |

## Pins

| Signal | ESP32 | STM32 | Source |
|---|---|---|---|
| MOSI / SCK | 23 / 18 (VSPI) | PB5 / PB3 (SPI1 remap) | [Code], [Sch] |
| LATCH / OE | 5 / 17 | PA15 / PA12 | [Code], [Sch] |
| FET0–5 | 13, 27, 26, 25, 33, 32 | PA1–PA6 (PA0–PA5 before 25/01/2026) | [Code], [Sch] |
| I2C SDA / SCL | 21 / 22, master | PB9 / PB8, slave 0x2A | [Code] |
| STM32 detect | IO4 input pull-down, HIGH = STM32 present | STM32 3.3 V | [Code], [Sch] |

## Firmware behaviour

| Fact | Value | Source |
|---|---|---|
| Toolchain | Arduino, esp32 core 2.0.14 (DabbleESP32 breaks above; author confirmed 3.x does not compile/upload), DabbleESP32 1.5.1; STM32CubeIDE (older 1.x release, `.ioc` from STM32CubeMX 6.5.0; newer releases changed the UI) with HAL | [Sheet], [Code] header comment, `.ioc`, author |
| Bluetooth name | `ESP32_Snake`; Dabble GamePad | [Code], [Report] §5.3.2 |
| STM32 mode | Tested on the final hardware (January 2026) | author |
| Modes | Drive (ESP32 drives cube) / Bluetooth-only (ESP32 relays 8 bytes over I2C, STM32 drives); chosen at boot in a 500 ms check; hot-plug forces `ESP.restart()` | [Code] |
| SPI config | 4 MHz, MSB first, mode 0, 60 fps, pwmRes 8, minDuty 5 %, maxBodyDuty 50 % | [Code] (report text says 5 MHz) |
| Timers | Dabble 2 ms, snake step 600 ms, food blink 150 ms, effect frame 250 ms, debug 3 s | [Code] |
| PWM | ON when `(phase × onBits) mod 2^pwmRes < onBits`; prototype in `pwm plotter.py` | [Code], [Sheet] |
| Refresh order | All FETs off, OE high → shift 6 bytes → FET on → LATCH pulse → OE low | [Code] |
| Game rules | Start with 3 segments; one button at a time; no reversing; wrap walls; food never on snake; head hits body = game over; fireworks if length ≥ 6 | [Sheet], [Code] |
| Buttons | ↑↓ = X, ←→ = Y, △✕ = Z, Start; hold Select 3 s = end + idle effects; hold ○ / □ 3 s = toggle game / Dabble debug prints | [Code] |
| Boot state | Cube dark until Start or a serial command | [Code] |
| Effects | NORMAL (random fireworks), RANDOM, RAIN, FRAME, FULL, CORNER; CLEAR | [Code] |
| Score display | Not implemented (`renderChar()` empty) | [Code] |
| Serial console | 115200 baud, line ending "New Line"; `effect <name|idle|0>`, `game start|over <0|1>`, `w a s d q e`, `fet`, `config spi 0` + `mbi`, `config <...Interval>`, `debug`, `dabble`, `restart` | [Code] |
| Coordinates | Origin bottom-right corner nearest the player; Z up, X near→far, Y right→left | [Report] §5.3.3.1, [Code] |

## Schedule

| Task | Dates (2025) | Owner | Source |
|---|---|---|---|
| Progress tracking / integration | 06/10 – 15/12 | Phước Khang | [Sheet] |
| Buy parts | 09/10 – 18/11 | Gia Huy, Phước Khang | [Sheet] |
| Jig design and order | 11/10 – 15/10 | Gia Huy | [Sheet] |
| Dabble app code | 11/10 – 09/11 | Phúc Khang | [Sheet] |
| Snake code | 11/10 – 12/12 | Phúc Khang | [Sheet] |
| PWM code (Python 17/10) | 13/10 – 14/12 | Phước Khang | [Sheet] |
| Circuit drawing | 14/10 – 17/11 | Phước Khang | [Sheet] |
| Solder LEDs (after the board) | 28/10 – 10/12 | All | [Sheet] |
| Food / game state / fireworks | 01/11 – 14/12 | Nhất Huy, Gia Huy, Phước Khang | [Sheet] |
| Solder board | 17/11 – 21/11 | All | [Sheet] |
