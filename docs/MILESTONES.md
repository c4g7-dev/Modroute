# MODROUTE — Milestone Tracker

## Current Phase: Phase 0 — Research & Validation

### Milestone 0.1: Concept ✅
- [x] Product concept defined
- [x] Target market identified (prosumer, home studio, small live)
- [x] Competitive landscape analyzed
- [x] System architecture drafted
- [x] Block diagrams / circuit plans created

### Milestone 0.2: IP & Legal ✅
- [x] Gebrauchsmuster (utility model) filed

### Milestone 0.3: Community & Team 🔄
- [x] mikrocontroller.net forum post published
- [x] Feedback received (J.S., Martin S., Sebastian R., Bradward B.)
- [x] OpenX32 open-source reference identified
- [ ] Post on MiSTer FPGA Discord
- [ ] Post on The Audio Programmer Discord
- [ ] Post on 1BitSquared Discord
- [ ] Post on Hackaday.io with project page

### Milestone 0.4: PoC Preparation 📋
- [ ] Order DE10-Nano (~210€)
- [ ] Order WM8731 breakout (~15€)
- [ ] Order Behringer UMC404HD (~95€)
- [ ] Order HDMI extractor + TOSLINK converter (~30€)
- [ ] Order 7" touchscreen (~45€)
- [ ] Clone OpenX32 repository
- [ ] Study Cyclone V SoC development workflow (Quartus Prime)

---

## Phase 1: Proof of Concept (Target: Month 3-5)

### Milestone 1.1: Platform Boot
- [ ] Linux (Debian) running on DE10-Nano
- [ ] SSH access working
- [ ] JACK audio server installed and functional
- [ ] Basic web server running (Node.js)

### Milestone 1.2: FPGA Audio Path
- [ ] I2S controller implemented in VHDL for WM8731
- [ ] Audio passthrough working (Line In → Line Out via FPGA)
- [ ] Basic 4×4 routing matrix in FPGA
- [ ] Latency measured and documented (<1ms target)

### Milestone 1.3: USB Audio Integration
- [ ] UMC404HD recognized under Linux/ALSA
- [ ] JACK routes USB audio alongside FPGA audio
- [ ] 4 XLR/Line inputs operational

### Milestone 1.4: Control Interface
- [ ] Web UI prototype with routing matrix
- [ ] Drag-drop routing in browser
- [ ] Real-time level meters via WebSocket
- [ ] Touchscreen displays UI

### Milestone 1.5: PoC Demo
- [ ] End-to-end demo: Mic → FPGA → Monitor
- [ ] HDMI audio extraction working
- [ ] Multi-source routing demonstrated
- [ ] Video recorded for Kickstarter
- [ ] PoC documented with measurements

---

## Phase 2: Module Prototyping (Target: Month 6-9)
- [ ] Backplane connector spec finalized
- [ ] First module PCB designed (MIC/LINE)
- [ ] Second module PCB designed (SPDIF/TOSLINK)
- [ ] Module OLED display system working
- [ ] Hot-detection via I2C EEPROM
- [ ] Cross-platform app prototype (Tauri)
- [ ] 3D-printed enclosure prototype

## Phase 3: Product Design (Target: Month 10-14)
- [ ] Custom main board with Cyclone V SoC
- [ ] Aluminum enclosure prototype
- [ ] Full module lineup (6+ types)
- [ ] Unified app across all platforms
- [ ] EMC pre-compliance passed

## Phase 4: Launch (Target: Month 15-18)
- [ ] Kickstarter campaign launched
- [ ] Beta units shipped to testers
- [ ] CE/FCC certification obtained
- [ ] Manufacturing partner confirmed
- [ ] First production run shipped
