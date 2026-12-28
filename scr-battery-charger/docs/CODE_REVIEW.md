# Code Review and Roadmap

This is a candid list of issues found while documenting the firmware, ordered by importance. Treat it as the project's backlog.

## Safety and correctness

| # | Issue | Suggested fix |
|---|---|---|
| 1 | Fuse fault branches in `f_Fuse_Faults_check()` have their shutdown code commented out, so a fuse fault does not stop firing | Re-enable and test, using a single `Safety_Shutdown()` helper |
| 2 | Fault latches (`gFault_*_Latched`) are never cleared | Add an explicit clear/reset path with conditions |
| 3 | `f_PID_Compute()` integrates without a limit (no anti-windup) | Clamp the integral and the output; add back-calculation |
| 4 | `f_Cmd_Code_filter()` indexes `CmdTable[cmd]` before validating the command value | Bounds-check `cmd` first |
| 5 | UART2/UART3 receive buffers are 15 bytes, but the index is not bounds-checked | Check the index before writing, drop oversize frames |
| 6 | ADC averaging sums 99 samples but multiplies by `0.01` (the mean is 0.99×) | Use the actual sample count as the divisor |
| 7 | Modbus `0x06` echoes success even when the value is not 0 or 1 | Return exception `0x03` for illegal values |
| 8 | No watchdog | Enable IWDG and refresh it in the main loop |

## Architecture

| # | Issue | Suggested fix |
|---|---|---|
| 9 | One 3,000+ line `main.c` with global state | Split into modules: `control`, `adc_sense`, `protection`, `modbus`, `calibration`, `eeprom`, `hmi` |
| 10 | The entire ADC processing runs inside the DMA callback | Copy raw samples in the ISR, process in the main loop or a lower-priority task |
| 11 | Control loop and floating-point maths run in an ISR | Set a flag in the ISR, run the loop in the main loop on a fixed period, or measure the ISR time |
| 12 | `CmdTable` is indexed by command codes in the 1100s, producing a sparse array of about 1,150 entries | Use a dense table with a lookup, or an index offset |
| 13 | Blocking `HAL_Delay` calls in EEPROM and startup code (including multi-second delays) | Use non-blocking state machines or write only when values change |
| 14 | Blocking `HAL_UART_Transmit` (long timeouts) in the HMI and Modbus paths | Use interrupt or DMA transmit |

## Style

| # | Issue | Suggested fix |
|---|---|---|
| 15 | Magic numbers (thresholds, counts, angles) | Move to named constants or a config header |
| 16 | Macros with a trailing `;`, and `EEPROM_I2C_ADDR` defined as `0x50 << 1` without parentheses | Parenthesise macros; use `static inline` functions where possible |
| 17 | `f_PID_Compute2` is declared but not defined | Remove the declaration |
| 18 | Non-English comments and inconsistent headers | Rewrite comments in English; adopt Doxygen |
| 19 | Mixed naming (`f_`, `g`, `l` prefixes) | Choose one convention |
| 20 | Duplicate code in calibration handlers and mode-select branches | Factor shared logic into helpers |

## Testing roadmap

1. Extract pure logic (PID, calibration interpolation, Modbus parser, CRC, EEPROM page encode/decode) into hardware-independent files.
2. Add **Unity/Ceedling** unit tests that run on the PC.
3. Simulate the CC/CV state machine with a simple battery model (Python or C) and plot the charge curve.
4. Run the tests in GitHub Actions on every push.
5. Add hardware-in-the-loop notes with measured results.

## Documentation roadmap

- Add Doxygen comments to every public function.
- Add the schematic, a pin table and bench photos.
- Record measured results in the README.
