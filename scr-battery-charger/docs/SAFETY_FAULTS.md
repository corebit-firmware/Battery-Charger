# Protection and Fault Handling

Protection runs in the main loop (`f_Safety_trip_sensing`), plus the fuse-status check.

## Trip conditions

| Fault | Measured value | Limit | Delay | Latched |
|---|---|---|---|---|
| Battery over-voltage (OV) | `gV_DC` | `gVDC_Over_Voltage_limit` | `gVDC_Over_Voltage_trip_delay` ms | Yes |
| Battery over-current (OC) | `gC_CT1` | `gVDC_Over_Current_limit` | `gVDC_Over_Current_trip_delay` ms | Yes |
| SMPS over-current | `gC_CT2` | `gSVDC_Over_Current_limit` | `gSVDC_Over_Current_trip_delay` ms | Yes |
| Under-voltage (UV) | filtered voltage | `gVDC_Under_Voltage_limit` | n/a (status only) | No |
| AC supply low | `gV_AC` | `AC_ON_THRESHOLD` | n/a | Gates `gSystem_start_flg` |

### Trip timer logic

When a measurement exceeds its limit, the first tick is stored. The fault trips only if the condition persists for the whole delay. If the value returns below the limit, the timer resets.

On trip:
1. `gHoldingRegisters[0]` (charger enable) is cleared.
2. The control loop trigger is cleared, so the PID stops running.
3. A latched flag is set, which determines the reported fault.

The charger stays off until a Modbus master writes `1` to register 40001.

## Fault display priority

| Priority | Status string |
|---|---|
| 1 | `OV` |
| 2 | `OC` |
| 3 | `SMPS OC` |
| 4 | `UV` (non-latching) |
| 5 | `OK` |

## Fuse board

USART2 receives a frame of status characters from a separate fuse-monitor board. `f_Fuse_Faults_check()` inspects specific character positions (battery output left/right, and others). If all fuses report healthy, the control loop is enabled. Fault branches also appear in the code with the shutdown actions disabled in this version (see [CODE_REVIEW.md](CODE_REVIEW.md)).

## Limits and delays

Each trip limit and delay is a variable with a range check, adjustable from the calibration menu and stored in EEPROM. After you decide your own values, record them here with the reasoning (battery chemistry, sensor accuracy, power stage rating).

## Hardening ideas

- Add an independent hardware watchdog (IWDG).
- Add a hardware over-current/over-voltage cut-off that does not rely on firmware.
- Add a latched-fault clear command and fault log in EEPROM.
- Detect ADC or sensor failure (out-of-range or stuck readings).
