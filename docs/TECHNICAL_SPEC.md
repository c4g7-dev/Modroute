# MODROUTE — Technical Specification Summary

## Audio Specifications

| Parameter | Target |
|---|---|
| Sample Rate | Up to 384kHz (768kHz DSD stretch goal) |
| Bit Depth | 32-bit float / 32-bit integer |
| Routing Matrix | Up to 64×64 crosspoints |
| Latency (FPGA direct) | <1ms |
| Latency (USB/software path) | 5-15ms |
| THD+N (mic preamp) | <0.005% (Midas-class THAT 1512) |
| Dynamic Range | >120dB (32-bit ADC/DAC) |
| Phantom Power | +48V per XLR input (switchable) |
| Internal Bus | I2S (TDM), up to 32 channels per link |
| Clock System | Internal crystal + external Word Clock sync |

## Module Connector Specification (Backplane)

| Pin Group | Signals | Notes |
|---|---|---|
| Audio (I2S TDM) | BCLK, LRCLK, DATA×4, MCLK | Up to 32 channels per module |
| Control (I2C) | SDA, SCL | Module identification EEPROM + OLED |
| Control (SPI) | MOSI, MISO, CLK, CS | High-speed config/firmware to module |
| Power | +48V (phantom), +5V, +3.3V, GND×4 | Current-limited per slot |
| Module Detect | PRESENT#, TYPE[2:0] | Hot-swap detection |
| Extension | GPIO×4 | Custom use per module type |
| **Total pins** | **~40 pins** | DIN 41612 or custom card-edge connector |

## Supported Module Types

```
MODULE TYPE          INPUTS              OUTPUTS             NOTES
─────────────────────────────────────────────────────────────────────
MIC/LINE XLR         2-4× XLR Combo      —                   48V phantom, Midas preamps
AUX I/O              4× TRS in           4× TRS out          Balanced, +4dBu/-10dBV switch
DIGITAL AES/EBU      2× XLR AES3 in      2× XLR AES3 out    110Ω, up to 384kHz
SPDIF/TOSLINK        2× coax + 2× opt    2× coax + 2× opt   Consumer & pro levels
USB-C INTERFACE      USB audio in         USB audio out       Class-compliant, XMOS
ETHERNET/PoE         2× RJ45 Gig         2× RJ45 Gig        Built-in switch, PoE PSE
HDMI AUDIO           2× HDMI in          1× HDMI pass        ARC/eARC extraction
DANTE/AES67          1× RJ45             1× RJ45             Network audio, redundant
```

## Power Budget

| Component | Current (5V) | Power |
|---|---|---|
| FPGA SoC (Cyclone V) | 1.5A | 7.5W |
| DDR3 RAM | 0.3A | 1.5W |
| Central LCD display | 0.2A | 1.0W |
| Per module (avg) | 0.5A | 2.5W |
| Per module OLED | 0.02A | 0.1W |
| Phantom power (per ch) | — | 0.5W |
| **Total (6 modules)** | **~5A** | **~25W** |

Internal PSU: Mean Well 30-40W enclosed module, or custom SMPS.
