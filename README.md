# CanScope — Open-Source CAN Bus Analyzer

> Personal Project · Open Source (MIT License)  
> Status: **VERIFIED** · KiCAD files fully available

---

## Overview

A compact, open-source CAN bus analyzer built entirely in KiCAD 8. Plug it into any CAN network, connect via USB-C, and decode frames in real time on your laptop. Designed as a low-cost alternative to expensive commercial tools for bench debugging and field diagnostics.

**All design files are public — fork it, build it, improve it.**

## Hardware

- **MCU**: STM32G0B1 (ARM Cortex-M0+, 64 MHz)
- **CAN Transceiver**: TCAN1042 (automotive-grade, AEC-Q100 Grade 1)
- **USB**: USB-C with STM32 native USB FS (no FTDI chip needed)
- **Connector**: OBD-II style screw terminal + 2-pin JST for bench use
- **Board**: 2-layer, 60mm × 40mm, hand-solderable 0402/SOT-23 components
- **Power**: Bus-powered via USB-C, 3.3V LDO, < 100mA draw

## Firmware

STM32 HAL-based firmware in C. Decodes standard and extended CAN frames at:
- 125 kbps, 250 kbps, 500 kbps, **1 Mbps**

Streams decoded frames as JSON over USB CDC (virtual serial port).

## Host Software

Python 3 host app reads the serial stream and displays:
- Frame ID, DLC, data bytes
- Bit timing statistics
- Export to `.csv` or `.asc` log format

```bash
pip install canscope
canscope --port /dev/ttyACM0 --bitrate 500000
```

## Simulation

SPICE validation performed in LTspice:
- Transceiver termination: 120Ω split termination confirmed flat impedance
- Signal reflection at 1 Mbps: reflected amplitude < 5% of drive level
- LDO startup and USB enumeration sequencing validated

## Files

```
canscope/
├── kicad/
│   ├── canscope.kicad_sch          # Full schematic
│   ├── canscope.kicad_pcb          # PCB layout
│   ├── canscope.kicad_pro
│   └── 3d/                         # 3D renders
├── fabrication/
│   ├── gerbers/                     # Production-ready Gerbers
│   ├── bom.csv                      # Mouser-compatible BOM
│   └── assembly/                    # Pick & place, CPL
├── firmware/
│   └── Core/Src/main.c              # STM32 HAL CAN decode
├── host/
│   └── canscope.py                  # Python host app
├── simulation/
│   └── termination_validation.asc
└── docs/
    ├── schematic.pdf                # Rendered schematic PDF
    ├── bringup_guide.md             # Step-by-step test procedure
    └── design_notes.md
```

## Build One

Gerbers are in `/fabrication/gerbers/`. Works great with JLCPCB or PCBWay at ~$5 for 5 boards. BOM sourced from Mouser, total component cost ~$12 per board.

## License

MIT — do whatever you want with it.

## Tools Used

`KiCAD 8` `STM32G0` `LTspice` `Python 3` `USB-C` `CAN 1Mbps` `TCAN1042`

---

*Star the repo if you find it useful!*
