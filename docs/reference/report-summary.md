# Report summary: "LED Cube" (BÁO CÁO DỰ ÁN – NHẬP MÔN VỀ KỸ THUẬT)

Files covered:
- [BÁO CÁO_NMvKT_L13_05.docx](../../Materials/B%C3%81O%20C%C3%81O_NMvKT_L13_05.docx) — editable source (dated 03/11/2025)
- [BÁO CÁO LED Cube_2026-01-25.pdf](../../Materials/B%C3%81O%20C%C3%81O%20LED%20Cube_2026-01-25.pdf) — **newest**, period 03/11/2025 – 25/01/2026
- [BÁO CÁO_NMKT_L13_05.pptx](../../Materials/B%C3%81O%20C%C3%81O_NMKT_L13_05.pptx) — 21 slides, ESP32-only era
- Older: `BÁO CÁO LED Cube_2025-11-03.pdf`, `BÁO CÁO LED Cube_2025-12-18.pdf`

Context: HCMUT (Trường ĐH Bách Khoa – ĐHQG TP.HCM), course *Nhập môn về Kỹ thuật* (Introduction to Engineering), group L13-05, semester HK251.

## 0. Version differences (docx → PDF 2026-01-25)
| Topic | docx | PDF |
|---|---|---|
| Schematic/PCB | one set (17/11/2025) | adds 25/01/2026 set (captions say "25/01/2025", a typo) |
| Cube max current | 0.54 A | 0.43 A |
| Total power | 5 V × 0.66 A = 3.3 W | 5 V × 0.55 A = 2.75 W |
| References | ~27 | adds EasyEDA, CCC wiki, SPI video, STM32 block (CubeIDE, ITM/SWO, timers, DMA, I2C ESP32↔STM32, KiCad) |

## 1. Team
| Member | Share | Roles |
|---|---|---|
| Nguyễn Phước Khang | 40 % | Lead; circuit, PWM, purchasing, integration |
| Nguyễn Phúc Khang | 20 % | Snake movement, Dabble app code |
| Nguyễn Lưu Gia Huy | 20 % | Mica jig, fireworks, purchasing |
| Nguyễn Nhất Huy | 20 % | Food code, game state |

## 2. Goals
- Fun, creative glowing cube that touches every core skill an Electrical-faculty first-year needs (circuits, soldering, MCU code, teamwork).
- Artistic desk/night lamp; could later show images/video. Exhibited at BK Science & Engineering Day (*Ngày hội KHKT*).
- pptx design goals: sturdy, playable 3D snake, scan ≥ 30 fps, 6³ or 7³ resolution, good-looking, electrically safe.

## 3. Idea analysis (FR-DP-A-R-R-C, Table 3.1)
Functional requirement → design parameter → analysis → risk → risk response → conclusion:
- **Image/video playback:** pixel→LED map, brightness control, SD card or bit arrays. Risk: complexity → leave spare board space.
- **3D snake:** movement, reset, random food, input. Inputs compared: buttons (more soldering), serial monitor (PC tethered), phone app (Dabble, nothing extra). Chosen: phone app.
- **Resolution:** n LEDs/side → 2n³ solder joints, n² + n control lines.

  | Cube | Joints | Control lines |
  |---|---|---|
  | 5³ | 250 | 30 |
  | **6³** | **432** | **42** |
  | 7³ | 686 | 56 |

- **Fast scan:** read datasheets for clock limits ("60 fps = ? clock").
- **Stability:** legs alone bend → steel reinforcing rods per layer/column.
- **Aesthetics:** jig + diffused LEDs.

Scoring (Table 3.2, complexity/workload/time): image/video 4/5/5 = 14; snake 2/4/4 = 10 → **build the snake game**.

