# Project context pack: LED Cube 6x6x6

> [!WARNING]
> **AI-generated (Claude), December 2026.** This pack condenses the team's materials for future work. It may contain mistakes. Every fact below carries a source tag; when in doubt, open that source. The team's own material (Sheet, report, Drive, EasyEDA, code) is always the source of truth.

Start here when writing more documentation, scripting a video, developing the product further or building a community around it. Read this file first; open the deeper notes only when needed.

| File | Use it for |
|---|---|
| [facts.md](facts.md) | One-page fact sheet with sources: specs, parts, pins, numbers, people, dates |
| [open-items.md](open-items.md) | Known issues, unverified points, inconsistencies found in the materials, unfinished ideas |
| [next-work.md](next-work.md) | Starting points for more docs, videos, product development and community |
| [../reference/](../reference) | Deep-dive notes per source (report, Sheet, schematic/PCB, mechanical, datasheets, BOM, Drive, firmware) |
| [../../README.md](../../README.md) | Public build guide (Vietnamese first, English below) |

## Source tags

| Tag | Source | Where |
|---|---|---|
| `[Sheet]` | Project Management Google Sheet (tabs "Project Management", "FR DP A R R C") | https://docs.google.com/spreadsheets/d/1_GoC4nftv4dHFK81nPr5u4uoJZiPqg-cL3AyAihEmGE |
| `[Report]` | BÁO CÁO LED Cube, 25/01/2026 (newest; 16 pages, Vietnamese) | `Materials/BÁO CÁO LED Cube_2026-01-25.pdf` |
| `[DOCX]` / `[PPTX]` | Editable report (03/11/2025) / slides (ESP32-only era) | `Materials/` |
| `[Sch]` | EasyEDA schematic / PCB exports (02/11/2025, 17/11/2025, 25/01/2026) | `Materials/Schematic_*`, `Materials/PCB_*`, https://oshwlab.com/khgallgaming/led-cube |
| `[Drive]` | Build photos and videos | https://drive.google.com/drive/folders/1MhHdfYqvqGAS1z6fCQy--UKs2MNIxlIX |
| `[Code]` | `LED_Cube_6x6x6.ino` (ESP32), `STM32F103C8T6/` (STM32CubeIDE) | repo |
| `[Photo]` | `Materials/Chú thích LED Cube.png` (annotated build photo) | repo |
| `author` | Answers from the project author in the documentation thread (16/12/2026) | — |
| `[AI]` | Inference or general practice, not in the team's material | verify before publishing |

## Rules for future edits

- Vietnamese is the primary audience; keep the README Vietnamese first with a full English mirror, and keep both in sync (same anchors `vi-*` / `en-*`).
- Mark AI-added tips with 🤖 in the README and keep the AI-generated notices.
- When a number differs between sources, prefer: code (for firmware behaviour) → Sheet (for plans, BOM, calculations) → newest report PDF → older files. Record the conflict in [open-items.md](open-items.md).
- Do not publish: student IDs, the team cost split, the EasyEDA invite link or the Canva edit link (all present in the Sheet/report).
