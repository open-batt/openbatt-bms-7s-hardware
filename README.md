# OpenBatt BMS 7S

![Hardware](https://img.shields.io/badge/Hardware-KiCAD-314CB0)
![Firmware](https://img.shields.io/badge/Firmware-STM32-03234B)
![License](https://img.shields.io/badge/License-MIT-7c5cbf)
![License](https://img.shields.io/badge/License-CERN--OHL--S--v2-7c5cbf)

OpenBatt BMS 7S is an **open-source battery management system** for 2 to 7 cell Li-ion and Li-Po battery packs. A fully integrated hardware and firmware solution for battery management and protection, providing:
- **Fuel gauge** - measure battery capacity, state of charge, and state of health
- **On-board learning** - an HPPC test measures each cell's model, and capacity is re-learned over time
- **Cell balancing** - keep multi-cell voltages in sync to prevent drift over time
- **Protection** - guard against overcharging, overdischarging, overheating, and short circuits
- **Communication** - talk to chargers, displays, microcontrollers, and other devices

<img src="images_videos/board_top.jpg" alt="BMS 7S top side with labels" width="100%" />
<img src="images_videos/board_bottom.jpg" alt="BMS 7S bottom side with labels" width="100%" />

## Rev C is out!
Schematic and layout updated for 25 A continuous current, with the Rev B issues fixed. See the [Rev C schematic](OpenBatt%20BMS%207S%20Schematic%20RevC.pdf) and the [production files](production/rev%20C/).

What changed from Rev B:
- 25 A continuous current: short-circuit trip raised from 20 A to 35 A, fuse raised from 25 A to 30 A
- Pre-charge FET rewired (common source, 12 V gate clamp, 300 Ω pre-charge resistor), no reverse leakage into the battery when the FETs are off
- FET enable latches: the FETs keep their state through an MCU reset (e.g. watchdog reset)
- Undervoltage lockout retuned to 5.4 V on / 5.0 V off, so 2 to 7 cells are supported
- Hardware overvoltage cut-off retuned to 31.7 V, TVS diodes with a stand-off voltage above a full 7-cell pack
- Board wakes up when a charger is connected
- Cell count set with solder jumpers JP1-JP5, printed on the silkscreen

For the Rev B results and known issues, see [Rev B Hardware Bring-up and Issues](OpenBatt%20BMS%207S%20RevB%20Hardware%20Bringup%20and%20Issues.pdf).

## Features

- **Li-ion / Li-Po batteries**
- **2-7 cells in series**
- **Cell voltage and pack current measurement** - 24-bit ADC
- **Firmware protections**
  - **Overvoltage and undervoltage**
  - **Overcurrent** - charge and discharge
  - **Overtemperature and undertemperature** - separate limits while charging
- **Hardware protections** - work without firmware
  - **Overcurrent and short circuit**
  - **Overvoltage and undervoltage**
  - **Fuse** - backup overcurrent protection
  - **TVS diodes** - voltage spike protection
- **On-board battery learning** - HPPC test figures out the model of your battery
- **State of Charge (SoC)** - per cell, 2RC model with extended Kalman filter
- **State of Health (SoH)** - capacity update over time
- **Temperature compensation** - battery model adjusts for cold and hot cells
- **SoC based passive cell balancing**
- **Host communication** - UART, I2C and CAN
- **Settings and learned battery model saved in EEPROM**

## Specifications

| Parameter | Value |
|-----------|-------|
| Cells | 2 to 7 in series |
| Pack voltage | 5 to 29.4 V (7 × 4.2 V), hardware cut-off 31.7 V |
| Max continuous current | 25 A (design target) |
| Short circuit trip | 35 A, hardware |
| Fuse protection | 30 A |
| Measurement | 24-bit ADC |
| Voltage accuracy | ±1 % (uncalibrated) |
| Current accuracy | ±1 % (uncalibrated) |
| Balancing current | up to 80 mA per cell |
| Connector to connector resistance | to be measured on Rev C (Rev B: 9.3 mΩ) |
| Consumption, running | 7 mA (Rev B) |
| Consumption, shutdown | below 2 µA (Rev B) |
| Operating temperature | -20 °C to +85 °C |
| SoC error in tests | average -0.1 % to +0.5 % (min -1.8 %, max +2.8 %) |
| Dimensions | 68.4 × 52.4 mm |
| Weight | 26 g (Rev B) |
| Open source | 100 % |

## Overview

The BMS 7S and the battery are designed to be a single, inseparable unit. Ideally, they are
connected on the first day of the battery's life and stay throughout its entire lifetime.
This way, the BMS 7S learns the battery's characteristics over time and continuously tracks
its state of health and other parameters.

It protects the battery from overcurrent, overvoltage, undervoltage and temperature conditions, and
balances cells to maximize pack lifetime. State of charge estimation tells you accurately how
much energy you have left, while long-term health monitoring tells you when it's time to
replace the battery.

The battery communicates with the host system via UART and I2C, using a custom binary protocol for configuration, calibration, data logging, and bootloader entry. Over CAN bus it broadcasts its status and takes commands. Through the BMS 7S, the battery can:
- Give energy to the system (discharge)
- Take energy from the system (charge)

The BMS 7S can be easily described with the following block diagram:

<p align="center">
  <img src="images_videos/block_diagram.png" alt="BMS 7S block diagram" width="100%" />
  <br/><i>BMS 7S block diagram</i>
</p>

## Related repositories

[OpenBatt BMS Firmware](https://github.com/open-batt/openbatt-bms-firmware)  
[OpenBatt Cycler 200](https://github.com/open-batt/openbatt-cycler-200)  
[OpenBatt Load 600](https://github.com/open-batt/openbatt-load-600-hardware)  
[OpenBatt Studio](https://github.com/open-batt/openbatt-studio)

## ⚠️ Status: Work in progress

| Module | Status |
|--------|--------|
| Schematics & PCB Layout Rev A | ✅ Done |
| Rev A Tested | ✅ Done |
| Schematics & PCB Layout Rev B | ✅ Done |
| Rev B Tested | ✅ Done |
| Schematics & PCB Layout Rev C | ✅ Done |
| Rev C Tested | 🚧 In progress |
| Documentation & Final Release | 🚧 In progress |

## License

OpenBatt BMS 7S is licensed under the MIT license and CERN OHL-S v2.

Check [openbatt.dev](https://openbatt.dev) for more!

## ❤️ Funding

This project is funded through [NGI0 Commons Fund](https://nlnet.nl/commonsfund), a fund established by [NLnet](https://nlnet.nl) with financial support from the European Commission's [Next Generation Internet](https://ngi.eu) program. 

[<img src="https://nlnet.nl/logo/banner.png" alt="NLnet foundation logo" width="20%" />](https://nlnet.nl)
[<img src="https://nlnet.nl/image/logos/NGI0_tag.svg" alt="NGI Zero Logo" width="20%" />](https://nlnet.nl/commonsfund)

We are very grateful to the NLnet team for helping us on our path, and we encourage you too to apply and get funds to build your project! 🚀
Learn more at the [NLnet project page](https://nlnet.nl/project/OpenBMS).
