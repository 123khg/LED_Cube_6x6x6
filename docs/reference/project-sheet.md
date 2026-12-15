# Project Google Sheet: "LED Cube - Project"

- **URL:** https://docs.google.com/spreadsheets/d/1_GoC4nftv4dHFK81nPr5u4uoJZiPqg-cL3AyAihEmGE (read 2026-12-16)
- **Tabs:** "Project Management" (several side-by-side tables) and "FR DP A R R C" (idea analysis, same as report Table 3.1/3.2, plus an aesthetics row: neat joints, no glare, straight rows → jig + diffused LEDs).

## 1. Literature review / learning resources
| Topic | Description | Channel | URL |
|---|---|---|---|
| Project | Report (Google Doc) | Group 05-L13 | https://docs.google.com/document/d/1aebCI2sS5rmMiGw3Fc47yccZHOSreaqgs7NdDzOAxN8 |
| Project | Source code | GitHub | https://github.com/123khg/LED_Cube_6x6x6 |
| Project | Circuit | EasyEDA / OSHWLab | https://oshwlab.com/khgallgaming/led-cube |
| Project | Pictures | Google Drive | https://drive.google.com/drive/folders/1MhHdfYqvqGAS1z6fCQy--UKs2MNIxlIX?usp=sharing |
| Planning | How to plan a project | Sinchronous Electronics | https://www.youtube.com/watch?v=qCITOeXhMeY |
| Electricity | Current and voltage | The Engineering Mindset | https://www.youtube.com/watch?v=mc979OhitAg |
| Resistors | Principles, colour codes | The Engineering Mindset | https://www.youtube.com/watch?v=DYcLFHgVCn0 |
| Resistors | Series/parallel | Ben Finio | https://www.youtube.com/watch?v=bTnQUZ4Hi-E |
| Diodes | Principles | The Engineering Mindset | https://www.youtube.com/watch?v=Fwj_d3uO5g8 |
| LED | Principles, voltage drop | The Engineering Mindset | https://www.youtube.com/watch?v=O8M2z2hIbag&t=503s |
| LED | Resistor calculation | Ben Finio | https://www.youtube.com/watch?v=EeCh68a1GEg |
| Capacitors | Principles | The Engineering Mindset | https://www.youtube.com/watch?v=X4EUwTwZ110 |
| IC | Introduction | Aatik's Lab | https://www.youtube.com/watch?v=drtUkvtxp6s&t=52s |
| LED cube 3x3x3 | How it works | Wiki CCC Göttingen | https://wiki.cccgoe.de/wiki/LED_Cube/Understanding_The_Electronics |
| LED cube 4x4x4 | Tutorial (circuit not followed) | Jameco | https://www.jameco.com/Jameco/workshop/JamecoBuilds/4x4x4ledcube.html |
| LED cube 8x8x8 | Tutorial (circuit not followed) | Jameco | https://www.jameco.com/Jameco/workshop/JamecoFavorites/8x8x8-led-cube.html |
| LED cube 6x6x6 | Effects | Nicholas Brouwer | https://www.youtube.com/watch?v=BbzQav1vOHM |
| Soldering | Soldering LED columns | LED Cube Vietnam | https://www.youtube.com/watch?v=8Nhl7syK334&t=3s |
| ESP32 | GPIO reference | Random Nerds | https://randomnerdtutorials.com/esp32-pinout-reference-gpios/ |
| SPI | Introduction | Rohde & Schwarz | https://www.youtube.com/watch?v=0nVNwozXsIc |
| SPI | ESP32 SPI (MOSI/MISO/SCK/SS = 23/19/18/5) | Random Nerds | https://randomnerdtutorials.com/esp32-spi-communication-arduino/ |
| SPI | Configuring SPI | SparkFun | https://learn.sparkfun.com/tutorials/serial-peripheral-interface-spi/all |
| Timing | millis()/micros() overflow | Gammon | https://www.gammon.com.au/forum/?id=12127 |
| Decoupling | Electrolytics | Afrotechmods | https://www.youtube.com/watch?v=WytU5uj78-4 |
| Decoupling | Spectrum, materials | EEVblog | https://www.youtube.com/watch?v=BcJ6UdDx1vg |
| Decoupling | Capacitor materials | GreatScott | https://www.youtube.com/watch?v=2v8zBj7_sxg |
| Git | CLI (first 2 videos) | Corey Schafer | https://youtube.com/playlist?list=PL-osiE80TeTuRUfjRe54Eea17-YfnOOAx |
| C++ struct | Structs | Tutorialspoint | https://www.tutorialspoint.com/structs-in-arduino-program |
| C++ enum | Enums | MoldStud | https://moldstud.com/articles/p-exploring-enums-in-arduino-enhancing-your-data-types-for-better-coding |
| STM32 | Beginner getting started | STM32World | https://www.youtube.com/playlist?list=PLVfOnriB1RjWT_fBzzqsrNaZRPnDgboNI |
| STM32 | Advanced, fast-paced | Binder Tronics | https://www.youtube.com/playlist?list=PLtuqBdbsL-DvXMyzhGnODxjYmrH9v-PPY |
| STM32 | HAL GPIO | DeepBlue | https://deepbluembedded.com/stm32-gpio-write-pin-digital-output-lab/ |
| Debugging | Live Expressions | RADAS | https://www.youtube.com/watch?v=Nyml66k_Ppk |
| Debugging | ST-Link clones lack SWO | lujji | https://lujji.github.io/blog/stlink-clone-trace/ |
| Debugging | printf via ITM | ST Community | https://community.st.com/t5/stm32-mcus/using-the-itm-console-for-printf-redirects-and-lwip-debug/ta-p/723472 |
| Timer | Timers & interrupts | Digikey | https://www.youtube.com/watch?v=VfbW6nfG4kw |
| Timer | Prescaler/period visualised | Steppe School | https://www.youtube.com/watch?v=94gsG0nUDs4 |
| I2C | ESP32 master/slave | Random Nerds | https://randomnerdtutorials.com/esp32-i2c-master-slave-arduino/ |
| I2C | STM32 as slave | ControllersTech | https://controllerstech.com/stm32-as-i2c-slave-part-1/ |
| SPI | STM32 | Digikey | https://www.youtube.com/watch?v=eFKeNPJq50g |
| Extra | Electrical basics (41 videos) | The Engineering Mindset | https://www.youtube.com/playlist?list=PLWv9VM947MKi_7yJ0_FCfzTBXpQU-Qd3K |
| LCD | I2C LCD on STM32 | Electronics Studio | https://www.youtube.com/watch?v=g7d5VEQat3o |
| DAC | Waves via DMA | STM32 World | https://www.youtube.com/watch?v=0N4ECamZw2k |
| DAC | Timer-triggered DMA | PR TechTalk | https://www.youtube.com/watch?v=RQJkvEv-3dI |
| OLED | SSD1306 | hacksontable | https://www.youtube.com/watch?v=z1Px6emHIeg |
| KiCad | Full tutorial | HTM Workshop | https://www.youtube.com/playlist?list=PLUOaI24LpvQPls1Ru_qECJrENwzD7XImd |
| Memory | Computer memory basics (report only) | YouTube | https://www.youtube.com/watch?v=lPFZsCDTIfw |
| STM32 | Programming methods, needs USB-UART or ST-Link (report only) | Tech Talkies | https://www.youtube.com/watch?v=L670v-Oghs4&t=246s |

