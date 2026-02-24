# MODROUTE — Product Architecture & Project Plan

---

## 1. PRODUCT CONCEPT OVERVIEW

### 1.1 What is MODROUTE?

A **modular audio routing system** consisting of:

```
┌─────────────────────────────────────────────────────────────────┐
│                     MODROUTE MAIN UNIT                          │
│                                                                 │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐          │
│  │ MODULE 1 │ │ MODULE 2 │ │ MODULE 3 │ │ MODULE 4 │ ← Slots  │
│  │ XLR/MIC  │ │ AES/EBU  │ │ SPDIF/   │ │ ETHERNET │          │
│  │ AUX I/O  │ │ DIGITAL  │ │ TOSLINK  │ │ & PoE    │          │
│  │          │ │          │ │          │ │          │          │
│  │ [OLED]   │ │ [OLED]   │ │ [OLED]   │ │ [OLED]   │ ← Status │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘          │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              CENTRAL ROUTING DISPLAY                     │   │
│  │    Matrix view · Levels · Status · Connection map        │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  CORE: FPGA (Cyclone V SoC) + ARM CPU + Storage                │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 Core Principles

1. **Modular I/O** — Swap modules based on use case (studio, live, broadcast)
2. **FPGA-first audio path** — All time-critical routing in hardware, <1ms latency
3. **Unified control app** — One app for Linux, Windows, Android (like UniFi Network)
4. **Professional aesthetics** — Sleek, modern, brushed aluminum, OLED status displays
5. **Extensible** — Custom extension ports for additional displays, controls, meters
6. **Off-the-shelf components** — Minimize custom circuit design, use proven ICs

### 1.3 Form Factors

| Form Factor | Description |
|---|---|
| **Rackmount (2U/3U)** | Standard 19" rack, 4-6 module slots, rear I/O |
| **Desktop** | Smaller footprint, rubber feet, 2-4 module slots |
| **Satellite** | Single-module remote unit, PoE powered, network-linked |

---

## 2. SYSTEM ARCHITECTURE

### 2.1 Hardware Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        MODROUTE CORE BOARD                          │
│                                                                     │
│  ┌─────────────────────┐        ┌──────────────────────────────┐   │
│  │   FPGA FABRIC        │        │   HPS (ARM Cortex-A9)        │   │
│  │   Cyclone V SE       │◄══════►│   Dual-Core 800MHz           │   │
│  │   110k Logic Elem.   │ Bridge │   1GB DDR3                    │   │
│  │                       │        │                               │   │
│  │  • Audio Routing      │        │  • Linux (Debian/Buildroot)   │   │
│  │    Crossbar (N×M)     │        │  • Control App Backend        │   │
│  │  • I2S Controllers    │        │  • Web UI (Node.js)           │   │
│  │  • PCM Mixer          │        │  • JACK Audio Server          │   │
│  │  • Basic DSP (EQ/Comp)│        │  • Recording Engine           │   │
│  │  • Clock Management   │        │  • Preset Management          │   │
│  │  • Module Detection   │        │  • Network Services           │   │
│  └──────────┬────────────┘        └──────────────┬────────────────┘   │
│             │                                    │                   │
│     Module Bus (I2S + I2C + SPI)          USB / Ethernet / Storage  │
│             │                                    │                   │
│  ┌──────────┴────────────────────────────────────┴──────────────┐   │
│  │                    BACKPLANE / MODULE SLOTS                    │   │
│  │  SLOT 1    SLOT 2    SLOT 3    SLOT 4    [SLOT 5]  [SLOT 6]  │   │
│  └───────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  ONBOARD: Power Supply · Central Display · Extension Port    │   │
│  └─────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

### 2.2 Module Types (Planned)

| Module | Interfaces | Key Components | Target Price |
|---|---|---|---|
| **MIC/LINE XLR** | 2-4× XLR (Midas preamps), phantom 48V | THAT 1512 preamp ICs, AKM/Cirrus ADC | ~80€ |
| **AUX I/O** | 4× 6.3mm TRS + 4× 3.5mm | Balanced line drivers, TI OPA1612 | ~50€ |
| **DIGITAL AES/EBU** | 2× XLR AES3, Word Clock BNC | CS8416 receiver, AK4114 | ~60€ |
| **SPDIF/TOSLINK** | 2× coax RCA + 2× optical | TORX/TOTX optical modules | ~40€ |
| **USB-C INTERFACE** | USB 2.0/3.0 Class-Compliant | XMOS xCORE-200 | ~70€ |
| **ETHERNET & PoE** | 2× RJ45 Gigabit, PoE switch | KSZ9896C switch IC, PoE PD | ~90€ |
| **HDMI AUDIO** | 2× HDMI 2.0, ARC/eARC | SiI9777 HDMI receiver | ~80€ |
| **DANTE/AES67** | RJ45, network audio | Audinate Brooklyn II or Ultimo | ~150€ |

### 2.3 Audio Signal Flow

```
                    FPGA CROSSBAR (N×M, up to 64×64)
                    ─────────────────────────────────
