# Calibration and EEPROM

Settings and calibration data are held in an external **AT24C32** I²C EEPROM (7-bit address `0x50`, 32-byte pages). They are edited from the Nextion HMI through UART3.

## Calibration flow

```mermaid
sequenceDiagram
    participant HMI as Nextion HMI
    participant FW as Firmware
    participant EE as EEPROM
    HMI->>FW: *$<command code>#
    FW->>FW: f_Cmd_Code_filter() looks up the command
    FW->>HMI: parameter name + current value
    Note over FW: gWaitingForValue = 1
    HMI->>FW: *$<new value>#
    FW->>FW: f_Calibration_DataHandler() validates the range
    FW->>EE: write one 32-byte page
    FW->>FW: update runtime variable
```

- Command codes in the `1100` range control the menu (cancel, enter calibration, show live display, exit).
- Parameter commands (`1110` – `1153`) select a value to change. The next frame is taken as the value.
- A value of `1111` is a reserved "reset to factory" request for several parameters.
- Each parameter has a **minimum/maximum range** in `CmdTable`; values outside it are rejected.

## Command groups

| Group | Contents |
|---|---|
| Main menu | Use defaults, potentiometer enable (manual/auto), battery reference voltage |
| Common settings | Firing angle, DC-link voltage, zero offsets for the two current sensors, battery/SMPS current, AC voltage, SMPS voltage, ramp step, trip limits and trip delays |
| Potentiometer limits | Voltage and current ranges for Auto and Manual modes |
| Tuning | Boost voltage window and the float-to-boost changeover current |

## EEPROM layout

Each parameter owns one 32-byte page. Addresses are spaced `0x20` apart, starting at `0x0020`:

| Region | Address range | Contents |
|---|---|---|
| Main menu | `0x0020` – `0x0080` | Default flag, battery voltage, potentiometer enables |
| Common settings | `0x00A0` – `0x02A0` | Calibration and protection parameters |
| Potentiometer limits | `0x02C0` – `0x03A0` | Auto/manual voltage and current limits |
| Tuning | `0x03C0` – `0x0400` | Boost window and changeover current |

An erased page reads `0xFF` in byte 0 and means "use the built-in default".

### Page formats

| Parameter type | Format |
|---|---|
| Boolean flag | Byte 0 = 0/1, rest `0xFF` |
| Offset-style calibration (voltage, SMPS current, AC) | Byte 0 = flag (`0x01` add, `0x02` subtract), byte 1 = `0x00`, bytes 2.. = ASCII decimal error value, NUL-terminated |
| Battery current scale | ASCII decimal scale factor starting at byte 0 |
| DC-link voltage calibration | Byte 0 = `0xCC` (valid marker), byte 1 = `0x07` (three gains valid), then three little-endian `float` gains |

## Voltage calibration table

The output voltage is converted from ADC counts through a table of `(counts, volts)` points using linear interpolation:

- `vdc_cal_table[]` holds the factory table.
- `ram_vdc_cal_table[]` is the working copy.
- `f_Apply_VDC_Scale()` rebuilds the working copy at boot, scaling selected points by three stored gains and re-spacing the points above the highest gain.
- Gains outside a sane window are ignored and revert to 1.0.

Replace the sample table with your own bench measurements. Record how you measured them in this file.

## Startup load order

1. Read the "default mode" page. If erased or set to default, skip loading everything else.
2. Load the DC-link gains (`f_VDC_EEPROM_Update`).
3. For each command in the table, read its page and skip erased pages.
4. Decode each value according to its page format and update the runtime variable.
