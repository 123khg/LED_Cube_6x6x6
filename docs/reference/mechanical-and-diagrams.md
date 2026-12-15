# Mechanical structure, figures and flowcharts

This page explains the cube concept drawings, the coordinate system, the LED soldering jig, the photos, and the three
flowcharts (LED refresh, game, snake algorithm).

## Files covered

| File | Translation / meaning |
|---|---|
| [Cube-structure-01.png](../../Materials/Cube-structure-01.png) | Concept: one LED circuit |
| [Cube-structure-02.png](../../Materials/Cube-structure-02.png) | Concept: LED with a switch |
| [Cube-structure-03.png](../../Materials/Cube-structure-03.png) | Concept: one 3x3 layer |
| [Cube-structure-06.png](../../Materials/Cube-structure-06.png) | Concept: 3x3x3 cube wiring (columns + layers) |
| [Cube-structure-07.png](../../Materials/Cube-structure-07.png) | Concept: lighting one LED |
| [Cube-structure-08.png](../../Materials/Cube-structure-08.png) | Concept: why you cannot light two arbitrary LEDs at once (ghosting) |
| [Cube-structure-09.png](../../Materials/Cube-structure-09.png) | Concept: switches replaced by a microcontroller and driver |
| [Hệ trục tọa độ.png](../../Materials/H%E1%BB%87%20tr%E1%BB%A5c%20t%E1%BB%8Da%20%C4%91%E1%BB%99.png) | "Coordinate axis system" |
| [khung-cố-định-led.pdf](../../Materials/khung-c%E1%BB%91-%C4%91%E1%BB%8Bnh-led.pdf) | "LED fixing frame" (soldering jig drawing) |
| [Quy trình vận hành khối LED.png](../../Materials/Quy%20tr%C3%ACnh%20v%E1%BA%ADn%20h%C3%A0nh%20kh%E1%BB%91i%20LED.png) | "LED cube operating procedure" (refresh flowchart) |
| [Quy trình vận hành game.png](../../Materials/Quy%20tr%C3%ACnh%20v%E1%BA%ADn%20h%C3%A0nh%20game.png) | "Game operating procedure" |
| [Thuật toán điều khiển con rắn.png](../../Materials/Thu%E1%BA%ADt%20to%C3%A1n%20%C4%91i%E1%BB%81u%20khi%E1%BB%83n%20con%20r%E1%BA%AFn.png) | "Snake control algorithm" |
| [Chú thích LED Cube.png](../../Materials/Ch%C3%BA%20th%C3%ADch%20LED%20Cube.png) | "LED cube annotation" (labelled photo) |
| [ảnh bìa.jpg](../../Materials/%E1%BA%A3nh%20b%C3%ACa.jpg) | "Cover photo" |
| [ảnh mô tả LED Cube.jpg](../../Materials/%E1%BA%A3nh%20m%C3%B4%20t%E1%BA%A3%20LED%20Cube.jpg) | "LED cube description photo" |
| [01_logobachkhoasang.png](../../Materials/01_logobachkhoasang.png) | "Bach Khoa logo (light version)" |

`ảnh bìa đã làm mờ.jpg` ("blurred cover photo") is a blurred copy of the cover photo, used as a report background; it is
not described separately. Cube-structure-04 and -05 do not exist in the folder.

---

## 1. Cube structure figures (concept drawings)

These are hand-drawn teaching sketches of a small **3x3x3** cube. They explain the idea; the real cube is 6x6x6 and
uses the **opposite polarity** (see the note at the end of this section).

