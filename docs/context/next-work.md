# Next work: starting points

> [!WARNING]
> AI-generated (Claude) suggestions, not decisions by the team. Facts referenced here are in [facts.md](facts.md).

## More documentation

- Add a LICENSE (hardware, code and docs can differ; see [open-items.md](open-items.md)).
- Add photos of each build stage from Drive to the README steps (OSHWA best practice: multiple viewpoints and assembly stages). Drive file IDs are in [../reference/drive-pictures.md](../reference/drive-pictures.md).
- Export Gerber/PDF of the 25/01/2026 PCB next to the EasyEDA source, so the board can be ordered as a real PCB.
- Replace the 🤖 tips with the team's own practice once confirmed.

## Video scripts (outline, one video each or one long video)

1. Why an LED cube: goals, idea scoring (14 vs 10), why 6×6×6 (432 joints / 42 lines).
2. Multiplexing and ghosting: Cube-structure figures 01→09, then the real common-anode design.
3. Circuit walkthrough: MBI5026 constant current (15.75 mA), SN74LS07 level shifting, P-MOSFET layers, power budget.
4. Jig and soldering: jig maths (20.3 mm, Ø5.05 mm), one layer start to finish, battery test.
5. Board build on perfboard: socket everything, continuity checks before chips.
6. Firmware: canvas → 48 bits → reverse → 6 bytes → latch; temporal-distribution PWM with `pwm plotter.py`.
7. Demo and lessons learned: Dabble control, effects, STM32 upgrade, known limitations.

Assets to reuse: annotated photo, three flowcharts, coordinate figure, schematic/PCB PNGs, Drive build videos.

## Product development

- Firmware: implement `renderChar()` score display; timer-interrupt + DMA refresh (STM32); fix `effect 0` behaviour; port ESP32 code to ESP-IDF (`ESP_IDF/` placeholder) to remove the core-2.0.14 lock.
- Hardware: real 2-layer PCB (KiCad or EasyEDA), tie SN74LS07 4A/5A to GND, on-board 5 V input with fuse and reverse-polarity protection, optional on-board buttons.
- Features from the original idea list: image/GIF playback (SD card or bit arrays), OLED/LCD score display.
- Scaling: n³ cube needs ⌈n²/16⌉ MBI5026 and n MOSFETs; check layer current n² × I_LED and scan time.

## Community

- Use GitHub issues with the existing "bug" / "enhancement" labels; add a "build report" issue template so others can post their builds.
- Keep Vietnamese-first docs: the main audience is Vietnamese students (HCMUT and similar courses).
- Share the Sheet as a read-only template for project planning (FR-DP-A-R-R-C, task table with "desired result", BOM).
