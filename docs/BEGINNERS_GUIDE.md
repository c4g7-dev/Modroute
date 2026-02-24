# MODROUTE — Beginner's Guide to Every Component

> This document explains every part, technology, and term used in the MODROUTE project in plain language — no audio engineering background required.

---

## TABLE OF CONTENTS

1. [The Big Picture — What Does MODROUTE Do?](#1-the-big-picture)
2. [Audio Basics — Sound as Numbers](#2-audio-basics)
3. [Connectors — How Things Plug In](#3-connectors)
4. [Audio Formats — Analog vs. Digital](#4-audio-formats)
5. [The Brain — FPGA & SoC Explained](#5-the-brain)
6. [Audio Chips — ADC, DAC, Preamps](#6-audio-chips)
7. [Internal Communication — How Parts Talk](#7-internal-communication)
8. [Software — What Runs on the Device](#8-software)
9. [Networking — How It Connects](#9-networking)
10. [Displays & User Interface](#10-displays)
11. [Power & Electrical Basics](#11-power)
12. [Glossary — Quick Reference](#12-glossary)

---

## 1. The Big Picture

Imagine you have a music studio or live stage with lots of audio equipment: microphones, instruments, speakers, headphones, a TV, a computer. Each device has a different type of cable and connector. Normally you'd need a mess of adapters, splitters, and manual re-plugging to route audio from any source to any destination.

**MODROUTE replaces all of that.** It's a single box where:
- You plug in all your sources (mics, instruments, HDMI from a TV, digital audio, etc.)
- You plug in all your outputs (speakers, headphones, recording devices, network streams)
- Using an app on your phone/computer, you drag and drop to decide which input goes to which output
- It all happens in real-time with virtually zero delay

Think of it like a **smart power strip, but for audio** — except instead of just passing electricity through, it can mix, process, and route any audio signal to anywhere.

---

## 2. Audio Basics — Sound as Numbers

### What is "digital audio"?

Sound is vibration in the air — a continuous wave. To work with it in a computer or digital device, we need to convert it to numbers. This process is called **sampling**.

### Sample Rate (measured in kHz)

This is how many times per second we measure the sound wave. More measurements = more accurate reproduction.

| Sample Rate | What it means | Used for |
|---|---|---|
| **44.1 kHz** | 44,100 measurements per second | CD quality, most music |
| **48 kHz** | 48,000 measurements per second | Video, broadcast, film |
| **96 kHz** | 96,000 measurements per second | High-quality studio recording |
| **192 kHz** | 192,000 measurements per second | High-end studio, audiophile |
| **384 kHz** | 384,000 measurements per second | Ultra-high-end, modern mastering |

**MODROUTE targets 384 kHz** — this is what top modern studios work with.

### Bit Depth (measured in bits)

This is how precisely we measure each sample. More bits = finer detail, wider range between the quietest and loudest sound you can capture.

| Bit Depth | Dynamic Range | Used for |
|---|---|---|
| **16-bit** | 96 dB | CD quality |
| **24-bit** | 144 dB | Professional standard (most studio gear) |
| **32-bit** | 192 dB | Modern top-tier; virtually unlimited headroom |

**MODROUTE targets 32-bit** — this gives engineers maximum headroom. "Headroom" means even if you accidentally record something too loud, you won't get distortion. With 32-bit, it's nearly impossible to clip.

### Latency (measured in milliseconds)

The delay between when sound enters the device and when it comes out the other side. For live performance, this must be extremely low — a singer hearing their own voice with a 20ms delay would find it very disorienting.

| Latency | Perception |
|---|---|
| **< 1 ms** | Undetectable — feels instant (MODROUTE's FPGA target) |
| **5-10 ms** | Acceptable for most monitoring |
| **> 20 ms** | Noticeable echo, problematic for live use |

---

## 3. Connectors — How Things Plug In

These are the physical plugs and sockets you see on audio equipment. MODROUTE supports all the common ones via swappable modules.

### XLR (the big round 3-pin connector)

```
    ┌─────────┐
    │  ●   ●  │    3 pins: Ground, Hot (+), Cold (-)
    │    ●    │    "Balanced" signal — rejects interference
    └─────────┘
```

- **Used for:** Professional microphones, studio monitors, PA systems
- **Why it's good:** The balanced design cancels out electrical buzz and hum, even over long cable runs (50+ meters)
- **On MODROUTE:** Available via the **MIC/LINE XLR module**

### TRS / 6.3mm Jack (the big headphone-style plug)

```
    ┌──┬──┬──────────
    │T │R │  S         T = Tip, R = Ring, S = Sleeve
    └──┴──┴──────────
```

- **TRS** stands for Tip-Ring-Sleeve — the three sections of the plug
- **Used for:** Instruments (guitar, keyboard), headphones, studio monitors
- Can carry **balanced mono** (like XLR) or **unbalanced stereo**
- **On MODROUTE:** Available via the **AUX I/O module**

### 3.5mm / AUX (the small headphone plug)

- Same design as TRS but smaller
- **Used for:** Consumer headphones, phone audio, laptops
- **On MODROUTE:** Used on the WM8731 codec board in the Proof of Concept

### RCA / Cinch (the red and white plugs)

```
    ┌───┐  ┌───┐
    │ ○ │  │ ○ │     Red = Right channel
    │ R │  │ W │     White = Left channel
    └───┘  └───┘
```

- **Used for:** HiFi systems, turntables, older CD players, TVs
- **Unbalanced** — more susceptible to interference than XLR
- **On MODROUTE:** Supported via adapters in PoC, dedicated module in production

### HDMI (the flat plug on your TV)

- Primarily known for video, but **HDMI also carries up to 32 channels of audio**
- **ARC** (Audio Return Channel) lets your TV send audio back to a sound system
- **eARC** is the newer version with higher quality (up to 32-bit/384kHz)
- **On MODROUTE:** The **HDMI Audio module** extracts the audio from the HDMI signal

### TOSLINK / Optical (the glowing red plug)

```
    ┌─────┐
    │ ▣   │    Sends audio as pulses of light through a fiber optic cable
    └─────┘
```

- **Used for:** TVs, CD players, DAT recorders, soundbars
- **Advantage:** Completely immune to electrical interference (it's light, not electricity)
- **Limitation:** Maxes out at about 96kHz stereo or 48kHz surround
- **On MODROUTE:** Available via the **SPDIF/TOSLINK module**

### S/PDIF Coaxial (looks like an RCA plug, usually orange)

- Same digital audio format as TOSLINK, but sent over a copper cable with an RCA connector
- Slightly more reliable than optical for longer distances
- **On MODROUTE:** Same module as TOSLINK

### AES/EBU (looks like XLR but carries digital audio)

- The **professional** version of S/PDIF
- Uses the same XLR connector, but the signal inside is digital, not analog
- **110Ω impedance** (a technical spec for the cable — means you need proper AES cables)
- Supports higher sample rates (up to 384kHz)
- **On MODROUTE:** Available via the **DIGITAL AES/EBU module**

### BNC (the twist-lock connector)

- **Used for:** Word Clock synchronization — a timing signal that keeps multiple digital devices in sync
- Without proper sync, digital audio can click, pop, or glitch
- **On MODROUTE:** On the AES/EBU module for clock sync

---

## 4. Audio Formats — Analog vs. Digital

### Analog Audio

The original sound wave, represented as a continuously varying electrical voltage in a cable. This is what comes from a microphone or goes to a speaker.

```
Voltage
  +  ╱╲    ╱╲
    ╱  ╲  ╱  ╲     ← A smooth, continuous wave
  ─╱────╲╱────╲─── Time
  -
```

- **Advantage:** Direct, no conversion needed for speakers/mics
- **Disadvantage:** Picks up interference (buzz, hum) over long cables

### Digital Audio

The sound wave converted to a stream of numbers (0s and 1s). This is what S/PDIF, AES/EBU, HDMI, and USB carry.

```
Level
  █ █   █ █ █
  █ █ █ █ █ █ █    ← Discrete "steps" — samples
  █ █ █ █ █ █ █
  ─────────────── Time
```

- **Advantage:** Perfect copies, no degradation, can be processed by computers
- **Disadvantage:** Needs conversion to/from analog (ADC/DAC)

### PCM (Pulse Code Modulation)

The standard way digital audio is stored and transmitted. When we say "32-bit/384kHz" — that's PCM. It's simply the list of sample values.

### DSD (Direct Stream Digital)

An alternative to PCM used by some audiophile formats (SACD). Instead of multi-bit samples, it uses a stream of single-bit values at very high speed (2.8 MHz and above). MODROUTE's stretch goal includes DSD support at 768kHz.

---

## 5. The Brain — FPGA & SoC Explained

### What is an FPGA?

**FPGA** = Field-Programmable Gate Array

Think of a normal computer chip (CPU) as a general-purpose worker who reads instructions one by one. An FPGA is different — it's like a **reconfigurable circuit board** where you literally design the wiring to create a custom chip that does exactly one thing, but does it incredibly fast and simultaneously.

```
CPU (like your laptop):                FPGA:
┌──────────────┐                 ┌──────────────────────┐
│ Instruction 1│→ execute        │ ┌──┐ ┌──┐ ┌──┐ ┌──┐ │
│ Instruction 2│→ execute        │ │A1│→│A2│→│A3│→│A4│ │ All happen
│ Instruction 3│→ execute        │ └──┘ └──┘ └──┘ └──┘ │ at the
│ Instruction 4│→ execute        │ ┌──┐ ┌──┐ ┌──┐ ┌──┐ │ SAME TIME
│   (one by one)                 │ │B1│→│B2│→│B3│→│B4│ │ (parallel)
└──────────────┘                 │ └──┘ └──┘ └──┘ └──┘ │
                                 └──────────────────────┘
```

**Why MODROUTE uses an FPGA:**
- Audio routing must be FAST (< 1ms) — an FPGA processes all channels simultaneously, not one after another
- It can handle 64 audio channels at once without breaking a sweat
- A regular CPU would introduce too much delay for live audio

### What is a SoC?

**SoC** = System on a Chip

It means both the FPGA and a regular CPU are on the **same chip**. The FPGA handles the fast audio work, and the CPU runs Linux, the web interface, and the recording software.

### Intel Cyclone V (the specific chip MODROUTE uses)

| Part | What it does |
|---|---|
| **FPGA Fabric** (110,000 Logic Elements) | The reconfigurable circuit — runs the audio routing crossbar |
| **ARM Cortex-A9** (Dual-Core, 800 MHz) | A regular CPU — runs Linux, the app, recording |
| **HPS-FPGA Bridge** | A high-speed highway between the two halves |
| **1 GB DDR3 RAM** | Memory for the CPU side |

### Terasic DE10-Nano (the development board)

This is a ready-made circuit board (~210€) that has the Cyclone V chip already soldered on, with connectors for power, HDMI, USB, Ethernet, and GPIO pins. It's used for the **Proof of Concept** — the final product would have a custom-designed board.

---

## 6. Audio Chips — ADC, DAC, Preamps

### ADC — Analog-to-Digital Converter

Converts analog audio (voltage from a microphone or instrument) into digital numbers that the FPGA can process.

```
Microphone → [analog voltage] → ADC → [digital numbers] → FPGA
```

**MODROUTE uses:** AKM AK5578 — an 8-channel, 32-bit ADC from the Japanese company Asahi Kasei Microdevices. This is the same class of chip used in high-end mixing consoles.

### DAC — Digital-to-Analog Converter

The reverse of ADC — converts digital numbers back into analog voltage to drive speakers or headphones.

```
FPGA → [digital numbers] → DAC → [analog voltage] → Speakers
```

**MODROUTE uses:** AKM AK4499 or ESS ES9038PRO — flagship 32-bit DACs known for extremely low noise and distortion.

### Microphone Preamp

Microphones output a very weak signal (a few millivolts). A **preamp** boosts this tiny signal to a usable level before it reaches the ADC.

```
Mic signal: ~~~~ (tiny, ~2mV)
     ↓
Preamp amplifies it
     ↓
Line signal: ████ (strong, ~1V)
     ↓
ADC converts it to digital
```

**MODROUTE uses:** THAT 1512 — a chip-based preamp design from THAT Corporation, used in Midas and Behringer consoles. "Midas-class" refers to this lineage. Key specs:
- Very low noise (your recording is clean, not hissy)
- Very low distortion (the sound isn't colored or warped)
- High gain range (can handle quiet whispers and loud screams)

### Phantom Power (+48V)

Condenser microphones (the high-quality studio kind) need electrical power to operate. Unlike dynamic mics (like a Shure SM58), they can't generate their own signal without it.

**Phantom power** sends +48 volts DC up the same XLR cable alongside the audio signal. The microphone uses this power; other equipment ignores it safely. MODROUTE provides per-channel switchable phantom power.

### WM8731 (PoC codec)

A simple, inexpensive audio chip (~15€) used in the Proof of Concept. It has:
- 1 stereo input (Line In)
- 1 stereo output (Line Out + Headphone)
- 24-bit, 96kHz maximum

This is **not** the production chip — it's just for proving the FPGA audio path works. The production version uses the much better AK5578/AK4499 chips.

### OPA1612 (line driver/receiver)

A high-quality analog amplifier chip from Texas Instruments. Used in the AUX I/O module to send balanced audio signals cleanly over cables. "Balanced" means the signal is sent twice (inverted) so interference can be mathematically cancelled out at the receiver — resulting in a clean signal.

---

## 7. Internal Communication — How Parts Talk

### I2S (Inter-IC Sound)

The standard way audio chips talk to CPUs and FPGAs. It's a set of wires that carry:

```
BCLK  ─── ⎍⎍⎍⎍⎍⎍⎍⎍ ──→   Bit Clock: timing pulses (like a metronome)
LRCLK ─── ⎍___⎍___  ──→   Left/Right Clock: which speaker channel is active
DATA  ─── 10110010  ──→   The actual audio sample values
MCLK  ─── ⎍⎍⎍⎍⎍⎍⎍⎍ ──→   Master Clock: overall timing reference
```

**TDM** (Time Division Multiplexing) is an extension of I2S that sends **multiple channels** on one wire by taking turns — channel 1 data, then channel 2, then channel 3, etc., all within one clock cycle. MODROUTE can carry up to 32 channels per I2S/TDM link.

### I2C (Inter-Integrated Circuit)

A slow but simple 2-wire communication bus for **control and configuration** (not audio). Used to:
- Read module identification EEPROMs (so the core knows which module is plugged in)
- Control OLED displays
- Configure audio chip settings (volume, sample rate, etc.)

### SPI (Serial Peripheral Interface)

A faster communication bus (4 wires) used for:
- High-speed configuration of modules
- Firmware updates to module microcontrollers
- Reading/writing settings quickly

### USB (Universal Serial Bus)

Used for:
- Connecting the MODROUTE to a computer as an audio interface (like any other USB audio device)
- The Behringer UMC404HD connects to the DE10-Nano via USB in the Proof of Concept
- Connecting external storage drives for recording

### Ethernet / RJ45

The same network cable you use for internet. MODROUTE uses it for:
- Connecting to your network so the app can control it
- Streaming audio over the network (Dante/AES67)
- Power over Ethernet (PoE) — sending electrical power through the network cable

---

## 8. Software — What Runs on the Device

### Linux (Operating System)

The same open-source OS that runs on Android phones, web servers, and the International Space Station. On MODROUTE, a stripped-down version (Buildroot or Debian) runs on the ARM CPU and handles:
- Network connectivity
- Web server for the control UI
- File management for recordings
- Device drivers

**Linux does NOT touch the audio path** — all real-time audio stays on the FPGA side to avoid delays.

### JACK2 / PipeWire (Audio Server)

Software that manages audio connections on the Linux side. Think of it as a "virtual cable plugin board" inside the software:
- Routes audio between software applications
- Provides a backup audio path if the FPGA path isn't available
- Used for recording, plugin processing, and network streaming

### The Control App ("MODROUTE Manager")

A visual application — like the Ubiquiti UniFi app — that lets you:
- See all connected modules and their status
- Drag and drop routing connections in a matrix view
- Monitor audio levels in real-time
- Save and recall presets
- Update firmware

Built with web technologies (React) wrapped in a native app (Tauri) so it runs on **Linux, Windows, and Android** from one codebase.

### mDNS / Avahi (Auto-Discovery)

When you plug MODROUTE into your network, the app finds it automatically without you typing any IP address. Same technology that lets you find a printer on your network without configuration. The device appears as `modroute.local`.

---

## 9. Networking — How It Connects

### Dante

A proprietary audio-over-network protocol made by Australian company Audinate. It sends professional audio over standard Ethernet cables. Used in concert halls, broadcast studios, and houses of worship worldwide.
- Low latency (as low as 0.15ms on a local network)
- Hundreds of channels over one cable
- Requires a Dante chip on each device (licensed, ~$30-50 per chip)

### AES67

An open standard for audio-over-IP that's compatible with Dante. Think of it as "the open-source version" — different manufacturers' equipment can talk to each other.

### PoE (Power over Ethernet)

Sends electrical power (up to 30W with PoE+) through the same Ethernet cable that carries data. Useful for remote module units that only need one cable for both network and power.

---

## 10. Displays & User Interface

### Module OLED Displays

Each swappable module has a small OLED screen (128×64 pixels) using the **SSD1306** chip. It shows:

```
┌────────────────────┐
│ CH 1-4: ACTIVE     │ ← Module status
│ ▮▮▮▮▮▮░░░░ -12 dB │ ← Audio level meter
│ ▮▮▮░░░░░░░ -24 dB │
│ PHANTOM: ON  48V   │ ← Feature status
└────────────────────┘
```

**OLED** (Organic Light-Emitting Diode) means each pixel produces its own light — no backlight needed. This gives true blacks, viewing from any angle, and very low power consumption.

### Central Color LCD

A larger display (3.5"–5", 800×480 pixels) in the center of the unit showing:
- The routing matrix (which input goes where)
- System status
- Alert notifications
- Connected module topology

---

## 11. Power & Electrical Basics

### Voltage Rails

MODROUTE needs several different voltages internally:

| Voltage | What uses it |
|---|---|
| **+48V DC** | Phantom power for condenser microphones |
| **+5V DC** | FPGA board, OLED displays, USB devices |
| **+3.3V DC** | Audio chips, logic ICs, I2C/SPI buses |

The internal **PSU** (Power Supply Unit) takes mains power (230V AC in Europe) and converts it to these voltages. A Mean Well enclosed module (~20€) or custom SMPS (Switch-Mode Power Supply) is used.

### Total Power Budget

The entire MODROUTE system with 6 modules consumes about **25 Watts** — less than a laptop. A regular power cable is more than sufficient.

### Impedance (Ω)

You'll see "110Ω" for AES/EBU cables and "75Ω" for S/PDIF coaxial. This is the electrical resistance characteristic of the cable. Using the wrong impedance cable causes signal reflections that corrupt the digital audio. Always use the correct cable type.

### Balanced vs. Unbalanced

| Type | Wires | Interference rejection | Used by |
|---|---|---|---|
| **Unbalanced** | 2 (signal + ground) | Poor — picks up hum | RCA, 3.5mm, guitar cables |
| **Balanced** | 3 (hot + cold + ground) | Excellent — cancels interference | XLR, TRS |

Balanced connections send the signal twice — once normal, once inverted. At the receiving end, the inverted copy is flipped back and added to the normal one. Any interference that was picked up along the cable gets cancelled out.

---

## 12. Glossary — Quick Reference

| Term | Meaning |
|---|---|
| **ADC** | Analog-to-Digital Converter — turns sound waves into numbers |
| **AES/EBU** | Professional digital audio standard using XLR connectors |
| **AES67** | Open standard for audio over IP networks |
| **ARC/eARC** | Audio Return Channel — lets HDMI send audio backward |
| **Backplane** | The internal connector board that modules plug into |
| **Balanced** | A 3-wire audio connection that rejects interference |
| **Bit Depth** | How precisely each audio sample is measured (16/24/32 bit) |
| **BNC** | Twist-lock connector used for Word Clock sync |
| **Class-Compliant** | USB audio device that works without special drivers |
| **Crossbar** | A routing matrix that can connect any input to any output |
| **DAC** | Digital-to-Analog Converter — turns numbers back into sound |
| **Dante** | Commercial audio-over-network protocol by Audinate |
| **DSD** | Direct Stream Digital — alternative to PCM, used on SACD |
| **DSP** | Digital Signal Processing — EQ, compression, reverb, etc. |
| **FPGA** | Reconfigurable hardware chip — processes audio with <1ms delay |
| **GPIO** | General Purpose Input/Output — physical pins for connecting chips |
| **Headroom** | Safety margin before audio clips/distorts |
| **Hot-swap** | Plugging/unplugging modules while the device is running |
| **I2C** | Simple 2-wire control bus for configuration |
| **I2S** | Audio data bus between chips (clock + data signals) |
| **Impedance** | Electrical resistance of a cable (measured in Ohms/Ω) |
| **Latency** | Delay between input and output |
| **Logic Elements** | Building blocks inside an FPGA (more = bigger designs possible) |
| **mDNS** | Automatic network discovery (finds devices without IP config) |
| **OLED** | Self-lit display technology with perfect blacks |
| **PCM** | Pulse Code Modulation — standard digital audio format |
| **Phantom Power** | +48V sent through XLR cables to power condenser mics |
| **PoE** | Power over Ethernet — power + data over one cable |
| **Preamp** | Amplifier that boosts weak microphone signals |
| **PSU** | Power Supply Unit |
| **RCA** | Red/white connectors used on consumer HiFi equipment |
| **Sample Rate** | How many times per second audio is measured (in kHz) |
| **SoC** | System on a Chip — FPGA + CPU on one chip |
| **S/PDIF** | Consumer digital audio (coax or optical) |
| **SPI** | Fast 4-wire control bus for configuration |
| **TDM** | Time Division Multiplexing — multiple channels on one I2S wire |
| **THD+N** | Total Harmonic Distortion + Noise — lower is cleaner |
| **TOSLINK** | Optical fiber connector for S/PDIF digital audio |
| **TRS** | Tip-Ring-Sleeve — the 6.3mm "jack" connector |
| **Word Clock** | Master timing signal to sync multiple digital devices |
| **XLR** | Professional 3-pin balanced audio connector |
| **XMOS** | Microcontroller brand specialized in USB audio interfaces |
