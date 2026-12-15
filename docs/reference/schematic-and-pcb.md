# Schematic and PCB reference

This page describes the electronics of the 6x6x6 LED cube at net level: what each pin connects to, how the
signals move from the microcontroller to the LEDs, what changed between design revisions, and how the PCB is laid out.

## Files covered

| File | Translation / meaning |
|---|---|
| [Schematic_LED-Cube-6x6x6-V1_2025-11-02.png](../../Materials/Schematic_LED-Cube-6x6x6-V1_2025-11-02.png) | First schematic draft (ESP32 + shift registers only) |
| [Schematic_LED-Cube-6x6x6-V1_2025-11-17.png](../../Materials/Schematic_LED-Cube-6x6x6-V1_2025-11-17.png) | Schematic used for the PCB order (adds STM32, MOSFETs, layer connector) |
| [Schematic_LED-Cube-6x6x6-V1_2025-11-17.pdf](../../Materials/Schematic_LED-Cube-6x6x6-V1_2025-11-17.pdf) | Same schematic, vector PDF |
| [Schematic_LED-Cube-6x6x6-V1_2026-01-25.png](../../Materials/Schematic_LED-Cube-6x6x6-V1_2026-01-25.png) | Latest schematic (I2C link ESP32 to STM32, STM32 detect, more decoupling) |
| [Schematic change 2026-01-25.png](../../Materials/Schematic%20change%202026-01-25.png) | Zoomed screenshot of the parts changed on 2026-01-25 |
| [PCB_LED-Cube-6x6x6-V1_2025-11-17.png](../../Materials/PCB_LED-Cube-6x6x6-V1_2025-11-17.png) | PCB layout, 2025-11-17 revision |
| [PCB_LED-Cube-6x6x6-V1_2025-11-17.pdf](../../Materials/PCB_LED-Cube-6x6x6-V1_2025-11-17.pdf) | Same PCB layout, vector PDF |
| [PCB_LED-Cube-6x6x6-V1_2026-01-25.png](../../Materials/PCB_LED-Cube-6x6x6-V1_2026-01-25.png) | PCB layout, 2026-01-25 revision |
| [PCB change 2026-01-25.png](../../Materials/PCB%20change%202026-01-25.png) | Zoomed EasyEDA screenshot of the PCB area changed on 2026-01-25 |

All drawings were made in EasyEDA. Title block: "Nhóm 5 - L13" (Group 5, class L13), company "Lop NMvKT HK251"
(class "Introduction to Engineering", semester 251), REV 1.0, sheet 1/1. The title-block date stays 2025-10-13 in every
revision (it is the creation date, not the revision date; the revision date is in the file name).

---

## 1. Big picture

The cube has 216 LEDs arranged as **36 vertical columns x 6 horizontal layers**.

- Every LED in one **layer** shares its **anode** (common-anode layer). A layer is switched to +5 V by one
  P-channel MOSFET (IRF9Z24N). Only one layer is on at a time.
- Every LED in one **column** shares its **cathode**. The 36 column cathodes go to the outputs of three
  MBI5026 constant-current sink drivers (16 outputs each, 48 outputs total, 36 used).
- The microcontroller shows the cube **one layer at a time** (multiplexing): it shifts 48 bits into the
  MBI5026 chain, switches on one layer MOSFET, waits, then moves to the next layer. Done fast enough, your eye sees a
  full 3D picture.

Two microcontroller boards can sit on the PCB: an **ESP32-DevKitC** (Bluetooth, used for the Dabble phone gamepad) and an
**LCKFB-DKX-STM32F103C8T6** core board. Both are wired to the same SPI and layer-select nets. From the 2026-01-25
revision the ESP32 detects whether the STM32 is plugged in; if it is, the ESP32 stops driving the cube and only relays
Bluetooth input to the STM32 over I2C.