## 2. Timeline (all tasks Finished)
| Task | Start | Due | Rules / desired result | Owner |
|---|---|---|---|---|
| Integrate / weekly reports | 06/10/2025 | 15/12/2025 | Test & debug; report Tuesdays in class, Saturdays in chat | Phước Khang |
| Buy parts | 09/10/2025 | 18/11/2025 | Cheapest shop (Thegioiic, Banlinhkien, Caka) | Gia Huy, Phước Khang |
| Jig design & order | 11/10/2025 | 15/10/2025 | Equal pitch both ways; hole = LED Ø + 0.05 mm; 3 mm laser-cut mica | Gia Huy |
| Snake code | 11/10/2025 | 12/12/2025 | No reversing; wrap through walls; one button at a time; 6 directions, no diagonals | Phúc Khang |
| App code (Dabble) | 11/10/2025 | 09/11/2025 | Bluetooth; press/hold; resolve multiple buttons. DabbleESP32 breaks on ESP32 core > 2.0.14 | Phúc Khang |
| PWM mapping | 13/10/2025 | 14/12/2025 | Even chopping, bit-plane PWM, high frequency; Python prototype 17/10 | Phước Khang |
| Draw circuit | 14/10/2025 | 17/11/2025 | Compact, noise-resistant | Phước Khang |
| Solder LEDs | 28/10/2025 | 10/12/2025 | Straight rows, correct polarity, jig; common anode per layer, cathodes = columns; test each layer with battery + resistor; one stiff rod per layer | All |
| Food code | 01/11/2025 | 12/11/2025 | Detect eaten; grow; respawn off the snake | Nhất Huy |
| Game state | 01/11/2025 | 11/12/2025 | Head and apple brightest, body dimmer; hitting body ends; random 3-segment start | Nhất Huy, Gia Huy |
| Fireworks | 01/11/2025 | 14/12/2025 | "Win" when length ≥ 6; fireworks on death if won | Gia Huy |
| Solder board | 17/11/2025 | 21/11/2025 | Correct pins, no shorts, don't overheat | All |