| Figure | What it shows |
|---|---|
| Cube-structure-01 | Simplest circuit: 5 V battery -> resistor -> LED -> back to battery. |
| Cube-structure-02 | Same circuit with a switch. Switch open: LED off. Switch closed: LED on. |
| Cube-structure-03 | One 3x3 layer. The 9 LEDs share one wire on one side (blue, back to the battery) and each LED's other leg has its own resistor and switch. Closing switch n lights LED n. |
| Cube-structure-06 | Full 3x3x3 cube. Each **vertical column** (3 LEDs stacked) shares one leg wire that goes down through a resistor and a switch (9 column switches). Each **horizontal layer** (9 LEDs) shares the other leg wire (blue) with its own switch (3 layer switches). 9 + 3 = 12 switches control 27 LEDs. |
| Cube-structure-07 | Lighting one LED: close one column switch and one layer switch. Red highlight = current path, yellow = the only LED that lights (the LED at that column/layer crossing). |
| Cube-structure-08 | The ghosting problem: trying to light two LEDs in different columns *and* different layers at once also lights the two other crossing LEDs (4 yellow LEDs instead of 2). This is why the cube is driven **one layer at a time** (multiplexing). |
| Cube-structure-09 | The switches replaced by electronics: an ATmega8 drives the 9 columns through resistors and a ULN2003 switches the 3 layers. This is a generic example; this project uses 3x MBI5026 for columns and 6x IRF9Z24N for layers instead. |

**Polarity note.** In the sketches the layers are drawn as common-cathode (layer wire to battery negative). On this
project's PCB each layer is the common **anode** (switched to +5 V by a P-MOSFET) and each column is a common **cathode**
(sunk by an MBI5026 output). When building, solder all **anodes** of one layer together and all **cathodes** of one
column together.

**Spacing.** LED-to-LED pitch is 20.3 mm in both horizontal directions (from the jig drawing and PCB column grid).
The vertical layer spacing is not given in any file; from the photos it is about the same as the horizontal pitch.

---

## 2. Coordinate system (Hệ trục tọa độ.png)

The photo of the finished cube has three arrows drawn from the **bottom corner nearest the bench supply**:

- **x** (red): along the bottom edge going away from the player, toward the back of the cube.
- **y** (green): along the front bottom edge, toward the PCB's MBI5026 row / ESP32 side.
- **z** (blue): straight up (layer number; z = 0 is the bottom layer).
- Red label "Hướng người chơi" = "player's direction": the player sits on the side of the bench power supply, looking at
  the cube along the +x direction.

Coordinates run 0..5 on each axis. Column (x, y) is net `OUTXxYy` in the schematic, layer z is net `INZz`/`FETz`.
In the firmware the cube is stored as `layer[z][y]` rows of 6 bits (x), see the refresh flowchart below.

---

## 3. LED fixing jig (khung-cố-định-led.pdf)

A drawing of a flat plate used to hold 36 LEDs upside-down while one layer is soldered.

| Dimension | Value |
|---|---|
| Plate size | 121.5 x 121.5 mm |
| Holes | 6 x 6 = 36 |
| Hole pitch | 20.3 mm in X and Y |
| Edge to first hole centre | 10 mm (both directions) |
| Hole radius | 2.525 mm (diameter 5.05 mm, a snug fit for 5 mm LEDs) |

Check: 10 + 5 x 20.3 + 10 = 121.5 mm. Make the jig from wood, acrylic or MDF; drill the holes, push the LEDs in, bend
and solder the common legs, then pop the finished layer out. Repeat 6 times.

---

## 4. Photos

### Chú thích LED Cube.png (annotation)

Photo of the working cube with numbered arrows. Interpretation of the numbers (no legend text is in the image):

| No. | Part |
|---|---|
| 1 | 6x IRF9Z24N layer MOSFETs (TO-220) |
| 2 | Power input: crocodile clips on the +5V / GND terminals |
| 3 | ESP32-DevKitC |
| 4 | SN74LS07 level-shifter module (SOIC on adapter) |
| 5 | 3x MBI5026 column-driver modules (SSOP on adapters) |
| 6 | Bench power supply showing 05.0 V and 0.14 A |
| 7 | The 6x6x6 LED cube (diffused yellow 5 mm LEDs) |

Also visible: the empty 2x20 header for the STM32 board at the bottom-left of the PCB, the 6-wire layer cable from U16
to the cube, the two 4700 uF capacitors, and white jumper wires on the PCB.