```mermaid
flowchart LR
    PSU["External 5 V bench supply<br/>(+5V / GND terminals)"] --> V5["+5V rail<br/>4700 uF x2 bulk"]
    V5 --> ESP["ESP32-DevKitC (U1)<br/>own 3.3 V regulator"]
    V5 --> STM["STM32F103C8T6 core board (U17)<br/>own 3.3 V regulator"]
    ESP -- "MOSI, SCK, SS/LATCH, OE (3.3 V)" --> LS07["SN74LS07 (U5)<br/>open-collector buffer<br/>+ 2.4 k pull-ups to 5 V"]
    STM -- "same nets" --> LS07
    LS07 -- "MBI_MOSI, MBI_SCK, MBI_LATCH, MBI_OE (5 V)" --> MBI["3x MBI5026 (U2 -> U3 -> U4)<br/>48-bit daisy chain<br/>R-EXT 1.2 k = 15.75 mA"]
    MBI -- "36 cathode columns OUTXxYy" --> CUBE["6x6x6 LED cube"]
    ESP -- "FET0..FET5" --> GATE["6x IRF9Z24N P-MOSFET<br/>180 R gate + 7.5 k pull-up"]
    STM -- "FET0..FET5" --> GATE
    GATE -- "INZ0..INZ5 (layer anodes)" --> J["U16 6-pin XH connector"] --> CUBE
    ESP <-- "I2C SDA/SCL (2026-01-25)" --> STM
    STM -- "+3.3VSTM -> ESP IO4 (detect)" --> ESP
```

---

## 2. Netlist, block by block (2026-01-25 revision unless noted)

### 2.1 Power

| Net | Source | Loads |
|---|---|---|
| +5V | External 5 V supply on the "+5V Terminal" (3-pad header on the PCB silkscreen). The photos show a bench supply set to 5.0 V (about 0.14 A drawn while running). | ESP32 pin 19 (5V), STM32 board pin 18 (+5V), SN74LS07 VCC, all three MBI5026 VDD, layer MOSFET sources, all pull-up resistors |
| GND | "GND Terminal" | Everything |
| +3.3VESP | ESP32 board's own 3.3 V regulator output (ESP32 pin 1, 3V3) | Only the I2C pull-ups R18/R19 (added 2026-01-25) |
| +3.3VSTM | STM32 board's own 3.3 V output (board pins 20 "+3.3V", 38 "+3.3V", 21 "VBAT" tied together) | ESP32 IO4 (detect line), two 100 nF caps |

There is **no voltage regulator on the main PCB**. Both MCU boards make their own 3.3 V from the 5 V pin.

Decoupling / bulk capacitors:

| Ref | Value | Where | Revision |
|---|---|---|---|
| U12, U13, U14 | 100 nF | VDD to GND of MBI5026 U2, U3, U4 | 2025-11-17 |
| U15 | 100 nF | VCC to GND of SN74LS07 | 2025-11-17 |
| C1, C2 | 4700 uF electrolytic | +5V to GND, bulk reservoir | 2025-11-17 (not in the BOM) |
| U18, U19, U20 | 100 nF | +5V to GND, next to the +5V terminal | 2026-01-25 |
| (U21, U22 on PCB) | 100 nF x2 | STM32 +3.3V to GND | 2026-01-25 |

Note: EasyEDA gave several passive parts a "U" designator (U6-U15, U18-U22). They are still plain resistors and capacitors.

### 2.2 ESP32-DevKitC (U1), mounted in two 1x20 female headers (P1, P2)

| ESP32 pin (no.) | Net | Goes to |
|---|---|---|
| IO23 (21) | MOSI | SN74LS07 3A (pin 5) |
| IO19 (27) | MISOESP | not connected anywhere else (MBI5026 has no data to read back) |
| IO18 (28) | SCK | SN74LS07 2A (pin 3) |
| IO5 (29) | SS/LATCH | SN74LS07 1A (pin 1) |
| IO17 (30) | OE | SN74LS07 6A (pin 13) |
| IO13 (15) | FET0 | Q1 gate network (layer 0) |
| IO27 (11) | FET1 | Q2 (layer 1) |
| IO26 (10) | FET2 | Q3 (layer 2) |
| IO25 (9) | FET3 | Q4 (layer 3) |
| IO33 (8) | FET4 | Q5 (layer 4) |
| IO32 (7) | FET5 | Q6 (layer 5) |
| IO22 (23) | SCL | STM32 PB8, pull-up R18 7.5 k to +3.3VESP (2026-01-25) |
| IO21 (25) | SDA | STM32 PB9, pull-up R19 7.5 k to +3.3VESP (2026-01-25) |
| IO4 (32) | +3.3VSTM | STM32 3.3 V output (2026-01-25). Schematic note: "IO4 has input pull down, this is to check if the STM32 is plugged into the board to switch ESP32 into Bluetooth-only mode and let STM32 drive the Cube" |
| 5V (19) | +5V | |
| 3V3 (1) | +3.3VESP | (2026-01-25 only) |
| GND (14, 20, 26) | GND | |