## 3. Engineering calculations
**Max scan rate:** 48 bits × T_bit 0.15 µs (max 6.67 MHz) = 7.2 µs shift + 0.5 µs OE/latch overhead = 7.7 µs per layer update.

**PWM duty at max settings:** frame 16.67 ms (60 fps) → layer 2 777.78 µs; 3-bit resolution → cycle 347.2 µs, ON time per cycle 339.5 µs; 50 % duty → 4.09 ON bits → actual 48.89 %.

**Actual PWM (`PWM(freq, duty, res)`):** SPI 4 MHz, layer shift 12.5 µs, N = 4 bits, duty 50 %, layer 2 500 µs → **66.67 fps**; slot 156.25 µs; 9 ON / 7 OFF → 51.75 %.

**Temporal-distribution PWM:** spread the minority value evenly: `spread = cycles/OnBit` (or `/OffBit` if ON > OFF), `halfspread = spread/2`; slot i takes the minority value when `(i − halfspread − 1) % spread == 0`. See `pwm plotter.py`.

**Board size:** LED pitch 20.3 mm ≈ 8 × 2.54 mm holes → cube footprint ≥ 124.34 mm → board ≥ 14 × 14 cm.

**Current:** 15 mA × 36 = 540 mA per layer worst case; R_ext 1.2 kΩ → I_out = 15 × 1.26 / 1200 = 15.75 mA.

**MOSFET requirement:** P-channel, Q_g < 40 nC, R_ds < 10 Ω, −1.8 V > V_gs(th) > −5 V, I > 0.54 A → IRF9Z24N.

**Part survey:** low-side drivers TLC5940/5947/5916, MBI5168/5060, DM13A; high-side UDN2981/2982, TI LP5891, LM317. TLC59xx were out of stock locally, so MBI5026 was chosen.

