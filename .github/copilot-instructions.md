# MODROUTE — AI Context Summary

> This file provides AI assistants with full project context. Read this first before working on any files in this repository.

## What is this project?

**MODROUTE** is a hardware+software product: a **modular audio routing system** with hot-swappable I/O modules, FPGA-based low-latency audio routing, and a unified cross-platform control app. Think "Ubiquiti UniFi, but for professional audio."

## Current Status

- **Phase:** 0 — Research & Validation (pre-prototype)
- **Date started:** February 2026
- **Hardware built:** Nothing yet — concept and planning stage
- **Software built:** Nothing yet — documentation only
- **IP:** Gebrauchsmuster (German utility model) filed
- **Community:** Posted on mikrocontroller.net, received feedback from FPGA/audio engineers

## Product Concept

A central **core unit** with a horizontal **docking rail** where individual **audio I/O modules** slide in and lock magnetically. The system is infinitely expandable — not a fixed enclosure with preset slots. Modules are hot-swappable.

### Core Unit Contains:
- Intel Cyclone V SoC (FPGA + ARM Cortex-A9 on one chip)
- 5" color LCD touchscreen (routing matrix, status)
- Gigabit Ethernet, USB, SD storage
- Internal power supply

### Module Types (8 planned):
1. **MIC/LINE XLR** — 4× XLR combo, 48V phantom, Midas-class THAT 1512 preamps
2. **AUX I/O** — 4× TRS in + 4× TRS out, balanced
3. **DIGITAL AES/EBU** — 2× XLR AES3, Word Clock BNC
4. **SPDIF/TOSLINK** — 2× coax RCA + 2× optical
5. **USB-C INTERFACE** — XMOS xCORE, class-compliant
6. **ETHERNET & PoE** — 2× RJ45 Gigabit, PoE switch
7. **HDMI AUDIO** — 2× HDMI 2.0, ARC/eARC extraction
8. **DANTE/AES67** — Network audio (Audinate chip)

### Key Specs:
- **32-bit / 384 kHz** audio (768kHz DSD stretch goal)
- **< 1ms latency** (FPGA direct path)
- **64×64 routing matrix** in FPGA crossbar
- Per-module **OLED status displays** (128×64, SSD1306)
- **Extension port** (USB-C + I2C + GPIO) for external meter bridges, control surfaces
- Rackmount (19" rail) and desktop form factors

### Software:
- Embedded Linux (Buildroot/Debian) on ARM side
- JACK2 / PipeWire audio server
- REST + WebSocket backend API
- **MODROUTE Manager app** — React web UI + Tauri desktop (Linux, Windows) + Flutter/React Native mobile (Android)
- mDNS auto-discovery (`modroute.local`)

## Repository Structure

```
MODROUTE/
├── .github/
│   └── copilot-instructions.md   ← This file (AI context)
├── README.md                      ← Product vision & differentiators
└── docs/
    ├── PROJECT_PLAN.md            ← Full architecture, roadmap, pricing, BOM, risks
    ├── TECHNICAL_SPEC.md          ← Audio specs, backplane pinout, power budget
    ├── MILESTONES.md              ← Checklist tracker (Phase 0-4)
    └── BEGINNERS_GUIDE.md         ← Plain-language explanation of every component
```

## Design Philosophy

- **Modular rail system** — NOT a fixed enclosure. Modules dock side-by-side on an extendable rail. 2 modules or 20.
- **Buy off-the-shelf ICs, design custom PCBs** — minimize custom circuit invention, use proven chips (AKM, ESS, THAT, XMOS)
- **FPGA handles all time-critical audio** — Linux/ARM only for control, UI, recording. Never in the audio path.
- **Modern aesthetic** — brushed black aluminum, clean sans-serif labels, OLED status per module, no visible screws

## Key Technical Decisions

| Decision | Choice | Why |
|---|---|---|
| FPGA | Intel Cyclone V SoC (5CSEBA6U23I7) | FPGA + ARM on one chip, good community (MiSTer/DE10-Nano) |
| PoC board | Terasic DE10-Nano (~210€) | Widely documented, huge community |
| PoC codec | WM8731 breakout (~15€) | Cheap, I2S, direct GPIO connection |
| Audio ADC | AKM AK5578 | 32-bit, 8-channel, 384kHz |
| Audio DAC | AKM AK4499 / ESS ES9038PRO | Flagship 32-bit DACs |
| Preamp IC | THAT 1512 | Midas-class, low noise, proven |
| USB audio | XMOS XU216 | Industry standard for USB audio interfaces |
| App framework | Tauri (desktop) + React (web) + Flutter (mobile) | Cross-platform from one codebase where possible |
| Module connector | ~40 pins (I2S TDM + I2C + SPI + power + detect) | DIN 41612 or custom card-edge |

## Important Context for AI

- The founder is **not an engineer** — comes from business/concept side, searching for technical co-founders
- All technical details were researched and validated with community feedback (mikrocontroller.net forum)
- **OpenX32** (open-source Behringer X32 firmware) was identified as a potential FPGA routing code base
- **J.S.** from mikrocontroller.net has a working 768kHz/256-channel VHDL audio router and an I2S codec board — potential co-founder
- Target price: **Core ~599€, Starter Bundle ~899€**
- Kickstarter launch target: ~Month 15-18 from project start
- PoC budget: **~440€** for all components