These pins match the firmware: `MOSI 23, MISO 19, SCK 18, LATCH 5, OE 17, FET0..5 = 13, 27, 26, 25, 33, 32, SDA 21, SCL 22, STM32CheckPin 4` (ESP32 VSPI pins).

### 2.3 STM32F103C8T6 core board (U17, LCKFB-DKX), mounted in two 1x20 female headers (P11, P12)

| Board pin | MCU pin | Net (2025-11-17) | Net (2026-01-25) |
|---|---|---|---|
| 9 | PA12 | OE | OE |
| 10 | PA15 | SS/LATCH | SS/LATCH |
| 11 | PB3 | SCK (SPI1 remapped) | SCK |
| 12 | PB4 | MISOSTM (unused) | MISOSTM (unused) |
| 13 | PB5 | MOSI (SPI1 remapped) | MOSI |
| 16 | PB8 | - | SCL (I2C1) |
| 17 | PB9 | - | SDA (I2C1) |
| 25 / 26 | PA0 / PA1 | FET0 / FET1 | - / FET0 |
| 27 | PA2 | FET2 | FET1 |
| 28 | PA3 | FET3 | FET2 |
| 29 | PA4 | FET4 | FET3 |
| 30 | PA5 | FET5 | FET4 |
| 31 | PA6 | - | FET5 |
| 18 | +5V | +5V | +5V |
| 19, 39, 40 | GND | GND | GND |
| 20, 38, 21 | +3.3V, +3.3V, VBAT | not used | +3.3VSTM (+ 2x 100 nF) |

The 2026-01-25 pin set (FET0..FET5 = PA1..PA6, LATCH = PA15, SCK = PB3, MOSI = PB5, OE = PA12, I2C1 on PB8/PB9) matches
`STM32F103C8T6/LED Cube STM32F103C8T6.ioc`.

### 2.4 Level shifter: SN74LS07 (U5), in a pair of 1x7 female headers (P3, P4)

The MBI5026 needs a logic HIGH of at least 0.8 x VDD = **4.0 V**, but both MCUs output 3.3 V. The SN74LS07 fixes this:
its inputs accept 3.3 V as HIGH (VIH = 2 V), and its open-collector outputs are pulled up to 5 V.

| SN74LS07 pin | Input net | Output pin | Output net | Pull-up to +5V |
|---|---|---|---|---|
| 1A (1) / 1Y (2) | SS/LATCH | 1Y | MBI_LATCH | R9 + R8 (1.2 k + 1.2 k = 2.4 k) |
| 2A (3) / 2Y (4) | SCK | 2Y | MBI_SCK | R7 + R6 (2.4 k) |
| 3A (5) / 3Y (6) | MOSI | 3Y | MBI_MOSI | R5 + R4 (2.4 k) |
| 6A (13) / 6Y (12) | OE | 6Y | MBI_OE | R11 + R10 (2.4 k) |
| 4A, 5A (9, 11) | unconnected | 4Y, 5Y | unconnected | - |
| VCC (14) | +5V, 100 nF (U15) to GND | | | |
| GND (7) | GND | | | |

Each pull-up is two 1.2 kOhm resistors **in series** (2.4 kOhm). The buffer is non-inverting, so the logic level seen by
the MBI5026 equals the MCU's logic level. Tip: datasheet says unused inputs (4A, 5A) should be tied to VCC or GND.

### 2.5 Column drivers: 3x MBI5026GF (U2, U3, U4), each on an SSOP-24 adapter in two 1x14 female headers