### ảnh bìa.jpg (cover) and ảnh mô tả LED Cube.jpg (description photo)

Two similar photos of the cube running next to a laptop showing the Arduino IDE (board "ESP32 Dev Module", sketch
`LED_Cube_6x6x6.ino`, code around the `SPIByteMapping` function), and the bench supply at 5.0 V / 0.14 A.

### 01_logobachkhoasang.png

Logo of Ho Chi Minh City University of Technology ("BK TP.HCM", Bach Khoa), transparent background, used on the report cover.

---

## 5. Flowcharts

Vietnamese labels are translated. "Có" = Yes, "Không" = No.

### 5.1 LED cube refresh (Quy trình vận hành khối LED.png)

1. Start.
2. Receive the 6x6 binary LED matrix and the layer index **i**.
3. Build a 48-bit string by coordinate position.
4. Reverse the order of the 48 bits.
5. Split into 6 bytes.
6. Start SPI.
7. Send the 6 bytes over SPI.
8. Turn off all FETs and turn on FET i.
9. i += 1.
10. Is i >= 6? Yes: i = 0. Then (yes or no) go back to step 2.

```mermaid
flowchart LR
    A([Start]) --> B[Receive 6x6 matrix and layer i]
    B --> C[Build 48-bit string by coordinates]
    C --> D[Reverse the 48 bits]
    D --> E[Split into 6 bytes]
    E --> F[Start SPI]
    F --> G[Send 6 bytes over SPI]
    G --> H[All FETs off, FET i on]
    H --> I[i += 1]
    I --> J{i >= 6?}
    J -- Yes --> K[i = 0] --> B
    J -- No --> B
```

### 5.2 Game flow (Quy trình vận hành game.png)

1. Start.
2. Connect the phone's Dabble app to the ESP32 over Bluetooth.
3. Press "Start" in Dabble.
4. Create the snake and its moving direction.
5. Create an apple.
6. Does the apple overlap the snake? Yes: create the apple again (step 5).
7. No: update the game.
8. Is the game over? No: update the game again (step 7).
9. Yes: launch fireworks, then wait for "Start" again (step 3).

```mermaid
flowchart LR
    A([Start]) --> B[Connect ESP32 Bluetooth to Dabble]
    B --> C[Press Start in Dabble]
    C --> D[Create snake and direction]
    D --> E[Create apple]
    E --> F{Apple on the snake?}
    F -- Yes --> E
    F -- No --> G[Update game]
    G --> H{Game over?}
    H -- No --> G
    H -- Yes --> I[Fireworks] --> C
```

### 5.3 Snake control algorithm (Thuật toán điều khiển con rắn.png)

1. Start.
2. Read the button states from Dabble.
3. Is exactly one button pressed? No: keep the current direction (go to step 6).
4. Yes: is it the opposite of the current direction? Yes: keep the current direction (step 6).
5. No: store the new direction from the button.
6. Move the snake.
7. Did the head leave the LED cube? Yes: move the head to the opposite side (wrap around).
8. Did it eat the apple? Yes: create a new apple, then go to step 10.
9. No: did the head hit the body? Yes: **game over**.
10. Update the snake body.
11. Show the LEDs, then go back to step 2.

```mermaid
flowchart TD
    A([Start]) --> B[Read button states from Dabble]
    B --> C{Exactly one button pressed?}
    C -- No --> K[Keep direction]
    C -- Yes --> D{Opposite to current direction?}
    D -- Yes --> K
    D -- No --> E[Store new direction]
    E --> M[Move snake]
    K --> M
    M --> W{Head outside the cube?}
    W -- Yes --> X[Move head to the opposite side] --> F
    W -- No --> F{Ate the apple?}
    F -- Yes --> G[Create new apple] --> U
    F -- No --> H{Head hits body?}
    H -- Yes --> Z([Game over])
    H -- No --> U[Update snake body]
    U --> L[Show LEDs] --> B
```
