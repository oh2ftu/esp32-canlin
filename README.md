# Esp32-2can2lin

An ESP32-C6 board with two CAN and two LIN buses for 12 V automotive use. The board is 100 × 60 mm with four layers, designed in KiCad 9.

![3D render of the board](docs/board-3d.png)

> **Version 1.3 (12/2026). This version has not been manufactured or tested yet.**

## Features

- ESP32-C6-WROOM-1-N8: Wi-Fi, Bluetooth LE and 802.15.4
- 2 × CAN (TCAN1043A-Q1) with switch-selectable termination
- 2 × LIN (TJA1021BT)
- 2 × 12 V inputs that can wake the ESP32
- Current and voltage monitoring (INA237), temperature and humidity (SHT40)
- Supply protection: fuse, surge suppressor and reverse-polarity protection
- USB-C for programming
- Calculated sleep current about 0.17 mA, excluding LED D8 and external devices

## Documentation

| File | Contents |
|---|---|
| [docs/hardware.md](docs/hardware.md) | connectors, GPIOs, I/O expanders, power supply and sleep mode |
| [docs/manufacturing.md](docs/manufacturing.md) | manufacturing, assembly and checks before ordering |
| [docs/schematic.pdf](docs/schematic.pdf) | schematic |
| [F.Cu](docs/layers/F.Cu.pdf), [In1.Cu](docs/layers/In1.Cu.pdf), [In2.Cu](docs/layers/In2.Cu.pdf), [B.Cu](docs/layers/B.Cu.pdf), [top silkscreen](docs/layers/F.Silkscreen.pdf), [bottom silkscreen](docs/layers/B.Silkscreen.pdf), [top mask](docs/layers/F.Mask.pdf), [bottom mask](docs/layers/B.Mask.pdf) | board layers as PDF, 1:1 on A4, seen from the top; the bottom silkscreen is mirrored so that it reads correctly |
| [docs/bom.csv](docs/bom.csv) | bill of materials with LCSC part numbers |
| [enclosure/](enclosure/) | 3D-printable enclosure |
| [docs/board.step](docs/board.step) | 3D model of the board, for example for enclosure design |
| [Top view](docs/board-top.png), [bottom view](docs/board-bottom.png) | images |

## Opening the project

Open `esp32-canlincanlin.kicad_pro` in KiCad 9. The symbol and 3D model of the ESP32 module come from the Espressif library, which can be installed from KiCad's Plugin and Content Manager. The board also opens without it.

## License

Copyright (C) 2026 oh2ftu

This design is free: you can redistribute and modify it under the terms of version 3 of the GNU General Public License. The full text is in [LICENSE](LICENSE). SPDX identifier: `GPL-3.0-only`.

Symbols, footprints and 3D models from KiCad, Espressif and component manufacturers are covered by their own licenses.

## Disclaimer

This design is provided as is, without any warranty. The board has no automotive approval, and you use it in a vehicle at your own risk. Do not use it for safety-critical functions.
