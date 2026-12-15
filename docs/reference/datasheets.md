# Datasheet notes

Only the parts of each datasheet that matter for this cube are summarised here, together with how the design uses them.

## Files covered

| File | Part |
|---|---|
| [MBI5026 Datenblatt - Datasheet.pdf](../../Materials/MBI5026%20Datenblatt%20-%20Datasheet.pdf) | Macroblock MBI5026, 16-bit constant-current LED sink driver ("Datenblatt" is German for datasheet; distributor copy, rev. VA.03, July 2012) |
| [infineon-irf9z24n-datasheet-en.pdf](../../Materials/infineon-irf9z24n-datasheet-en.pdf) | International Rectifier / Infineon IRF9Z24NPbF, P-channel power MOSFET |
| [sn74ls07.pdf](../../Materials/sn74ls07.pdf) | Texas Instruments SN74LS07, hex buffer with open-collector high-voltage outputs (SDLS021D, rev. April 2016) |

---

## 1. MBI5026 (U2, U3, U4) - column drivers

What it is: a 16-bit shift register + 16-bit latch + 16 constant-current sink outputs. Data enters at SDI on each CLK rising
edge, comes out at SDO (to chain the next chip), is copied to the outputs while LE is HIGH, and the outputs only conduct when
OE# is LOW.

| Spec | Value | Used in this design |
|---|---|---|
| Supply VDD | 4.5 - 5.5 V (abs. max 7 V) | +5V rail |
| Output current range | 5 - 90 mA per output | 15.75 mA |
| Output voltage (VDS) | max 17 V | about 5 V - LED VF |
| Current setting formula | **I_OUT = (V_R-EXT / R_ext) x 15**, V_R-EXT = 1.26 V (e.g. 360 Ohm -> 52.5 mA, 720 Ohm -> 26.25 mA) | R_ext = 1.2 kOhm -> **15.75 mA** |
| Current accuracy | between channels < +-3 %, between chips < +-6 % (10-60 mA) | |
| Input HIGH (VIH) | >= 0.8 x VDD = **4.0 V** at 5 V | Why the SN74LS07 level shifter is needed (MCUs output 3.3 V) |
| Input LOW (VIL) | <= 0.3 x VDD = 1.5 V | |
| Clock frequency | max **25 MHz** (cascade) | Firmware uses 4 MHz SPI |
| CLK / LE pulse width | >= 20 ns | |
| OE# pulse width | >= **200 ns** | Minimum on-time if you dim with OE# PWM |
| SDI setup / hold | 5 ns / 10 ns | |
| LE setup / hold | 5 ns / 5 ns | |
| Max CLK rise / fall time | 500 ns | The 2.4 k pull-up edges are well within this |
| Propagation CLK/LE -> OUT | 50 ns typ, 100 ns max; OE# -> OUT 20 ns typ | |
| Power dissipation, GF (SSOP-24) package | 1.91 W at 25 C, Rth(j-a) 52.38 C/W | see below |
| Package suffixes | GN = DIP-24, GF/GD = SSOP/SOP-24, others | 2025-11-02 draft used GN; final uses **GF** |

Pin use here: 1 GND, 2 SDI, 3 CLK, 4 LE, 5-20 OUT0#-OUT15#, 21 OE#, 22 SDO, 23 R-EXT, 24 VDD.

Power check: worst case all 16 outputs on, 15.75 mA each, VDS about 5 V - 2.1 V (yellow LED) - 0.1 V (MOSFET) = 2.8 V:
16 x 0.01575 x 2.8 = 0.7 W while that layer is on, and only 1/6 of the time on average. Well under 1.91 W.

To change brightness for the whole cube: R_ext = 1.26 x 15 / I_target. For example 10 mA -> 1.9 kOhm, 20 mA -> 945 Ohm.
Remember the layer MOSFET and the supply must carry up to 36 x I_target.

---

## 2. IRF9Z24NPbF (Q1-Q6) - layer switches

P-channel MOSFET in TO-220. Pins (looking at the front, legs down): **1 Gate, 2 Drain, 3 Source**, tab = Drain.