Common connections for all three:

| MBI5026 pin | Net |
|---|---|
| 1 GND | GND |
| 3 CLK | MBI_SCK |
| 4 LE | MBI_LATCH |
| 21 OE# (active LOW) | MBI_OE |
| 23 R-EXT | R1 / R2 / R3 = 1.2 kOhm to GND (one per chip) |
| 24 VDD | +5V, 100 nF (U12 / U13 / U14) to GND |

Daisy chain: `MBI_MOSI -> U2.SDI ; U2.SDO -> U3.SDI ; U3.SDO -> U4.SDI ; U4.SDO = unconnected`.

Output current per LED: I_OUT = (1.26 V / R_EXT) x 15 = (1.26 / 1200) x 15 = **15.75 mA** (peak, while that layer is on).

Column map. Column net `OUTXxYy` is the column at coordinate (x, y). Column index = 6*y + x = position in the 48-bit chain:

| Chip | OUT0 | OUT1 | OUT2 | OUT3 | OUT4 | OUT5 | OUT6 | OUT7 | OUT8 | OUT9 | OUT10 | OUT11 | OUT12 | OUT13 | OUT14 | OUT15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| U2 (first, bits 0-15) | X0Y0 | X1Y0 | X2Y0 | X3Y0 | X4Y0 | X5Y0 | X0Y1 | X1Y1 | X2Y1 | X3Y1 | X4Y1 | X5Y1 | X0Y2 | X1Y2 | X2Y2 | X3Y2 |
| U3 (bits 16-31) | X4Y2 | X5Y2 | X0Y3 | X1Y3 | X2Y3 | X3Y3 | X4Y3 | X5Y3 | X0Y4 | X1Y4 | X2Y4 | X3Y4 | X4Y4 | X5Y4 | X0Y5 | X1Y5 |
| U4 (bits 32-47) | X2Y5 | X3Y5 | X4Y5 | X5Y5 | nc | nc | nc | nc | nc | nc | nc | nc | nc | nc | nc | nc |

Because the first bit shifted in ends up furthest down the chain (U4 OUT15), the firmware builds the 48-bit pattern
in coordinate order, **reverses** it, splits it into 6 bytes and sends them MSB-first (see the LED operation flowchart in
[mechanical-and-diagrams.md](mechanical-and-diagrams.md)).

### 2.6 Layer switches: 6x IRF9Z24N P-MOSFET (Q1-Q6)

Every layer uses the same circuit (high-side P-channel switch):

```
            +5V
             |
        +----+----+
        |         |
      7.5k        S
      (pull-up)   |
FETn ---180R--+---G   IRF9Z24N
                  |
                  D ---> INZn (layer n anodes) ---> U16 pin n+1
```

| Layer | MCU net | Series R (gate) | Pull-up (gate to +5V) | MOSFET | Drain net | U16 pin |
|---|---|---|---|---|---|---|
| 0 | FET0 | U6 180 Ohm | R12 7.5 k | Q1 | INZ0 | 1 |
| 1 | FET1 | U9 180 Ohm | R15 7.5 k | Q2 | INZ1 | 2 |
| 2 | FET2 | U10 180 Ohm | R16 7.5 k | Q3 | INZ2 | 3 |
| 3 | FET3 | U7 180 Ohm | R13 7.5 k | Q4 | INZ3 | 4 |
| 4 | FET4 | U8 180 Ohm | R14 7.5 k | Q5 | INZ4 | 5 |
| 5 | FET5 | U11 180 Ohm | R17 7.5 k | Q6 | INZ5 | 6 |

- FETn **LOW** (0 V) -> V_GS ~ -5 V -> MOSFET on -> layer n gets +5 V. The firmware writes `0` to turn a layer on and `1`
  to turn it off.
- FETn HIGH (3.3 V) -> V_GS ~ -1.7 V, just under the -2.0 V minimum threshold -> MOSFET off.
- When no MCU drives the pin (reset, boot, MCU missing), the 7.5 k pull-up holds the gate at 5 V -> all layers off.
- The 180 Ohm resistor limits the current that charges the gate capacitance.

