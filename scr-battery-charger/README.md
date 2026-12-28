# SCR Phase-Controlled Battery Charger Firmware (STM32)

Firmware for a thyristor (SCR) phase-controlled battery charger running on an STM32 microcontroller (STM32 HAL).
It regulates charging in **constant-current (CC)** and **constant-voltage (CV)** modes, with automatic **boost → finishing → float** staging,
closed-loop PID control, protection trips, field calibration through a Nextion HMI, and a Modbus RTU interface over RS-485.

> **Status:** prototype / reference implementation. Not certified for use on real batteries or mains-connected hardware without independent safety review.

---

## Features

| Area | What it does |
|---|---|
| Power control | Zero-crossing detection (rising + falling edges) drives two timers that fire SCRs at a computed firing (alpha) angle |
| Charge profile | CC / CV control with Auto and Manual modes, Boost and Float selection, automatic float-to-boost changeover on load current |
| Control | Three PID loops (current, voltage, no-load voltage) with ramping, slew-rate limiting and bumpless CC↔CV handover |
| Sensing | 7-channel DMA ADC: battery voltage, supply (SMPS) voltage, AC voltage, battery current, SMPS current, 2 potentiometers; averaging, EMA filtering, piecewise-linear calibration |
| Protection | Over-voltage, over-current (battery and SMPS), under-voltage, each with configurable trip delay and latched fault reporting; fuse-board status input |
| Calibration | On-device calibration menu on a Nextion display; parameters stored in external I²C EEPROM (AT24C32) |
| Communication | Modbus RTU slave (functions 0x03 and 0x06) on RS-485, Nextion display on UART, fuse board on UART |
| Variants | Hardware jumpers select a charger profile (current limits, offsets, handover limits) |

## Architecture at a glance

```mermaid
flowchart LR
    AC[AC supply] --> ZCD[Zero-cross detect]
    ZCD -->|EXTI| MCU[(STM32)]
    SENS[Voltage / current sensing] -->|7ch ADC + DMA| MCU
    POT[Potentiometers] -->|ADC| MCU
    MCU -->|TIM1 / TIM2 gate pulses| SCR[SCR bridge]
    SCR --> BAT[Battery]
    MCU <-->|I2C| EE[(EEPROM)]
    MCU <-->|UART3| HMI[Nextion HMI]
    MCU <-->|UART2| FUSE[Fuse board]
    MCU <-->|UART1 + RS485| MB[Modbus master / SCADA]
```

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for the execution model and data flow.

## Documentation

| Document | Contents |
|---|---|
| [ARCHITECTURE.md](docs/ARCHITECTURE.md) | Execution model, interrupts, data flow, module map |
| [CONTROL_STRATEGY.md](docs/CONTROL_STRATEGY.md) | CC/CV state machine, PID handover, firing-angle generation |
| [HARDWARE.md](docs/HARDWARE.md) | Peripherals, ADC channel map, serial links, jumper profiles |
| [MODBUS_MAP.md](docs/MODBUS_MAP.md) | Register map, framing, exceptions, example frames |
| [CALIBRATION_EEPROM.md](docs/CALIBRATION_EEPROM.md) | Calibration flow, EEPROM page layout, command table |
| [SAFETY_FAULTS.md](docs/SAFETY_FAULTS.md) | Protection logic, trip timers, fault priority |
| [CODE_REVIEW.md](docs/CODE_REVIEW.md) | Known issues and improvement roadmap |
| [PUBLISHING_CHECKLIST.md](docs/PUBLISHING_CHECKLIST.md) | Steps to take before making the repo public |

## Repository layout

```
.
├── Core/
│   ├── Inc/            # main.h, peripheral headers (CubeMX generated)
│   └── Src/            # main.c and peripheral sources
├── docs/               # documentation (this folder)
├── images/             # block diagrams, wiring photos, scope captures
└── .github/workflows/  # static analysis CI
```

## Build

1. Open the project in **STM32CubeIDE** (or regenerate from the `.ioc` file in CubeMX).
2. Build with the default Debug or Release configuration.
3. Flash with ST-LINK.

Toolchain: `arm-none-eabi-gcc`, STM32Cube HAL. *(Add your exact MCU part number and CubeIDE version here.)*

## Hardware

- STM32 microcontroller (add exact part number)
- SCR power stage with zero-crossing detector
- Hall-effect current sensors (battery and SMPS side)
- AT24C32 I²C EEPROM
- Nextion HMI display
- RS-485 transceiver with direction control
- Fuse-status board over UART

Details in [`docs/HARDWARE.md`](docs/HARDWARE.md).

## Results

*Fill this in with your own measured data before publishing. Numbers make a portfolio credible.*

| Metric | Result |
|---|---|
| Current regulation accuracy | _TBD_ |
| Voltage regulation accuracy | _TBD_ |
| CC→CV handover overshoot | _TBD_ |
| Control loop period | _TBD_ |
| Modbus response time | _TBD_ |

Add oscilloscope captures of the gate pulses and the charge curve under `images/`.

## Limitations

See [`docs/CODE_REVIEW.md`](docs/CODE_REVIEW.md). This firmware is a learning and demonstration project.

## License

*Choose a license (for example MIT or Apache-2.0) and add a `LICENSE` file. ST HAL/CubeMX files keep their own license headers.*