| Spec | Value | Used in this design |
|---|---|---|
| V_DSS | -55 V | Only 5 V here |
| I_D continuous | -12 A at 25 C (case), -8.5 A at 100 C | Max about 0.57 A per layer |
| R_DS(on) | max **0.175 Ohm** at V_GS = -10 V, I_D = -7.2 A | Driven at V_GS = -5 V, so R_DS(on) is higher (roughly 0.3-0.5 Ohm, estimate). At 0.57 A that is under 0.3 V drop |
| V_GS(th) | **-2.0 V to -4.0 V** | ON: gate pulled to 0 V by the MCU, V_GS = -5 V. OFF: gate at 3.3 V (V_GS = -1.7 V) or 5 V via the 7.5 k pull-up (V_GS = 0 V) |
| V_GS max | +-20 V | |
| Total gate charge Q_g | 19 nC max | 180 Ohm gate resistor: switching time in the microsecond range, fine for a layer refresh of a few kHz |
| Input capacitance C_iss | 350 pF typ | |
| P_D | 45 W (with heatsink at 25 C case); R_thJA 62 C/W free air | At 0.57 A x 0.5 Ohm = 0.16 W, no heatsink needed |

Why a P-channel MOSFET? The layers are the common **anodes**, so the switch must sit between +5 V and the layer (high side).
A P-channel MOSFET turns on when its gate is pulled **below** its source, so a logic 0 from the MCU turns the layer on.

Margin warning: with only a 3.3 V logic HIGH, V_GS = -1.7 V is close to the -2.0 V minimum threshold. The MOSFET is off at
room temperature, but a part near the minimum threshold could leak slightly and give faint ghosting on an "off" layer. If
you see that, drive the gates through an open-collector buffer (like a spare SN74LS07 channel) so that HIGH = 5 V.

---

## 3. SN74LS07 (U5) - 3.3 V to 5 V level shifter

Six non-inverting buffers with **open-collector** outputs: an output can only pull LOW; a pull-up resistor makes the HIGH
level, and that HIGH can be up to 30 V, independent of VCC.

| Spec | Value | Used in this design |
|---|---|---|
| VCC | 4.75 - 5.25 V (abs. max 7 V) | +5V |
| Output voltage (off state) | up to **30 V** | Pulled up to 5 V |
| Output sink current IOL | up to **40 mA** | (5 V / 2.4 kOhm) = 2.1 mA |
| VOL | <= 0.4 V at 16 mA, <= 0.7 V at 40 mA | Well under MBI5026 VIL (1.5 V) |
| VIH / VIL (inputs) | **2.0 V** / 0.8 V | 3.3 V MCU HIGH is a valid HIGH |
| Input current | IIL -0.2 mA, IIH 20 uA | Easy load for ESP32 / STM32 pins |
| Supply current | ICCH 14 mA, ICCL 45 mA max | |
| Propagation delay A -> Y | tPLH 6 / 10 ns, tPHL 19 / 30 ns (typ / max, RL = 110 Ohm, CL = 15 pF) | With a 2.4 k pull-up the real rising edge is set by the RC of pull-up and wiring, not by the chip |
| Unused inputs | must be tied to VCC or GND | 4A and 5A are left open in the schematic |

How it is used: channels 1, 2, 3, 6 carry LATCH, SCK, MOSI, OE from the MCU to MBI_LATCH, MBI_SCK, MBI_MOSI, MBI_OE.
Each output has 2 x 1.2 kOhm in series (2.4 kOhm) to +5V. The buffer is not inverting, so software does not change.

Speed estimate: 2.4 kOhm x about 30-50 pF (three MBI5026 inputs plus traces) gives a 10-90 % rise time of roughly
160-260 ns (an estimate; the real capacitance was not measured). That is below the MBI5026's 500 ns limit, but at the
firmware's 4 MHz SPI the clock is HIGH for only 125 ns, so the edges are marginal. It works on the built board, but this is
the reason SPI cannot be pushed close to the MBI5026's 25 MHz with this circuit. A lower pull-up (for example a single
1.2 kOhm) gives faster edges.