The 6 layer wires leave the PCB through **U16, HDGC2501WV-6P** (JST-XH style, 2.54 mm, 6 pins). U16 pin 1 = INZ0 ... pin 6 = INZ5.
Note: the SN74LS07 is **not** used for the MOSFETs; it only buffers the MBI5026 signals.

### 2.7 Things that are NOT on the board

- No on-board buttons or joystick. Game input comes from the **Dabble** phone app over ESP32 Bluetooth.
- No USB connector or regulator of its own: programming is done through the USB port of the ESP32 / STM32 board.
- No connection on MISO (MISOESP, MISOSTM labels end on nothing).

---

## 3. Revision history

### 2025-11-02 (first draft)
- Only the **ESP32-DevKitC** (U1) + **SN74LS07** (U5) + **3x MBI5026GN** (DIP-24 variant) + R1-R11 (1.2 k).
- MBI5026 outputs are only named `netPort1`..`netPort36` (no coordinate names yet); U4 OUT4-OUT15 unused.
- SN74LS07 mapping: 1A MOSI -> 1Y MBI_MOSI, 2A SCK -> 2Y MBI_SCK, 3A SS/LATCH -> 3Y MBI_LATCH, 4A OE -> 4Y MBI_OE.
- SN74LS07 VCC (pin 14) and GND (pin 7) are drawn **unconnected** (draft error).
- ESP32 MISO label is `MISO`. No decoupling capacitors, no layer MOSFETs, no layer connector, no STM32.
- Drawn by "khgallgaming".

### 2025-11-17 (PCB version, matches the BOM)
- MBI5026 changed to **MBI5026GF** (SSOP-24) on adapter boards in 1x14 headers.
- Column nets renamed to coordinates `OUTXxYy`.
- SN74LS07 re-mapped: 1A SS/LATCH, 2A SCK, 3A MOSI, 6A OE (4A/5A unused), VCC and GND connected, 100 nF U15 added.
- Pull-ups redrawn vertically (still two 1.2 k in series per line).
- Added **STM32F103C8T6** core board (U17): OE PA12, LATCH PA15, SCK PB3, MISO PB4, MOSI PB5, FET0..FET5 = PA0..PA5.
- Added the **6 P-MOSFET layer drivers** (Q1-Q6 IRF9Z24N, 180 Ohm, 7.5 k) and **U16** 6-pin layer connector.
- ESP32 got FET0..FET5 (IO13, 27, 26, 25, 33, 32); MISO renamed `MISOESP`.
- Added 100 nF on each MBI5026 (U12-U14) and **C1, C2 4700 uF** bulk caps (C1/C2 are drawn but missing from the BOM CSV).

### 2026-01-25 (latest)
- **I2C link ESP32 <-> STM32**: ESP32 IO22 (SCL) / IO21 (SDA) to STM32 PB8 / PB9, pull-ups R18, R19 = 7.5 k to +3.3VESP.
- **STM32 detect**: STM32 3.3 V (+3.3VSTM) wired to ESP32 IO4 (input pull-down). If high, ESP32 = Bluetooth-only and
  STM32 drives the cube.
- STM32 layer pins moved from **PA0..PA5 to PA1..PA6** (FET0 = PA1 ... FET5 = PA6).
- STM32 +3.3V / VBAT pins tied to +3.3VSTM with 2x 100 nF to GND.
- Added U18, U19, U20 100 nF on the +5V rail next to C1/C2.
- PCB: R18/R19 placed between the ESP32 header rows; U18-U20 next to the +5V terminal; U21/U22 next to the STM32 header;
  traces rerouted for the new STM32 pins and I2C.

---

## 4. PCB layout notes

- **Size**: the 2025-11-17 PCB PDF is exported at 1:1 and the board outline measures about **200 x 150 mm**
  (EasyEDA screenshot "PCB change 2026-01-25" shows a 144.78 mm dimension along the left edge; see the assumptions at the end).
- **Layers**: 2-layer board. Red = TopLayer copper, blue = BottomLayer copper, yellow = top silkscreen, magenta = board
  outline. Green lines are on the BottomSilk layer and cyan lines are long unrouted links; on the built board (photos) these
  are made with insulated jumper wires.
