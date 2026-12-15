<div align="center">

[![Github][github-shield]][github-url]
[![EasyEDA][easyeda-shield]][easyeda-url]
[![Drive][drive-shield]][drive-url]
[![Sheet][sheet-shield]][sheet-url]

<br />
<img src="./Materials/01_logobachkhoasang.png" alt="HCMUT logo" width="120">

<h3 align="center">LED Cube 6x6x6 – Build your own 3D Snake cube from scratch</h3>
<p align="center">
  A beginner-friendly guide to designing, soldering and programming a 216-LED cube with an ESP32 / STM32,<br/>
  based on the "Introduction to Engineering" project of group L13-05, HCMUT (HK251).
  <br />
  <a href="./Materials/B%C3%81O%20C%C3%81O%20LED%20Cube_2026-01-25.pdf"><strong>Read the full report (Vietnamese) »</strong></a>
  <br />
  <a href="https://github.com/123khg/LED_Cube_6x6x6/issues/new?labels=bug">Report Bug</a>
  &middot;
  <a href="https://github.com/123khg/LED_Cube_6x6x6/issues/new?labels=enhancement">Request Feature</a>
</p>
</div>

<details>
  <summary style="font-size: 20px; font-weight: 500;">📚 Table of Contents</summary>
  <ol>
    <li><a href="#-about-the-project">About The Project</a></li>
    <li><a href="#-learning-path">Learning Path</a></li>
    <li><a href="#-how-an-led-cube-works">How an LED Cube Works</a></li>
    <li><a href="#-getting-started">Getting Started</a></li>
    <li><a href="#-build-guide">Build Guide (Steps 1–9)</a></li>
    <li><a href="#-firmware-explained">Firmware Explained</a></li>
    <li><a href="#-make-it-your-own">Make It Your Own</a></li>
    <li><a href="#-troubleshooting">Troubleshooting</a></li>
    <li><a href="#-repository-structure">Repository Structure</a></li>
    <li><a href="#-resources">Resources</a></li>
    <li><a href="#-contact">Contact</a></li>
    <li><a href="#-acknowledgments">Acknowledgments</a></li>
  </ol>
</details>

## 📦 About The Project

<div align="center">
  <img src="./Materials/%E1%BA%A3nh%20b%C3%ACa.jpg" alt="Finished LED cube" style="width:80vw; max-width:640px;" />
</div>

A **6 × 6 × 6 cube of 216 yellow 5 mm LEDs** that you can play **3D Snake** on from your phone. When the game ends it shows the score and a fireworks show; when idle it loops through light effects.

The project was built in about 10 weeks (Oct 2025 – Jan 2026) by four first-year students with no prior electronics experience. This README turns that project into a tutorial: every design decision, calculation, template and learning resource we used is here, so you can build the same cube or design your own.

**What you will learn**

- Basic circuits: Ohm's law, LEDs, resistors, capacitors, MOSFETs as switches
- **Multiplexing**: driving 216 LEDs with 42 control lines
- Shift registers / constant-current drivers over **SPI**, level shifting 3.3 V → 5 V
- Software **PWM** for brightness and how to make it flicker-free
- Schematic and PCB design in **EasyEDA**, perfboard soldering
- Embedded C/C++ on **ESP32 (Arduino)** and **STM32 (HAL, CubeIDE)**, Bluetooth, I2C
- Project management: requirement analysis, task tracking, BOM and budgeting

**Features**

- 3D Snake in 6 directions, wrap-around walls, brightness gradient from head to tail
- Phone control through the free **Dabble** app (Bluetooth gamepad)
- 8-bit software PWM per LED with "temporal distribution" to reduce flicker
- Fireworks and idle effects (random, rain, frame, full, corner cube)
- Two controller options on the same board: **ESP32 alone**, or **STM32 drives the cube while ESP32 only relays Bluetooth over I2C** (auto-detected)
- Serial debug console for testing every layer, every driver line and every setting

### 🧰 Built With

<div align="center">

[![ESP32]][esp32-url]
[![STM32]][stm32-url]
[![Arduino]][arduino-url]
[![C]][c-url]
[![EasyEDA]][easyeda-home]
[![Python]][python-url]

</div>

## 🧭 Learning Path

