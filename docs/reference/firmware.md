# Firmware reference notes

Files covered:
- [LED_Cube_6x6x6.ino](../../LED_Cube_6x6x6.ino) — ESP32 Arduino sketch (1519 lines)
- [STM32F103C8T6/](../../STM32F103C8T6) — STM32CubeIDE project (`Core/Src/main.c`, `config.c`, `game_mechanics.c`, `font.c`, `.ioc`)
- [ESP_IDF/ESP_IDF.cpp](../../ESP_IDF/ESP_IDF.cpp) — empty placeholder (0 lines)
- [pwm plotter.py](../../LED%20Cube%20PWM%20Temporal%20Distribution%20Linearization/pwm%20plotter.py) — PWM slot visualiser

## Two operating modes (auto-detected at boot)

| Mode | Who drives the LEDs | Who reads the phone | How it is chosen |
|---|---|---|---|
| **Drive mode** (ESP32 only) | ESP32 (VSPI + 6 GPIO) | ESP32 (Dabble Bluetooth) | GPIO4 (`STM32CheckPin`, input pull-down) stays LOW for 500 ms after boot |
| **Bluetooth-only mode** (ESP32 + STM32) | STM32 (SPI1 + 6 GPIO) | ESP32, forwards 8 bytes over I2C to STM32 | STM32 board ties 3.3 V onto GPIO4 |

Hot-swapping the STM32 in either direction makes the ESP32 call `ESP.restart()`.

## ESP32 (Arduino) toolchain

- Board package **esp32 by Espressif 2.0.14** (newer 3.x breaks DabbleESP32: `ledcAttachPin` → `ledcAttach` refactor).
- Library **DabbleESP32 1.5.1**. Bluetooth name `ESP32_Snake`. Phone app: Dabble → Gamepad.
- Serial 115200 baud.

### ESP32 pin map

| Function | GPIO | Notes |
|---|---|---|
| MOSI → MBI5026 SDI | 23 | VSPI, 4 MHz, MSB first, mode 0 |
| SCK → MBI5026 CLK | 18 | |
| LATCH → MBI5026 LE | 5 | active HIGH |
| OE → MBI5026 /OE | 17 | active LOW |
| MISO | 19 | unused |
| FET0..FET5 (layer 0..5) | 13, 27, 26, 25, 33, 32 | active LOW, direct to the P-MOSFET gates via 180 Ω (7.5 kΩ pull-ups to 5 V); the SN74LS07 only level-shifts the MBI5026 lines, see schematic-and-pcb.md |
| I2C SDA / SCL | 21 / 22 | master, STM32 at 0x2A |
| STM32 detect | 4 | input pull-down |

## STM32F103C8T6 ("Blue Pill") pin map (from `.ioc`)

| Function | Pin |
|---|---|
| SPI1 SCK / MOSI (remapped) | PB3 / PB5, prescaler 16 → 4 Mbit/s |
| LATCH / OE | PA15 / PA12 |
| FET0..FET5 | PA1..PA6 |
| I2C1 SCL / SDA (remapped) | PB8 / PB9, slave address 0x2A (HAL value 84 = 0x2A << 1) |
| SWD | PA13 / PA14 |
| SYSCLK | 64 MHz (HSI + PLL) |
| TIM2 | prescaler 72-1, free-running counter used as `micros()` |

The STM32 receives 8 bytes per I2C frame with `HAL_I2C_Slave_Sequential_Receive_IT` in `HAL_I2C_AddrCallback`; listen mode is re-armed in the complete/error callbacks. Byte order: forward, backward, left, right, up, down, start, select.

## Data model

- Every scene is a `uint8_t canvas[6][6][6]` = `[z][y][x]`, each value is **brightness in % (0–100)**.
- Canvases: `gameCanvas` (snake + food), `labelCanvas` (font / score text, `font.c`), `fireworksCanvas` (idle effects).
- Coordinate system (comment in sketch, see `Materials/Hệ trục tọa độ.png`): origin at the bottom-right corner closest to the viewer; right-hand rule, thumb = Z (layers, bottom→top), index = X (rows, near→far), middle = Y (columns, right→left).

## Rendering pipeline (`SPIControlHub`, called every loop)

1. `PWMCalc(phase, canvas[layer])` → 6×6 on/off map for this PWM phase. `onBits = duty% × 2^pwmRes / 100`; a LED is on when `(phase × onBits) mod cycles < onBits`. This spreads the ON slots evenly in time ("temporal distribution linearization") instead of one block, which removes visible flicker at low duty.
2. `SPIByteMapping` flattens the 36 bits in wiring order (y outer, x inner), pads to 48 bits (3 × MBI5026 × 16 outputs), reverses the order (first byte shifted ends in the last register) and packs into 6 bytes.
3. `SPIOutput`: all FETs off, /OE high, LATCH low → shift 6 bytes → enable this layer's FET → LATCH pulse → /OE low. (Ghost-prevention order.)
4. `pwmPhase++` each call; layer advances every `1 000 000 / (fps × 6)` µs. Default `SPIConfig = {4 MHz, MSBFIRST, MODE0, fps 60, pwmRes 8, minDuty 5 %, maxBodyDuty 50 %}`.

`pwm plotter.py` plots which of the 2^bits slots are ON for a given duty and measured shift time (7.7 µs/ms placeholder values), used to tune the linearization.

## Game & effects

- Timers (`initCounters`): Dabble poll 2 ms, snake step 600 ms, food blink 150 ms, fireworks frame 250 ms, debug print 3 s.
- Snake: `Coords snake[216]`, direction buffered (`bufferDir`) so a 180° turn is rejected; head is brightest, body fades from `maxBodyDuty` to `minDuty`. Food spawns at a random free voxel.
- Inputs (Dabble gamepad): arrows = forward/backward/left/right, Triangle/Cross = up/down (Z axis), start, select.
- Game over → score text + fireworks. Idle effects cycle: NORMAL (random fireworks), RANDOM, RAIN, FRAME, FULL, CORNER, CLEAR.
- Code authorship comments: Phuoc Khang (input, SPI/PWM, serial console), Nhat Huy (food, game state, render), Gia Huy (fireworks).

## Serial debug console (ESP32, Drive mode)

`<cmd> <mode> <state>` words, examples:
- `fet <0-5> <0|1>`, `mbi <data|clock|latch|enable> <0|1>` — manual hardware test (blocked when STM32 present)
- `config <spi|gameInterval|dabbleInterval|foodInterval> <value>`
- `debug <game|dabble|serial> <0|1>`, `dabble <0|1>`
- `game <start|over> <0|1>`, `effect <name>`
- `move`/`m` then `w a s d q e` to steer without a phone
- `restart`

## Known issues noted in code / commits

- Some jitter remains; author's plan: move refresh to a TIM interrupt, set NVIC priorities, use DMA for SPI (work kept in a git stash).
- Unused SN74LS07 inputs should be tied to GND (works floating, but not recommended).
- `STM32F103C8T6/Debug` and `Release` build outputs are committed.
