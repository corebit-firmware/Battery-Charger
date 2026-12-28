# Modbus RTU Interface

- **Physical:** RS-485 on USART1, direction pin driven high only while transmitting.
- **Role:** slave, ID `0x01` (macro `SLAVE_ID`).
- **Supported functions:** `0x03` Read Holding Registers, `0x06` Write Single Register.
- **CRC:** Modbus CRC-16 (poly `0xA001`), low byte first.
- **Receive framing:** the firmware collects **8 bytes** and then processes them as one request.

Register numbers below are shown as Modbus addresses (4xxxx) with the zero-based protocol offset.

## Register map

| Address | Offset | Name | Scale / meaning |
|---|---|---|---|
| 40001 | 0 | Charger ON/OFF | **Writable.** 1 = enabled, 0 = stopped (also set to 0 when a protection trip occurs) |
| 40002 | 1 | AC voltage | Volts, integer |
| 40003 | 2 | Output (battery) voltage | Value × 0.1 V |
| 40004 | 3 | SMPS voltage | Value × 0.1 V |
| 40005 | 4 | Battery current polarity | 0 = positive, 1 = negative |
| 40006 | 5 | Battery current | Value × 0.1 A (magnitude) |
| 40007 | 6 | SMPS current polarity | 0 = positive, 1 = negative |
| 40008 | 7 | SMPS current | Value × 0.1 A (magnitude) |
| 40009 | 8 | Over-voltage flag | 1 = filtered voltage above OV limit |
| 40010 | 9 | Battery over-current flag | 1 = above limit |
| 40011 | 10 | SMPS over-current flag | 1 = above limit |
| 40012 | 11 | Under-voltage flag | 1 = below limit |
| 40013 | 12 | Charge state | In Auto: 1 = CC, 0 = CV. In Manual: state of the Float/Boost switch |
| 40014 | 13 | Mode | 0 = Auto, 1 = Manual |
| 40015 | 14 | Firing percentage | Integer percent of conduction |
| 40016 – 40022 | 15 – 21 | Fuse-board status | 1 = fault, 0 = OK (inverted from the board's raw '1' = healthy) |
| 40023 – 40024 | 22 – 23 | Reserved | Always 0 |
| 40025 | 24 | ON/OFF mirror | Mirrors register 40001 |

## Behaviour

- **Read (`0x03`):** valid when `start ≤ 25` and `start + count ≤ 100`. Anything else returns exception `0x02`.
- **Write (`0x06`):** only address `0x0000` is accepted. Values 0 and 1 are applied. Other addresses return exception `0x02`.
- **Unsupported functions:** exception `0x01`.
- **Bad CRC or wrong slave ID:** the frame is silently ignored.

## Example frames

| Action | Request | Response |
|---|---|---|
| Read 3 registers from 40002 | `01 03 00 01 00 03 54 0B` | `01 03 06 <6 data bytes> <CRC>` |
| Read all 25 registers | `01 03 00 00 00 19 84 00` | `01 03 32 <50 data bytes> <CRC>` |
| Turn charger ON | `01 06 00 00 00 01 48 0A` | Echo of the request |
| Turn charger OFF | `01 06 00 00 00 00 89 CA` | Echo of the request |
| Illegal address on write | any `06` to address ≠ 0 | `01 86 02 C0 F1` |

## Notes for integrators

- The scaled values use `0.1` units, so a register reading of `1275` means `127.5`.
- A tripped fault clears register 40001 to 0; the master must write 1 to restart. Check the fault flags first.
- See [CODE_REVIEW.md](CODE_REVIEW.md) for planned framing improvements (inter-frame timeout, variable-length requests, multi-register write).