Do not try to learn everything first. Follow the phases in order; each one ends with something you can test. All links come from our [project sheet](docs/reference/project-sheet.md#1-literature-review--learning-resources).

| Phase | Learn | Resources | You are done when… |
|---|---|---|---|
| 0. Plan | How to plan a project, Git basics | [Planning a project](https://www.youtube.com/watch?v=qCITOeXhMeY), [Git CLI (first 2 videos)](https://youtube.com/playlist?list=PL-osiE80TeTuRUfjRe54Eea17-YfnOOAx) | You have a task sheet and a repo ([Step 1](#step-1--plan-the-project)) |
| 1. Electricity | Voltage, current, resistors, diodes, LEDs, capacitors | [Current & voltage](https://www.youtube.com/watch?v=mc979OhitAg), [Resistors](https://www.youtube.com/watch?v=DYcLFHgVCn0), [Series/parallel](https://www.youtube.com/watch?v=bTnQUZ4Hi-E), [Diodes](https://www.youtube.com/watch?v=Fwj_d3uO5g8), [LEDs](https://www.youtube.com/watch?v=O8M2z2hIbag&t=503s), [LED resistor calc](https://www.youtube.com/watch?v=EeCh68a1GEg), [Capacitors](https://www.youtube.com/watch?v=X4EUwTwZ110), [Full playlist](https://www.youtube.com/playlist?list=PLWv9VM947MKi_7yJ0_FCfzTBXpQU-Qd3K) | You can light one LED from 5 V and calculate its resistor |
| 2. LED cubes | Rows, columns, layers, multiplexing, ghosting | [CCC 3x3x3 explanation](https://wiki.cccgoe.de/wiki/LED_Cube/Understanding_The_Electronics), [Jameco 4x4x4](https://www.jameco.com/Jameco/workshop/JamecoBuilds/4x4x4ledcube.html), [Jameco 8x8x8](https://www.jameco.com/Jameco/workshop/JamecoFavorites/8x8x8-led-cube.html), [6x6x6 effects](https://www.youtube.com/watch?v=BbzQav1vOHM) | You can explain [Cube-structure-08](Materials/Cube-structure-08.png) |
| 3. ICs & interfaces | ICs, SPI, decoupling, datasheets | [What is an IC](https://www.youtube.com/watch?v=drtUkvtxp6s&t=52s), [SPI intro](https://www.youtube.com/watch?v=0nVNwozXsIc), [SparkFun SPI](https://learn.sparkfun.com/tutorials/serial-peripheral-interface-spi/all), decoupling: [1](https://www.youtube.com/watch?v=WytU5uj78-4) [2](https://www.youtube.com/watch?v=BcJ6UdDx1vg) [3](https://www.youtube.com/watch?v=2v8zBj7_sxg), our [datasheet notes](docs/reference/datasheets.md) | You understand [the schematic](#step-2--design-the-circuit) |
| 4. Soldering | Through-hole soldering, LED columns | [Soldering LED columns](https://www.youtube.com/watch?v=8Nhl7syK334&t=3s) | One tested layer ([Step 4](#step-4--solder-and-test-the-6-layers)) |
| 5. ESP32 code | GPIO, SPI, timing, structs/enums | [ESP32 GPIO](https://randomnerdtutorials.com/esp32-pinout-reference-gpios/), [ESP32 SPI](https://randomnerdtutorials.com/esp32-spi-communication-arduino/), [millis() overflow](https://www.gammon.com.au/forum/?id=12127), [structs](https://www.tutorialspoint.com/structs-in-arduino-program), [enums](https://moldstud.com/articles/p-exploring-enums-in-arduino-enhancing-your-data-types-for-better-coding) | The cube shows a pattern ([Step 7](#step-7--flash-the-esp32)) |
| 6. STM32 (optional) | HAL, timers, I2C slave, debugging | [STM32 beginner](https://www.youtube.com/playlist?list=PLVfOnriB1RjWT_fBzzqsrNaZRPnDgboNI), [STM32 advanced](https://www.youtube.com/playlist?list=PLtuqBdbsL-DvXMyzhGnODxjYmrH9v-PPY), [HAL GPIO](https://deepbluembedded.com/stm32-gpio-write-pin-digital-output-lab/), [Timers](https://www.youtube.com/watch?v=VfbW6nfG4kw), [Prescaler](https://www.youtube.com/watch?v=94gsG0nUDs4), [STM32 SPI](https://www.youtube.com/watch?v=eFKeNPJq50g), [ESP32 I2C](https://randomnerdtutorials.com/esp32-i2c-master-slave-arduino/), [STM32 I2C slave](https://controllerstech.com/stm32-as-i2c-slave-part-1/), [Live Expressions](https://www.youtube.com/watch?v=Nyml66k_Ppk) | STM32 drives the cube ([Step 8](#step-8--optional-flash-the-stm32)) |
| 7. Go further | DMA, DAC, displays, KiCad | [DAC + DMA](https://www.youtube.com/watch?v=0N4ECamZw2k), [Timer-triggered DMA](https://www.youtube.com/watch?v=RQJkvEv-3dI), [I2C LCD](https://www.youtube.com/watch?v=g7d5VEQat3o), [SSD1306 OLED](https://www.youtube.com/watch?v=z1Px6emHIeg), [KiCad](https://www.youtube.com/playlist?list=PLUOaI24LpvQPls1Ru_qECJrENwzD7XImd) | See [Make It Your Own](#-make-it-your-own) |

## 💡 How an LED Cube Works

Read these sketches in order (they show a 3×3×3 cube, the idea is the same):

| | |
|---|---|
| <img src="Materials/Cube-structure-01.png" width="260"/><br/>**1.** Battery → resistor → LED. | <img src="Materials/Cube-structure-03.png" width="260"/><br/>**2.** A layer: LEDs share one leg, each other leg has its own switch. |
| <img src="Materials/Cube-structure-06.png" width="260"/><br/>**3.** A cube: each **column** shares one leg, each **layer** shares the other. 9 + 3 switches control 27 LEDs. | <img src="Materials/Cube-structure-07.png" width="260"/><br/>**4.** Close one column switch and one layer switch: exactly one LED lights. |
| <img src="Materials/Cube-structure-08.png" width="260"/><br/>**5.** Try two LEDs in different rows and layers at once: 4 light up (**ghosting**). | <img src="Materials/Cube-structure-09.png" width="260"/><br/>**6.** Fix: light **one layer at a time**, very fast (multiplexing). Switches become transistors/ICs. |

For our 6×6×6 cube:

- **36 columns** share their **cathodes** (−). Each column goes to one output of a constant-current **sink** driver (3 × MBI5026, 16 outputs each).
- **6 layers** share their **anodes** (+). Each layer is switched to +5 V by a **P-channel MOSFET** (IRF9Z24N).
- The microcontroller shows layer 0, then 1 … 5, then again, 60 times a second. Your eye sees a full 3D image.

> ⚠️ The sketches above draw the layers as common **cathode**. Our real cube is the opposite: **common-anode layers, cathode columns**. Build it like ours.

General formula for an n×n×n cube: **2n³ solder joints** and **n² + n control lines** (6³ → 432 joints, 42 lines).

## 🐢 Getting Started

### 🛠️ Prerequisites

**Skills:** none required, follow the [Learning Path](#-learning-path). Expect about 30–40 hours of soldering for the cube and board.

**Tools**

- Soldering iron (temperature-controlled recommended), 0.3 mm 63/37 solder, flux, solder sucker/wick
- Multimeter (continuity mode is your best friend)
- 5 V bench power supply, or a good 5 V ≥ 1 A adapter
- Side cutters, flat pliers, ruler
- A 5 V source + 220 Ω resistor (or a coin cell) to test LEDs
- The mica **LED jig** (see [Step 3](#step-3--make-the-led-jig))

**Software**

- [Arduino IDE](https://www.arduino.cc/en/software) with **esp32 by Espressif v2.0.14** (⚠️ not 3.x, see [Step 7](#step-7--flash-the-esp32)) and library **DabbleESP32 1.5.1**
- [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html) + an ST-Link (only for the STM32 option)
- [EasyEDA](https://easyeda.com/) to open/modify the circuit ([our project](https://oshwlab.com/khgallgaming/led-cube))
- **Dabble** app by STEMpedia on your phone (Google Play / App Store)
- Python 3 + matplotlib (optional, for the PWM plotter)

### 🧾 Bill of Materials

Total hardware cost: **≈ 631,000 VND (≈ 25 USD)**, bought from Thegioiic, Icdayroi and Linhkienthuduc (HCMC). Full table with links: [project-sheet.md](docs/reference/project-sheet.md#4-purchase-bom-vnd-all-bought); EasyEDA BOM: [bom.md](docs/reference/bom.md).

| Part | Qty | Note |
|---|---|---|
| Yellow 5 mm **diffused** LED, long legs | 216 (+14 spare) | Diffused = no glare |
| ESP32 DevKit (38-pin, NodeMCU LuaNode32) | 1 | Controller + Bluetooth |
| STM32F103C8T6 core board | 1 | Optional second controller |
| MBI5026GF (SSOP-24) + SOP→DIP adapters | 3 | 16-ch constant-current sink |
| SN74LS07D (SOIC-14) + SOP-14→DIP adapter | 1 | 3.3 V → 5 V level shifter |
| IRF9Z24N P-MOSFET + TO-220 heatsink | 6 (+2 spare) | Layer switches |
| Resistors 1.2 kΩ / 7.5 kΩ / 180 Ω | 11 / 8 / 6 | R-EXT & pull-ups / gate pull-ups & I2C / gate |
| Capacitors 4700 µF 16 V / 100 nF | 2 / ~10 | Bulk / decoupling |
| FR4 perfboard 15 × 20 cm | 1 | Board must be ≥ 14 × 14 cm |
| Female headers 1×20, 1×14, 1×7, 1×3; male headers | — | Everything is socketed, so chips are replaceable |
| XH2.54 6-pin connector + 6-wire cable | 1 | Layer wires |
| Steel rod 2 mm × 120 mm | 42 | 36 columns + 6 layers, makes the cube rigid |
| Solid-core wire, M3 standoffs & screws | — | Jumpers, board feet |
| 3 mm mica jig 121.5 × 121.5 mm (laser cut) | 1 | [Drawing](Materials/khung-c%E1%BB%91-%C4%91%E1%BB%8Bnh-led.pdf) |

## 🔨 Build Guide

### Step 1 – Plan the project

Use our templates, they are what made a 4-person beginner team finish on time:

1. **Requirement analysis (FR-DP-A-R-R-C table):** for every *Functional Requirement* write the *Design Parameter*, *Analysis*, *Risk*, *Risk Response* and *Conclusion*. Then score the options (complexity, workload, time). We compared "show images/video" (score 14) with "3D snake" (score 10) and chose Snake. See [report-summary §3](docs/reference/report-summary.md#3-idea-analysis-fr-dp-a-r-r-c-table-31).
2. **Task table:** task, start, due, *rules / desired result*, note, owner, status. Write the rules of done before starting (example: *"snake cannot reverse, wraps through walls, one button at a time"*). Our timeline is in [project-sheet §2](docs/reference/project-sheet.md#2-timeline-all-tasks-finished).
3. **Purchase list:** item, shop, link, qty, price, payer, bought ✓.
4. **Literature list:** topic, description, channel, link.

👉 Copy the structure of our [Google Sheet][sheet-url] (File → Make a copy) and the [report](Materials/B%C3%81O%20C%C3%81O_NMvKT_L13_05.docx) as your templates.

Rough schedule that worked for us: jig (week 1) → PWM prototype in Python (week 2) → schematic (weeks 2–6) → buy parts → solder board (1 week) → solder cube (2–3 weeks) → game code (in parallel) → integration.

### Step 2 – Design the circuit

<div align="center"><img src="Materials/Schematic_LED-Cube-6x6x6-V1_2026-01-25.png" alt="Schematic" style="width:90vw; max-width:900px;" /></div>

Latest schematic: [PNG](Materials/Schematic_LED-Cube-6x6x6-V1_2026-01-25.png) · [17/11/2025 PDF](Materials/Schematic_LED-Cube-6x6x6-V1_2025-11-17.pdf) · [EasyEDA project](https://oshwlab.com/khgallgaming/led-cube) · net-by-net notes: [schematic-and-pcb.md](docs/reference/schematic-and-pcb.md)

```mermaid
flowchart LR
    PSU[5 V supply] --> V5[+5V rail<br/>2x4700 µF]
    MCU[ESP32 or STM32<br/>3.3 V logic] -- MOSI SCK LATCH OE --> LS[SN74LS07<br/>+2.4 kΩ pull-ups to 5 V]
    LS --> MBI[3x MBI5026 daisy chain<br/>48 outputs, 36 used]
    MBI -- 36 cathode columns --> CUBE[6x6x6 LEDs]
    MCU -- FET0..5 --> Q[6x IRF9Z24N<br/>180 Ω gate, 7.5 kΩ pull-up]
    Q -- 6 anode layers --> CUBE
    V5 --> Q
```

The key design decisions and the numbers behind them:

| Block | Choice | Why / calculation |
|---|---|---|
| Column driver | **MBI5026** ×3 | Constant current → every LED equally bright, **no LED resistors needed**. Current set by one resistor: I = 15 × 1.26 V / R-EXT = 15 × 1.26 / 1200 = **15.75 mA**. (TLC5940/5916 would be better but were out of stock.) |
| Level shifter | **SN74LS07** open-collector + 2 × 1.2 kΩ pull-ups to 5 V | MBI5026 needs V_IH ≥ 0.8 × 5 V = 4 V; a 3.3 V pin is not enough. |
| Layer switch | **IRF9Z24N** P-MOSFET | Must carry 36 × 15.75 mA ≈ **0.57 A**; LOW on the gate (via 180 Ω) turns the layer on, 7.5 kΩ pull-up to 5 V keeps all layers **off** during boot. |
| Speed | 4 MHz SPI | 48 bits × 0.15 µs = 7.2 µs + 0.5 µs latch = **7.7 µs per update** → easily 60 fps × 6 layers with 256 PWM steps. |
| Power | 5 V, ≥ 1 A | Measured 0.14 A typical; worst case ≈ 0.7 A. 4700 µF caps absorb layer-switching spikes, 100 nF next to every IC. |
| Mechanics | 20.3 mm LED pitch | 8 perfboard holes; cube footprint ≥ 124 mm → board ≥ 14 × 14 cm. |

The STM32 option (revision 25/01/2026, see [Schematic change](Materials/Schematic%20change%202026-01-25.png)): both boards share the SPI and FET nets; the STM32's 3.3 V is wired to ESP32 **IO4**, and the two talk over **I2C** (ESP32 IO21/22 ↔ STM32 PB9/PB8, 7.5 kΩ pull-ups).

**Pin map**

| Signal | ESP32 | STM32 | Goes to |
|---|---|---|---|
| MOSI | IO23 | PB5 | SN74LS07 3A → MBI5026 SDI (U2) |
| SCK | IO18 | PB3 | SN74LS07 2A → MBI5026 CLK |
| LATCH | IO5 | PA15 | SN74LS07 1A → MBI5026 LE |
| OE (active LOW) | IO17 | PA12 | SN74LS07 6A → MBI5026 /OE |
| FET0…FET5 (active LOW) | IO13, 27, 26, 25, 33, 32 | PA1…PA6 | 180 Ω → MOSFET gate, layer 0 (bottom) … 5 (top) |
| I2C SDA / SCL | IO21 / IO22 | PB9 / PB8 | ESP32 ↔ STM32 |
| STM32 detect | IO4 (pull-down) | 3.3 V | — |

Column wiring: column index = 6·y + x. U2 OUT0–15 = columns 0–15, U3 = 16–31, U4 OUT0–3 = 32–35.

### Step 3 – Make the LED jig

Laser-cut a **121.5 × 121.5 × 3 mm** mica (acrylic) plate with **6 × 6 holes of Ø5.05 mm** at **20.3 mm pitch**, 10 mm from the edges ([drawing](Materials/khung-c%E1%BB%91-%C4%91%E1%BB%8Bnh-led.pdf)). Drilled wood or MDF also works.

How to choose the pitch for your LEDs: bend the leg that will connect horizontally, measure from 3 mm below the LED body to the leg tip, and make the pitch **0.5 mm shorter** than that so neighbouring legs overlap for soldering. Hole = LED diameter + 0.05 mm (snug, not tight).

### Step 4 – Solder and test the 6 layers

1. **Test every LED** before soldering (5 V + 220 Ω). Replacing an LED inside a finished cube is painful.
2. Put 36 LEDs **upside down** in the jig, all facing the same way.
3. Bend each **anode (+, long leg)** 90° in the same direction so it touches the next LED's anode, and solder them into rows. Lay a **2 mm steel rod** across the rows and solder every row to it: this is the layer's common anode and its backbone.
4. Leave every **cathode (−, short leg)** pointing straight up. These become the columns.
5. **Test the layer:** + of your 5 V/220 Ω tester on the anode rod, − on each cathode in turn. All 36 must light. Fix it now.
6. Pop the layer out and repeat 6 times. Keep all layers in the same orientation.

> 💡 Straight rows and equal leg lengths are what make the cube look good. Take your time on layer 1; the rest go faster.

### Step 5 – Build the control board

<div align="center"><img src="Materials/PCB_LED-Cube-6x6x6-V1_2026-01-25.png" alt="PCB layout" style="width:90vw; max-width:900px;" /></div>

The layout ([PNG](Materials/PCB_LED-Cube-6x6x6-V1_2026-01-25.png), [1:1 PDF of 17/11/2025](Materials/PCB_LED-Cube-6x6x6-V1_2025-11-17.pdf)) is drawn in EasyEDA but **built by hand on a 15 × 20 cm perfboard**: red/blue lines are solder traces, cyan lines are jumper wires.

1. Solder the **6 × 6 column pads** grid (20.3 mm pitch) on the right side first, matching the jig.
2. Solder the **SMD chips onto their adapters** (MBI5026 ×3, SN74LS07), then male headers on the adapters. Everything plugs into **female headers**, so a dead chip or board is a 1-minute swap.
3. Solder the female headers (ESP32 1×20 ×2, STM32 1×20 ×2, MBI 1×14 ×6, LS07 1×7 ×2), resistors, capacitors (mind the 4700 µF polarity!), MOSFETs with heatsinks, the 6-pin XH layer connector and the +5V / GND terminals.
4. Route the traces and jumper wires following the schematic. Tie the **unused SN74LS07 inputs (4A, 5A) to GND**.
5. **Before inserting any chip:** check with the multimeter that +5V and GND are not shorted, that every MBI output reaches its column pad, and that every pin goes where the [netlist](docs/reference/schematic-and-pcb.md#2-netlist-block-by-block-2026-01-25-revision-unless-noted) says.
6. Power up with no chips: 5 V on the right pins, nothing gets warm. Then insert the chips.

<div align="center"><img src="Materials/Ch%C3%BA%20th%C3%ADch%20LED%20Cube.png" alt="Annotated build" style="width:80vw; max-width:640px;" /><br/><em>1 MOSFETs · 2 power input · 3 ESP32 · 4 level shifter · 5 MBI5026 drivers · 6 5 V bench supply · 7 the cube</em></div>

### Step 6 – Stack the cube

1. Push the 36 cathode legs of **layer 0** into the column pads and solder them. Use 2 mm rods as columns where the legs are too short.
2. Stack the next layer on top: its cathode legs solder onto the cathodes of the layer below. Keep the spacing equal (we used about one pitch, ~20 mm); a few spacer blocks help.
3. Solder one wire from each layer's anode rod to the **XH connector**: pin 1 = layer 0 (bottom) … pin 6 = layer 5 (top).
4. Test each layer/column with the [serial console](#serial-debug-console) before moving on.

Coordinate system used by the code (origin at the bottom corner nearest the player):

<div align="center"><img src="Materials/H%E1%BB%87%20tr%E1%BB%A5c%20t%E1%BB%8Da%20%C4%91%E1%BB%99.png" alt="Coordinate system" style="width:60vw; max-width:480px;" /></div>

Right-hand rule: thumb = **Z** (layer, bottom → top), index = **X** (row, near → far), middle = **Y** (column, right → left).

### Step 7 – Flash the ESP32

1. Arduino IDE → *Boards Manager* → install **esp32 by Espressif Systems v2.0.14**.
   > ⚠️ DabbleESP32 does **not** compile on core 3.x (`ledcAttachPin` was renamed). Downgrade if you already have 3.x.
2. *Library Manager* → install **DabbleESP32** (1.5.1).
3. Open [`LED_Cube_6x6x6.ino`](LED_Cube_6x6x6.ino), board **ESP32 Dev Module**, select the COM port, Upload.
4. Open the Serial Monitor at **115200 baud**. With no STM32 plugged in you should see `STM32 is not connected, switching to Drive mode` and the cube starts its idle effects.

> ⚠️ Turn the bench supply **off** while the USB cable is plugged in for flashing, or the two 5 V sources fight each other.

### Step 8 – (Optional) Flash the STM32

1. Open [`STM32F103C8T6/`](STM32F103C8T6) in **STM32CubeIDE** (*File → Open Projects from File System*). Pin setup is in `LED Cube STM32F103C8T6.ioc`.
2. Connect an ST-Link to **SWDIO (PA13), SWCLK (PA14), GND, 3.3 V**. Build and Run.
3. Plug the STM32 into its headers and reset the ESP32. It now prints `STM32 is connected, switching to Bluetooth-only mode`: the ESP32 only forwards the 8 gamepad bytes over I2C (address 0x2A) and the STM32 drives the cube.

### Step 9 – Play

1. Install **Dabble**, enable Bluetooth, tap *Connect* → **ESP32_Snake**.
2. Open the **GamePad** module and press **Start**.

| Button | Move |
|---|---|
| ↑ / ↓ | forward / backward (X) |
| ← / → | left / right (Y) |
| △ / ✕ | up / down (Z) |
| Start | start a game |
| Select (hold 3 s) | end the game and return to idle effects |
| ○ / □ (hold 3 s) | toggle game / Dabble debug prints |

Rules: the snake can't reverse into itself, passes through walls to the opposite side, grows when it eats the blinking food, and the game ends when the head hits the body. Reach length 6 to "win" the fireworks.

<div align="center">
<img src="Materials/Quy%20tr%C3%ACnh%20v%E1%BA%ADn%20h%C3%A0nh%20game.png" alt="Game flow" style="width:40vw; max-width:360px;" />
<img src="Materials/Thu%E1%BA%ADt%20to%C3%A1n%20%C4%91i%E1%BB%81u%20khi%E1%BB%83n%20con%20r%E1%BA%AFn.png" alt="Snake algorithm" style="width:40vw; max-width:360px;" />
</div>

## 🧠 Firmware Explained

Full notes: [firmware.md](docs/reference/firmware.md).

**Canvas.** Every frame is a `uint8_t canvas[6][6][6]` (`[z][y][x]`) where each value is a **brightness in %** (0–100). Game, text and fireworks each draw into their own canvas.

**Refresh loop** (`SPIControlHub`, runs as fast as possible):

<div align="center"><img src="Materials/Quy%20tr%C3%ACnh%20v%E1%BA%ADn%20h%C3%A0nh%20kh%E1%BB%91i%20LED.png" alt="Refresh flowchart" style="width:40vw; max-width:360px;" /></div>

1. `PWMCalc` – turn this layer's 36 brightness values into on/off for the current PWM phase.
2. `SPIByteMapping` – flatten the 6×6 layer into 36 bits in wiring order, pad to 48 bits, **reverse** (the first bit shifted ends up in the last driver) and pack into 6 bytes.
3. `SPIOutput` – all FETs off and OE high (blank) → shift 6 bytes → this layer's FET on → pulse LATCH → OE low. Blanking first prevents ghosting between layers.
4. Every 1/(60 × 6) s move to the next layer.

**Flicker-free PWM.** The MBI5026 has no PWM, so brightness is made by re-sending frames. With 2^8 = 256 phases, a LED at d % is ON in `onBits = d × 256 / 100` phases. Instead of one ON block (visible flicker at low brightness), the ON phases are **spread evenly**: a LED is on when `(phase × onBits) mod 256 < onBits`. The idea was prototyped in [`pwm plotter.py`](LED%20Cube%20PWM%20Temporal%20Distribution%20Linearization/pwm%20plotter.py).

**Tunable settings** (top of the `.ino`, or live over serial): `SPIConfig spi = {4 MHz, MSBFIRST, MODE0, fps 60, pwmRes 8, minDuty 5 %, maxBodyDuty 50 %}`, snake step 600 ms, food blink 150 ms, fireworks frame 250 ms.

### Serial debug console

Type into the Serial Monitor (115200 baud, ESP32 Drive mode):

| Command | Does |
|---|---|
| `fet <0-5> <0\|1>` | Force a layer MOSFET (0 = on) |
| `mbi <data\|clock\|latch\|enable> <0\|1>` | Wiggle a driver line by hand |
| `config <spi\|gameInterval\|dabbleInterval\|foodInterval> <value>` | Change settings live |
| `debug <game\|dabble\|serial> <0\|1>` | Toggle debug prints |
| `game <start\|over> <0\|1>`, `effect <name>` | Start the game / show an effect |
| `move` then `w a s d q e` | Steer without a phone |
| `restart` | Reboot the ESP32 |

## 🎨 Make It Your Own

- **Other sizes:** n×n×n needs n² columns (⌈n²/16⌉ MBI5026) and n layer MOSFETs. Check the layer current n² × I_LED against your MOSFET and supply, and the scan budget: ⌈n²/16⌉ × 16 bits × T_bit × n layers × fps × 2^pwmRes must stay below 1 s.
- **Brightness:** change R-EXT (lower = brighter, max 90 mA per output) or `maxBodyDuty`.
- **New effects:** write a function that fills `fireworksCanvas` and add it to the `FireworksEffects` enum.
- **Ideas we did not finish:** timer-interrupt + DMA refresh to remove the last jitter, image/GIF playback from an SD card, a real PCB in KiCad, OLED score display.

## 🩺 Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| Whole layer dark | Broken anode joint or wire to XH pin; try `fet <n> 0`; check the MOSFET gate goes to ~0 V |
| Whole column dark | Broken cathode joint between layers, or MBI output not reaching the pad |
| Faint "ghost" LEDs on other layers | Layer switched before blanking (keep the order in `SPIOutput`); slow pull-ups → lower the SPI clock |
| Random garbage / wrong LEDs | Bits in the wrong order (check `SPIByteMapping`), SN74LS07 not powered, pull-ups missing, SPI too fast for 2.4 kΩ pull-ups |
| All layers on at boot | Missing 7.5 kΩ gate pull-up |
| DabbleESP32 compile errors | ESP32 core is 3.x → install **2.0.14** |
| Phone can't find the cube | Device name is `ESP32_Snake`; the ESP32 must be in Drive or Bluetooth-only mode (check the serial log) |
| ESP32 keeps restarting | STM32 was plugged/unplugged while running (hot-swap triggers a deliberate restart) or IO4 is floating |
| Flicker or uneven brightness | Lower `pwmRes`, raise SPI clock, or move the refresh into a timer interrupt (STM32) |

## 🗂️ Repository Structure

```
LED_Cube_6x6x6/
├── LED_Cube_6x6x6.ino          # ESP32 firmware (Arduino): game, effects, SPI/PWM, Dabble, serial console
├── STM32F103C8T6/              # STM32CubeIDE project (drives the cube, I2C slave of the ESP32)
│   └── Core/{Inc,Src}/         # main.c, config.c, game_mechanics.c, font.c
├── LED Cube PWM Temporal Distribution Linearization/
│   └── pwm plotter.py          # PWM slot visualiser (Python prototype)
├── ESP_IDF/                    # placeholder for a future ESP-IDF port (empty)
├── Materials/                  # report (PDF/DOCX/PPTX), schematics, PCB, jig, datasheets, figures, BOM
└── docs/reference/             # condensed notes of everything in Materials and the project sheet
```

| Reference note | Covers |
|---|---|
| [report-summary.md](docs/reference/report-summary.md) | The BÁO CÁO report: analysis, calculations, flowcharts, results |
| [schematic-and-pcb.md](docs/reference/schematic-and-pcb.md) | Netlist, revisions, PCB layout, beginner design notes |
| [mechanical-and-diagrams.md](docs/reference/mechanical-and-diagrams.md) | Cube structure figures, coordinates, jig, flowcharts |
| [datasheets.md](docs/reference/datasheets.md) | MBI5026, IRF9Z24N, SN74LS07 key specs |
| [bom.md](docs/reference/bom.md) | EasyEDA BOM + missing items |
| [project-sheet.md](docs/reference/project-sheet.md) | Google Sheet: resources, timeline, calculations, purchase BOM |
| [drive-pictures.md](docs/reference/drive-pictures.md) | Build photos and videos on Google Drive |
| [firmware.md](docs/reference/firmware.md) | Pin maps, pipeline, modes, serial commands |

## 🔗 Resources

- 📊 [Project management sheet][sheet-url] – literature review, timeline, calculations, BOM
- 📷 [Build photos & videos][drive-url] – soldering, testing, final demo ([index](docs/reference/drive-pictures.md))
- ⚡ [EasyEDA project][easyeda-url] – schematic and PCB source
- 📄 [Report (PDF)](Materials/B%C3%81O%20C%C3%81O%20LED%20Cube_2026-01-25.pdf) · [DOCX](Materials/B%C3%81O%20C%C3%81O_NMvKT_L13_05.docx) · [Slides](Materials/B%C3%81O%20C%C3%81O_NMKT_L13_05.pptx)
- 📑 Datasheets: [MBI5026](Materials/MBI5026%20Datenblatt%20-%20Datasheet.pdf) · [IRF9Z24N](Materials/infineon-irf9z24n-datasheet-en.pdf) · [SN74LS07](Materials/sn74ls07.pdf)

## 📞 Contact

- [Nguyen Phuoc Khang](https://facebook.com/KhgPh) – circuit, PWM, integration ([GitHub](https://github.com/123khg))

> Project Link: [https://github.com/123khg/LED_Cube_6x6x6](https://github.com/123khg/LED_Cube_6x6x6)

## 🙏 Acknowledgments

Group L13-05, *Nhập môn về Kỹ thuật* (Introduction to Engineering), Ho Chi Minh City University of Technology (HCMUT – VNU-HCM):

- **Nguyễn Phước Khang** – team lead, circuit & PCB design, SPI/PWM driver, purchasing, integration, documentation
- **Nguyễn Phúc Khang** – snake movement, Dabble input
- **Nguyễn Lưu Gia Huy** – LED jig, fireworks effects, purchasing
- **Nguyễn Nhất Huy** – food spawning, game state

Thanks to the [CCC Göttingen wiki](https://wiki.cccgoe.de/wiki/LED_Cube/Understanding_The_Electronics) for the cube-structure explanation and to every creator in the [learning path](#-learning-path).

<!-- MARKDOWN LINKS & IMAGES -->
[github-shield]: https://img.shields.io/badge/Github-black?style=for-the-badge&logo=github&logoColor=white
[github-url]: https://github.com/123khg/LED_Cube_6x6x6
[easyeda-shield]: https://img.shields.io/badge/EasyEDA-Schematic_%26_PCB-1765F0?style=for-the-badge
[easyeda-url]: https://oshwlab.com/khgallgaming/led-cube
[drive-shield]: https://img.shields.io/badge/Google_Drive-Pictures-34A853?style=for-the-badge&logo=googledrive&logoColor=white
[drive-url]: https://drive.google.com/drive/folders/1MhHdfYqvqGAS1z6fCQy--UKs2MNIxlIX?usp=sharing
[sheet-shield]: https://img.shields.io/badge/Google_Sheets-Project_Management-0F9D58?style=for-the-badge&logo=googlesheets&logoColor=white
[sheet-url]: https://docs.google.com/spreadsheets/d/1_GoC4nftv4dHFK81nPr5u4uoJZiPqg-cL3AyAihEmGE

[ESP32]: https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white
[esp32-url]: https://www.espressif.com/en/products/socs/esp32
[STM32]: https://img.shields.io/badge/STM32-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white
[stm32-url]: https://www.st.com/en/microcontrollers-microprocessors/stm32f103c8.html
[Arduino]: https://img.shields.io/badge/Arduino-00878F?style=for-the-badge&logo=arduino&logoColor=white
[arduino-url]: https://www.arduino.cc/
[C]: https://img.shields.io/badge/C%2FC%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white
[c-url]: https://en.cppreference.com/
[EasyEDA]: https://img.shields.io/badge/EasyEDA-1765F0?style=for-the-badge
[easyeda-home]: https://easyeda.com/
[Python]: https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=white
[python-url]: https://www.python.org/