INPUTS              │  ┌─────────────────────────┐ │              OUTPUTS
                    │  │                         │ │
MIC Module Ch1 ────►│──┤  Routing Matrix         ├─│────► LINE Module Ch1
MIC Module Ch2 ────►│──┤                         ├─│────► LINE Module Ch2
AES/EBU L ────────►│──┤  • Any-to-any routing   ├─│────► SPDIF Coax OUT
AES/EBU R ────────►│──┤  • Mixing (sum nodes)   ├─│────► TOSLINK OUT
SPDIF L ──────────►│──┤  • Level control         ├─│────► HDMI OUT L
SPDIF R ──────────►│──┤  • Mute per crosspoint   ├─│────► HDMI OUT R
HDMI Audio L ─────►│──┤  • Metering taps         ├─│────► USB OUT L
HDMI Audio R ─────►│──┤                         ├─│────► USB OUT R
USB IN L ─────────►│──┤  384kHz / 32-bit         ├─│────► Dante/AES67
USB IN R ─────────►│──┤  <1ms latency            ├─│────► Recording Bus
                    │  └─────────────────────────┘ │
                    ─────────────────────────────────
                                 │
                          DSP Insert Bus
                                 │
                    ┌─────────────────────────┐
                    │  Optional DSP Pipeline   │
                    │  • Parametric EQ          │
                    │  • Compressor/Limiter     │
                    │  • Delay                  │
                    │  • Reverb (basic)         │
                    └─────────────────────────┘