## 4. Purchase BOM (VND, all bought)
| Item | Shop | Qty | Unit | Total | URL |
|---|---|---|---|---|---|
| ESP32 NodeMCU LuaNode32 38-pin USB-C | Thegioiic | 1 | 125,000 | 125,000 | https://www.thegioiic.com/esp32-nodemcu-luanode32-module-thu-phat-wifi-38-chan-cong-type-c |
| MBI5026GF SOP-24 | Thegioiic | 3 | 16,000 | 48,000 | https://www.thegioiic.com/mbi5026gf-sop-24 |
| SN74LS07D SOIC-14 | Thegioiic | 1 | 8,000 | 8,000 | https://www.thegioiic.com/sn74ls07d-ic-buffer-non-inverting-open-collector-output-14-soic |
| Yellow 5 mm diffused LED, long legs | Thegioiic | 230 | 240 | 55,200 | https://www.thegioiic.com/led-vang-5mm-duc-chan-dai |
| SOP-28→DIP-28 adapter | Thegioiic | 3 | 2,500 | 7,500 | https://www.thegioiic.com/de-doi-chan-sop-28-sang-dip-28-v1-1 |
| SOP-14→DIP-14 adapter | Thegioiic | 1 | 1,500 | 1,500 | https://www.thegioiic.com/de-doi-chan-sop-14-sang-dip-14 |
| Male header 1×40, 11.2 mm | Thegioiic | 4 | 1,400 | 5,600 | https://www.thegioiic.com/hang-rao-duc-don-2-54mm-40-chan-1-hang-cao-11-2mm-xuyen-lo-chan-dong-ma-niken |
| Female header 1×7 | Thegioiic | 2 | 600 | 1,200 | https://www.thegioiic.com/hang-rao-cai-don-2-54mm-7-chan-1-hang-cao-11-8mm-xuyen-lo |
| Female header 1×20 | Thegioiic | 4 | 1,800 | 7,200 | https://www.thegioiic.com/hang-rao-cai-don-2-54mm-20-chan-1-hang-cao-11-8mm-xuyen-lo |
| Female header 1×14 | Thegioiic | 6 | 1,300 | 7,800 | https://www.thegioiic.com/hang-rao-cai-don-2-54mm-14-chan-1-hang-cao-11-8mm-xuyen-lo |
| FR4 perfboard 15×20 cm | Thegioiic | 1 | 32,000 | 32,000 | https://www.thegioiic.com/fr4-pcb-han-test-board-15x20cm-phu-xanh-1-mat |
| Mica jig 121×121 mm (laser cut, incl. shipping) | — | 1 | 50,000 | 50,000 | — |
| Solder MECHANIC 63/37 0.3 mm 55 g | Icdayroi | 1 | 65,000 | 65,000 | https://icdayroi.com/thiec-han-mechanic-6337-0-3mm-55g |
| Flux BEST 150 g | Icdayroi | 1 | 29,000 | 29,000 | https://icdayroi.com/mo-han-best-150g |
| 4700 µF 16 V electrolytic | Thegioiic | 2 | 3,500 | 7,000 | https://www.thegioiic.com/tu-hoa-4700uf-16v-13x26mm-xuyen-lo |
| 100 nF 50 V ceramic | Thegioiic | 50 | 100 | 5,000 | https://www.thegioiic.com/tu-gom-tron-100nf-0-1uf-50v |
| IRF9Z24NPBF | Thegioiic | 8 | 6,000 | 48,000 | https://www.thegioiic.com/irf9z24npbf-mosfet-kenh-p-55v-12a-to-220ab |
| 1.2 kΩ 1/4 W | Thegioiic | 50 | 56 | 2,800 | https://www.thegioiic.com/dien-tro-1-2-kohm-1-4w-1-5-vong-mau |
| 7.5 kΩ 1/4 W | Thegioiic | 50 | 56 | 2,800 | https://www.thegioiic.com/dien-tro-7-5-kohm-1-4w-1-5-vong-mau |
| 180 Ω 1/2 W | Thegioiic | 10 | 270 | 2,700 | https://www.thegioiic.com/dien-tro-180-ohm-1-2w-1-5-vong-mau |
| XH2.54 6-pin header | Thegioiic | 5 | 500 | 2,500 | https://www.thegioiic.com/dau-xh2-54mm-6-chan-thang-xuyen-lo |
| XH2.54 6-wire cable 20 cm | Thegioiic | 1 | 3,800 | 3,800 | https://www.thegioiic.com/day-bus-xh2-54-1-dau-cai-6-tiep-diem-2-54mm-dai-20cm |
| Female header 1×3 | Thegioiic | 6 | 550 | 3,300 | https://www.thegioiic.com/hang-rao-cai-don-2-54mm-3-chan-1-hang-cao-11-8mm-xuyen-lo |
| Steel rod 2 mm × 120 mm | Icdayroi | 42 | 1,500 | 63,000 | https://icdayroi.com/thanh-truc-2mm-dai-120mm |
| Solid-core wire | Icdayroi | 2 | 8,000 | 16,000 | https://icdayroi.com/day-dien-1-loi |
| TO-220 heatsink 19×15×10 | Thegioiic | 6 | 1,500 | 9,000 | https://www.thegioiic.com/nhom-tan-nhiet-to-220-19x15x10-mau-den |
| SOP24→DIP breakout | Linhkienthuduc | 3 | 3,420 | 10,260 | https://linhkienthuduc.com/san-pham/mach-ra-chan-ic-dan-sop24-1mm-to-dip/ |
| Male header 1×40, 11.5 mm | Linhkienthuduc | 4 | 1,500 | 6,000 | https://linhkienthuduc.com/san-pham/hang-rao-duc-don-2-54mm-40-chan-1-hang-cao-11-5mm-xuyen-lo/ |
| Brass standoff M3 F-F 12 mm | Thegioiic | 4 | 1,000 | 4,000 | https://www.thegioiic.com/tru-dong-hex-m3-cai-cai-dai-12mm |
| Screw M3×4 mm | Thegioiic | 10 | 225 | 2,250 | https://www.thegioiic.com/vit-pm-m3-x-4mm |
| **Hardware total** | | | | **631,410** (≈ 25 USD) | |

Not in the purchase list: bench power supply (NICE-POWER 30 V 10 A, set to 5 V) and the STM32F103C8T6 core board (LCKFB-DKX, only in the EasyEDA BOM). Non-hardware rows and the team cost split were left out on purpose.

## 5. EasyEDA BOM
See [bom.md](bom.md) (from `Materials/BOM_LED-Cube-6x6x6-V1_2025-11-17.csv`).