- **Placement** (top view, as in the PNG):
  - Top-left: 6 MOSFETs in two rows of three (Q2 Q4 Q6 / Q1 Q3 Q5), their 180 Ohm and 7.5 k resistors between the rows,
    and the 6-pin **layer connector U16** to their right.
  - Left edge: "+5V Terminal" and "GND Terminal" (3-pad headers), C2 4700 uF next to +5V.
  - Left middle: ESP32 footprint (headers P1/P2, horizontal).
  - Bottom-left: STM32 core board (headers P11/P12, vertical) with C1 4700 uF to its right.
  - Centre: SN74LS07 adapter (P3/P4) with U15.
  - Bottom row: the three MBI5026 adapters, left to right **U4 (P9/P10), U3 (P7/P8), U2 (P5/P6)**, each with its R-EXT
    (R3, R2, R1) and 100 nF cap below it. Pull-up pairs R4/R5 (right edge), R6-R9 (centre), R10/R11 (near U4).
  - Right two-thirds: the **6 x 6 grid of column pads** where the cube's 36 cathode legs are soldered. Pitch is
    **20.3 mm** in both directions (measured from the 1:1 PDF), which matches the LED jig.
- Through-hole parts everywhere except the MBI5026 and SN74LS07, which are SMD chips soldered to plug-in adapter boards.

---

## 5. Design notes for beginners

1. **Why multiplex?** 216 LEDs would need 216 wires. With 36 columns + 6 layers you need 42, and only 1/6 of the LEDs are
   lit at any instant. Each LED is on 1/6 of the time, so the average current per LED is about 15.75 / 6 = 2.6 mA.
2. **Worst-case current**: one layer with all 36 LEDs on = 36 x 15.75 mA = **0.57 A** through one MOSFET and the 5 V supply.
   Use a supply that can give at least 1 A. The 4700 uF capacitors smooth the current steps when layers switch.
3. **Constant-current sinks**: the MBI5026 regulates the LED current itself, so the LEDs need **no series resistors**. Change
   brightness for all LEDs by changing R-EXT (lower R = more current, max 90 mA), or dim in software with OE# PWM.
4. **Level shifting is required**: MBI5026 inputs need >= 4.0 V for HIGH at 5 V supply. Do not wire 3.3 V MCU pins to them
   directly; that is what the SN74LS07 + pull-ups are for.
5. **Pull-up speed limit**: 2.4 k pull-ups make slow rising edges. The firmware's 4 MHz SPI works on the built board, but if
   you raise the clock and see garbage, lower the pull-up value or reduce the SPI speed.
6. **Active-LOW signals**: FETn = 0 turns a layer on; MBI OE# = 0 enables the outputs. Before switching layers, blank
   (OE = 1, all FETs = 1), latch new data, then turn on the next FET. This avoids "ghosting" (the previous layer's
   data flashing on the next layer).
7. **Only one controller at a time drives the bus.** ESP32 and STM32 share MOSI/SCK/LATCH/OE/FET nets. In the 2026-01-25
   design the ESP32 checks IO4 and releases the bus if the STM32 is present. In the 2025-11-17 design there is no such
   check, so do not run both drivers at once.
8. **Power the MCU boards from one source.** The +5V rail feeds the 5V pins of both MCU boards. Plugging a USB cable into a
   board while the bench supply is on connects USB 5 V and the bench 5 V together; to be safe, flash with the bench supply
   off or with a USB cable whose 5 V line is not connected.
9. **3.3 V pins near a 5 V pull-up**: the gate pull-ups go to 5 V, and the FET pins are 3.3 V pins (ESP32 GPIOs and STM32
   PA1-PA6 are not 5 V tolerant). The 7.5 k / 180 Ohm network keeps the injected current small (about 0.2 mA), so it works,
   but do not reduce the 7.5 k value.
10. **Polarity**: the hand-drawn concept figures (Cube-structure-0x) show common-**cathode** layers. This PCB uses common-**anode**
   layers (P-MOSFET to +5 V) and cathode columns (MBI5026 sinks). Build the cube with the anodes of each layer soldered together.