```

### 2.4 Display & Status System

Each module has its own **OLED display** (128×64 or 256×64) showing:
- Channel name and number
- Input/output levels (peak + RMS meters)
- Status: `ACTIVE` / `MUTED` / `DISABLED` / `CLIPPING` / `NO SIGNAL`
- Clock sync status (for digital modules): `LOCKED` / `UNLOCKED`
- Phantom power indicator (for mic modules)

Central **color LCD** (3.5"–5", 480×320 or 800×480) shows:
- Routing matrix overview (which input goes where)
- System status bar: `MODULAR ROUTING SYSTEM — STATUS: OK`
- Module connection topology
- Alert notifications

### 2.5 Extension Port System

A standardized **Extension Connector** (USB-C + I2C + GPIO) on the rear allows:
- External meter bridges (LED bar displays)
- Additional OLED/LCD status panels
- Physical fader/encoder control surfaces
- Tally light systems for broadcast
- Custom user expansion boards

Extension devices are auto-detected and configured via the control app.

---

## 3. SOFTWARE ARCHITECTURE

### 3.1 Unified Control App ("MODROUTE Manager")

> Design reference: Ubiquiti UniFi Network Controller

```
┌──────────────────────────────────────────────────────────────┐
│                    MODROUTE MANAGER                           │
│                                                              │
│  ┌────────────┐  ┌───────────────────────────────────────┐  │
│  │ DASHBOARD  │  │  ┌─────────────────────────────────┐  │  │
│  │            │  │  │                                 │  │  │
│  │ Devices: 1 │  │  │   ROUTING MATRIX VIEW            │  │  │
│  │ Status: OK │  │  │   Drag & drop connections        │  │  │
│  │ Channels:  │  │  │   Real-time level meters         │  │  │
│  │   12 IN    │  │  │   Click to mute/solo/route       │  │  │
│  │   8 OUT    │  │  │                                 │  │  │
│  │            │  │  └─────────────────────────────────┘  │  │
│  │ MODULES    │  │                                       │  │
│  │ ■ MIC/XLR  │  │  ┌──────────┐  ┌──────────────────┐  │  │
│  │ ■ AES/EBU  │  │  │  METERS  │  │  DEVICE SETTINGS  │  │  │
│  │ ■ SPDIF    │  │  │  (live)  │  │  Presets · FW     │  │  │
│  │ ■ USB-C    │  │  └──────────┘  └──────────────────┘  │  │
│  └────────────┘  └───────────────────────────────────────┘  │
│                                                              │
│  Platforms: Linux (native) · Windows · Android · Web UI      │
└──────────────────────────────────────────────────────────────┘
```

### 3.2 Software Stack

| Layer | Technology | Purpose |
|---|---|---|
| FPGA Bitstream | VHDL/Verilog (Quartus Prime) | Audio routing, I2S, DSP |
| Embedded Linux | Debian/Buildroot on ARM | OS, drivers, services |
| Audio Engine | JACK2 / PipeWire | Software audio routing backup |
| Backend API | Python/Go REST + WebSocket | Device control, state sync |
| Web UI | React + WebSocket | Browser-based control |
| Desktop App | Electron or Tauri | Linux & Windows native app |
| Mobile App | Flutter or React Native | Android control |
| Device Protocol | mDNS + REST + WebSocket | Auto-discovery, real-time control |

### 3.3 Key Software Features

- **Auto-discovery** — App finds MODROUTE devices on the network via mDNS/Bonjour
- **Preset system** — Save/load/share complete routing configurations
- **Multi-device** — Manage multiple MODROUTE units from one app
- **Live meters** — Real-time level monitoring with <100ms visual latency
- **Firmware updates** — OTA update for core and individual modules
- **Recording** — Multi-track recording to internal/external storage
- **Scene recall** — Instant routing changes for live use
- **Access control** — User roles (admin, operator, viewer)

---

## 4. HARDWARE COMPONENTS STRATEGY

### 4.1 Buy vs. Build Decision Matrix

| Component | Decision | Rationale |
|---|---|---|
| FPGA SoC Board | **BUY** (Terasic DE10-Nano for PoC) | Proven, documented, ~210€ |
| Audio Codec (I2S) | **BUY** (WM8731 breakout for PoC) | ~15€, direct FPGA GPIO |
| Mic Preamps | **BUY** (THAT 1512 / Midas design ICs) | Proven topology, <5€/ch |
| ADC/DAC chips | **BUY** (AKM AK5578 / ESS ES9038PRO) | 32-bit, 384kHz capable |
| HDMI Extractor | **BUY** (off-shelf module for PoC) | ~15€, later integrate IC |
| TOSLINK modules | **BUY** (TORX/TOTX standard parts) | ~3€/pair |
| Power supply | **BUY** (Mean Well module) | Certified, safe, ~20€ |
| Enclosure | **DESIGN** (custom aluminum + 3D print for PoC) | Must match product identity |
| Backplane PCB | **DESIGN** (custom) | Core differentiator — module slot connector |
| Module PCBs | **DESIGN** (custom) | Per-module, using bought ICs |
| Central display | **BUY** (IPS LCD module) | Standard SPI/HDMI display |
| Module OLEDs | **BUY** (SSD1306/SSD1309 modules) | ~3€ each, I2C |
| Main board PCB | **DESIGN** (custom, integrating FPGA SoC) | For production version |

### 4.2 Key IC Selection (Production Version)

| Function | IC | Package | Price (1k qty) |
|---|---|---|---|
| FPGA SoC | Intel Cyclone V 5CSEBA6U23I7 | BGA | ~$60 |
| Audio ADC (8ch) | AKM AK5578 or Cirrus CS5368 | TQFP | ~$18 |
| Audio DAC (8ch) | AKM AK4499 or ESS ES9038PRO | TQFP | ~$15 |
| Mic Preamp | THAT 1510/1512 | SOIC-8 | ~$3 |
| USB Audio | XMOS XU216 | BGA | ~$8 |
| HDMI Receiver | SiI9777 or IT6801 | QFP | ~$10 |
| Ethernet Switch | Microchip KSZ9896C | QFP | ~$8 |
| OLED Display | SSD1306 128×64 | Module | ~$2 |
| Power Management | TI LM3150 + LDOs | Various | ~$5 |

---

## 5. PROOF OF CONCEPT (PoC) PLAN

### 5.1 PoC Bill of Materials

| # | Component | Source | Price |
|---|---|---|---|
| 1 | Terasic DE10-Nano (Cyclone V SoC) | terasic.com / mouser.de | ~210€ |
| 2 | WM8731 Audio Codec Breakout | AliExpress / MikroElektronika | ~15€ |
| 3 | Behringer UMC404HD (USB audio I/O) | thomann.de | ~95€ |
| 4 | HDMI Audio Extractor | amazon.de | ~15€ |
| 5 | TOSLINK DAC Converter | amazon.de | ~15€ |
| 6 | 7" HDMI Touchscreen (1024×600) | amazon.de | ~45€ |
| 7 | Powered USB Hub (7-port) | amazon.de | ~20€ |
| 8 | MicroSD 32GB + cables + adapters | various | ~25€ |
| | **TOTAL PoC** | | **~440€** |

### 5.2 PoC Architecture

```
EXTERNAL SOURCES              CONVERTERS                  DE10-NANO
════════════════              ══════════                  ═════════

                              ┌─────────────────┐