## 4. Method (pptx)
Research (how cubes scan, how fast) → learn (ESP32 C, Dabble, parts) → draw (leg wiring, schematic, PCB) → build & test (LEDs, shorts, light by coordinate) → final product. Task table: see [project-sheet.md](project-sheet.md#2-timeline-all-tasks-finished).

## 5. Design
### Architecture
- **6 common-anode layers** switched by P-MOSFETs (high side, "source dòng") and **36 cathode columns** sunk by constant-current drivers ("sink dòng"). Chosen because no current-sourcing driver was available in Vietnam.
- Blocks (pptx): control → signal conversion (level shift) → current source (MOSFETs) → current sink (drivers).
- Annotated photo `Chú thích LED Cube.png`: 1 P-MOSFETs, 2 power input, 3 ESP32, 4 buffer IC (3.3→5 V), 5 driver ICs ×3, 6 bench PSU, 7 cube. PSU shows 5.0 V / 0.14 A while running.

### LED driver
- Wanted: 8–16 channels, constant current, low delay (60 fps), works with 3.3 V logic.
- Chosen **MBI5026GF ×3** (16-ch constant-current sink). TLC5940/5916 (with built-in PWM) were out of stock.
- R-EXT = 1.2 kΩ → I_out = 15 × 1.26 V / 1200 Ω = **15.75 mA** per LED.
- Scan estimate (Table 5.2): 48 bits, T_bit ≥ 0.15 µs (≤ 6.67 MHz), shift 7.2 µs + 0.5 µs overhead = 7.7 µs/layer.
- No hardware PWM → **software PWM by re-sending SPI frames** with temporally distributed ON slots (Python prototype → C).

### Level shifter
- MBI5026 needs V_IH = 0.8·V_DD = 4 V at 5 V; 3.3 V GPIO is not enough.
- **SN74LS07D** open-collector buffer, each output pulled up to 5 V by 2 × 1.2 kΩ in series (R4–R11). Channels: 1 LATCH, 2 SCK, 3 MOSI, 6 OE; 4–5 unused (tie inputs to GND).

### Layer MOSFETs
- Targets (Table 5.3): −2 V ≤ V_GS(th) ≤ −4 V, Q_G < 40 nC, I > 0.54 A, low R_DS(on).
- Chosen **IRF9Z24N** (P-ch, 55 V, 12 A, TO-220).
- Per layer n: GPIO FETn → 180 Ω → gate; 7.5 kΩ gate→+5 V pull-up; source +5 V; drain → layer n anodes via XH 6-pin connector. Active LOW.
- Table 5.4: Q_g 3 nC, R_g 180 Ω, R_pu 7.5 kΩ, I_on 18 mA, t_on 164 ns, t_off 158 ns, R_DS 1.25 Ω (at weak drive), P ≈ 0.36 W → small TO-220 heatsinks.

### Power
- Bench supply set to **5 V** (NICE-POWER 30 V-10 A). Draw: ESP32 + ICs 0.12 A; cube ≤ 0.43–0.54 A (one layer at a time).
- Decoupling: 2 × 4700 µF/16 V + 3 × 100 nF on 5 V; 100 nF per IC; 2 × 100 nF at the STM32.

### Mechanical (mica jig, `khung-cố-định-led.pdf`)
121.5 × 121.5 × 3 mm mica, 6 × 6 holes Ø5.05 mm, pitch **20.3 mm** (0.5 mm shorter than the bent leg). Steel rods 2 mm × 120 mm stiffen each layer and column.

### Revisions
- 02/11/2025 schematic (first), 17/11/2025 schematic + PCB (perfboard plan), 25/01/2026: STM32F103C8T6 core board drives the cube; ESP32 IO22/IO21 ↔ STM32 PB8/PB9 I2C with 7.5 kΩ pull-ups (R18, R19); ESP32 IO4 sees +3.3 V of the STM32 to detect it; STM32 FET pins PA1–PA6.

## 6. Operation
**Game flow:** connect phone to `ESP32_Snake` in Dabble → press Start → init snake (3 segments, random) → init apple (retry if on snake) → update loop → game over → fireworks.

**Snake algorithm:** read buttons → if exactly one pressed and not a reversal, change direction → move → wrap around walls → if apple eaten, grow and respawn apple → if head hits body, game over.

**Dabble GamePad:** Up/Down/Left/Right = forward/back/left/right, Triangle = up, Cross = down, Start, Select. Library `DabbleESP32` requires ESP32 Arduino core ≤ **2.0.14**.

**Scanning:** origin (0,0,0) at the bottom-right corner nearest the player (`Hệ trục tọa độ.png`). One layer lit at a time; all FETs off → shift 6 bytes (48 bits, reversed, MSB first) → FET on → latch → OE.

**Driver chain:** MOSI → U2 → U3 → U4 (SDO→SDI). Column index = 6y + x: U2 OUT0–15 = columns 0–15, U3 = 16–31, U4 OUT0–3 = 32–35, U4 OUT4–15 spare.

**Pin map:** see [firmware.md](firmware.md).

## 7. Results, testing, limitations (collected from across the report)
- Working cube with snake + fireworks + idle effects; 5.0 V / 0.14 A typical.
- Testing: each layer with a coin cell/battery + resistor before stacking; continuity/short checks; light-by-coordinate tests; Python PWM prototype.
- Limitations: no hardware PWM, discrete high side, Dabble core-version lock, occasional jitter, media playback dropped.
- Future work: STM32 as dedicated driver (done in 01/2026), timer-interrupt + DMA refresh, media playback, OLED/LCD, KiCad PCB.

## 8. Figure → file map (`Materials/`)
| Content | File |
|---|---|
| Photos | ảnh bìa.jpg, ảnh mô tả LED Cube.jpg, Chú thích LED Cube.png |
| Concept drawings (CCC wiki style) | Cube-structure-01..09.png |
| Coordinates | Hệ trục tọa độ.png |
| Flowcharts | Quy trình vận hành game.png, Thuật toán điều khiển con rắn.png, Quy trình vận hành khối LED.png |
| Schematics / PCB | Schematic_*.png/.pdf, PCB_*.png/.pdf, *change 2026-01-25.png |
| Jig | khung-cố-định-led.pdf |
| Datasheets | MBI5026, IRF9Z24N, SN74LS07 |
| EasyEDA BOM | BOM_LED-Cube-6x6x6-V1_2025-11-17.csv |