Mic 1 ────XLR────────────────►│  BEHRINGER      │  USB     ┌──────────────┐
Mic 2 ────XLR────────────────►│  UMC404HD       │────────►│              │
Instrument ────Klinke────────►│  (4×4 USB I/O)  │         │  DE10-NANO   │
                              └─────────────────┘         │              │
                                                           │  FPGA:       │
                              ┌─────────────────┐         │  Crossbar    │
TV/Console ────HDMI──────────►│  HDMI Extractor  │──3.5mm─►│  I2S Master  │
                              └─────────────────┘         │  Mixer       │
                                                           │              │
                              ┌─────────────────┐         │  ARM Linux:  │
CD Player ────TOSLINK────────►│  TOSLINK DAC     │──3.5mm─►│  JACK Server │
                              └─────────────────┘         │  Web UI      │
                                                           │  Recorder    │
                              ┌─────────────────┐         │              │
HiFi ─────────RCA───────────►│  RCA→3.5mm       │──3.5mm─►│  WM8731      │
                              │  Adapter         │         │  Codec       │
                              └─────────────────┘         │  (I2S GPIO)  │
                                                           │              │
Outputs: Headphone, Monitors, SPDIF Out, Network Stream   └──────────────┘
```

### 5.3 PoC Success Criteria

- [ ] Linux boots on DE10-Nano with JACK audio server running
- [ ] WM8731 codec sends/receives I2S audio via FPGA GPIO
- [ ] Basic 4×4 routing matrix working in FPGA
- [ ] UMC404HD recognized as USB audio device under Linux
- [ ] Web UI shows routing matrix and allows drag-drop connections
- [ ] Audio passes through FPGA crossbar at <1ms measured latency
- [ ] Touchscreen displays status and levels
- [ ] Multi-track recording to SD/USB storage works
- [ ] Network discovery and remote control via app prototype

---

## 6. DEVELOPMENT ROADMAP

### Phase 0: Research & Validation (Month 1-2) — CURRENT

| Task | Status | Notes |
|---|---|---|
| Market research & competitive analysis | Done | Wing Rack, X32, MOTU identified |
| Technical concept document | Done | Architecture defined |
| Gebrauchsmuster (utility model) filing | Done | IP protection |
| Community outreach (mikrocontroller.net) | Done | Key contacts: J.S. (VHDL), Martin S. (RTP) |
| Find technical co-founder | In Progress | J.S. from forum is top candidate |
| Reference design research (OpenX32) | In Progress | Open-source FPGA audio routing code |

### Phase 1: Proof of Concept (Month 3-5)

| Task | Duration | Dependencies |
|---|---|---|
| Order PoC components (DE10-Nano, UMC404HD, etc.) | 2 weeks | Budget ~440€ |
| Set up Linux on DE10-Nano | 1 week | Board arrival |
| Port/adapt OpenX32 routing crossbar to Cyclone V | 3-4 weeks | FPGA skills needed |
| Implement I2S controller for WM8731 | 2 weeks | FPGA skills needed |
| Build basic web UI for routing control | 2 weeks | Node.js/React |
| Integrate JACK audio server | 1 week | Linux running |
| First audio passthrough demo | 1 week | All above |
| Latency measurements & documentation | 1 week | Working audio path |

### Phase 2: Module Prototyping (Month 6-9)

| Task | Duration | Dependencies |
|---|---|---|
| Design backplane connector specification | 2 weeks | PoC learnings |
| Design first module PCB (MIC/LINE XLR) | 4 weeks | EE skills / co-founder |
| Design second module PCB (SPDIF/TOSLINK) | 3 weeks | Parallel with above |
| Design module OLED status display system | 2 weeks | I2C bus design |
| Central display UI development | 3 weeks | Display hardware chosen |
| Module hot-detection system (I2C EEPROM) | 2 weeks | Backplane spec |
| Cross-platform app prototype (Tauri/Electron) | 4 weeks | Backend API stable |
| 3D print enclosure prototype | 2 weeks | Module dimensions fixed |

### Phase 3: Product Design (Month 10-14)

| Task | Duration | Dependencies |
|---|---|---|
| Custom main board PCB (integrating Cyclone V SoC) | 8 weeks | BGA experience needed |
| Aluminum enclosure industrial design | 4 weeks | Industrial designer |
| Full module lineup (6+ types) | 8 weeks | Parallel development |
| Unified app (Linux + Windows + Android) | 8 weeks | App team |
| Extension port specification & reference design | 3 weeks | Extension ecosystem |
| EMC pre-compliance testing | 2 weeks | Near-final hardware |
| Thermal design & power supply certification | 3 weeks | Enclosure finalized |

### Phase 4: Pre-Production & Funding (Month 15-18)

| Task | Duration | Dependencies |
|---|---|---|
| Kickstarter campaign preparation | 4 weeks | Product renders, video |
| Beta testing with 10-20 units | 6 weeks | Assembled prototypes |
| CE/FCC certification | 8 weeks | Final hardware |
| Manufacturing partner selection | 4 weeks | BOM finalized |
| Kickstarter launch | Ongoing | All above |
| Order & fulfill first production run | 12 weeks | Successful funding |

---

## 7. TARGET PRICING

| Product | Target Retail Price | Target COGS |
|---|---|---|
| MODROUTE Core Unit (no modules) | ~599€ | ~200€ |
| MIC/LINE XLR Module (4ch) | ~129€ | ~40€ |
| DIGITAL AES/EBU Module | ~99€ | ~30€ |
| SPDIF/TOSLINK Module | ~79€ | ~25€ |
| USB-C Interface Module | ~119€ | ~35€ |
| ETHERNET & PoE Module | ~149€ | ~45€ |
| HDMI Audio Module | ~129€ | ~40€ |
| Dante/AES67 Module | ~249€ | ~100€ |
| **Starter Bundle** (Core + MIC + SPDIF + USB) | **~899€** | ~300€ |

---

## 8. TEAM REQUIREMENTS

### Roles Needed

| Role | Skills | Priority | Status |
|---|---|---|---|
| **Founder / Product Lead** | Vision, business, marketing | You | Active |
| **FPGA Engineer** (Co-founder) | VHDL/Verilog, Cyclone V, I2S, audio DSP | Critical | Searching (J.S. candidate) |
| **PCB / EE Designer** | Analog audio, mixed-signal, EMC | Critical | Needed |
| **Embedded Linux Developer** | Buildroot, ALSA/JACK, drivers | High | Needed |
| **App Developer** | React/Tauri, Flutter, WebSocket | High | Can start later |
| **Industrial Designer** | Enclosure, aesthetics, DFM | Medium | Can start later |

### Where to Find Co-founders

| Community | Why | Priority |
|---|---|---|
| MiSTer FPGA Discord | DE10-Nano users, FPGA devs | 1 |
| The Audio Programmer Discord | DSP + audio software devs | 2 |
| 1BitSquared Discord | Open-source hardware community | 3 |
| mikrocontroller.net Forum | Already have contacts (J.S.) | Active |
| Hackaday.io | Open hardware showcase | Posted |

---

## 9. RISK REGISTRY

| Risk | Probability | Impact | Mitigation |
|---|---|---|---|
| Cannot find FPGA co-founder | Medium | Critical | Multiple communities, equity offer, OpenX32 as fallback |
| HDMI licensing costs for commercial product | High | Medium | Use external extractor initially, budget for license |
| PoC latency exceeds <1ms target | Low | High | FPGA direct path, no OS in audio chain |
| Module connector reliability (hot-swap) | Medium | High | Use industrial connectors (DIN 41612 or similar) |
| Component supply chain issues | Medium | Medium | Use popular, multi-source ICs |
| Market too small for standalone company | Medium | High | Kickstarter validation before large investment |
| CE/FCC certification complexity | High | Medium | Pre-compliance testing early, factor into timeline |
| Linux real-time audio reliability | Low | Medium | FPGA handles all critical audio, Linux only for control |

---

## 10. IMMEDIATE NEXT STEPS (PRIORITY ORDER)

### This Week
1. **Order DE10-Nano** from Terasic (~210€) — lead time may be 2-3 weeks
2. **Clone OpenX32 repo** and study the FPGA routing matrix code

### This Month
3. **Post in MiSTer FPGA Discord** (#hardware channel) — pitch the concept, look for FPGA devs
4. **Post in The Audio Programmer Discord** — look for DSP/embedded audio people
5. **Order WM8731 breakout + UMC404HD** — complete the PoC parts list
6. **Set up the app repository** — basic Tauri/React project scaffold with mDNS discovery

### This Quarter
7. **Get Linux booting on DE10-Nano** with JACK audio server
8. **First audio through FPGA** — even just a passthrough proves the architecture
9. **Build the Kickstarter page** with renders, video, and the PoC demo

---

## 11. KEY REFERENCE LINKS

| Resource | URL |
|---|---|
| OpenX32 FPGA Audio Routing | https://github.com/OpenMixerProject/OpenX32 |
| DE10-Nano Board | https://de10-nano.terasic.com/ |
| Intel Cyclone V SoC Documentation | https://www.intel.com/content/www/us/en/products/details/fpga/cyclone/v.html |
| WM8731 Datasheet | https://www.cirrus.com/products/wm8731/ |
| THAT 1510 Mic Preamp | https://thatcorp.com/1510-low-noise-high-performance-microphone-preamplifier-ic/ |
| MODROUTE Circuit Diagram v1 | https://modroute.bdat.eu/mr/schaltplan-komplett.svg |
| MODROUTE Circuit Diagram v2 | https://modroute.bdat.eu/mr/schaltplan-v2.svg |

---

## 12. DESIGN LANGUAGE & AESTHETICS

Based on the reference image, the product should convey:

- **Finish:** Brushed black aluminum front panels per module
- **Typography:** Clean sans-serif labels (e.g., "AUX I/O", "DIGITAL AES/EBU", "MIC/LINE XLR")
- **Displays:** Per-module OLED showing status text (e.g., "CH 1-4: ACTIVE", "CLOCK: LOCKED", "PHANTOM PWR: ON")
- **Central screen:** Color LCD with routing matrix visualization, dark theme with cyan/green accents
- **Connectors:** Professional Neutrik XLR/TRS combo jacks, gold-plated RCA
- **Status indicators:** Subtle LED backlighting behind labels
- **USB-C:** Modern connectivity with "HOST: CONNECTED" status
- **Ethernet:** With PoE status display ("PORT 1: PoE+ 30W, LINK 1G")
- **Overall:** No visible screws on front panel, clean module separation lines, premium but not flashy
