# Hardware Interface

## MCU peripherals used

| Peripheral | Purpose |
|---|---|
| ADC1 + DMA | 7-channel continuous acquisition of voltages, currents and setpoint potentiometers |
| TIM1 CH1 (PWM) | Gate pulse for one half-cycle of the AC supply |
| TIM2 CH1 (PWM) | Gate pulse for the other half-cycle |
| TIM16 | Periodic interrupt that runs the control loop and display timing |
| EXTI | Zero-cross detector, rising and falling edge inputs |
| I²C1 | AT24C32 EEPROM (calibration and settings) |
| USART1 | Modbus RTU over RS-485 (direction pin controls DE/RE) |
| USART2 | Fuse-status board link |
| USART3 | Nextion HMI link |
| GPIO | Mode switches, status LEDs, charger-variant selector jumpers, RS-485 direction |

## ADC channel map

DMA buffer index → measured signal:

| Index | Signal | ADC channel | Notes |
|---|---|---|---|
| 0 | Manual-mode voltage potentiometer | 1 | Also feeds the float voltage setpoint |
| 1 | Manual-mode current potentiometer | 2 | Maps to the current setpoint range |
| 2 | Battery charging current (CT1) | 8 | Zero offset + deadband + scale calibration |
| 3 | SMPS input current (CT2) | 9 | Zero offset + deadband + calibration |
| 4 | SMPS DC voltage | 5 | Calibrated |
| 5 | Battery / charger output voltage feedback | 6 | Piecewise-linear table calibration |
| 6 | AC voltage sense | 7 | Calibrated |

### Signal conditioning in firmware

1. **Block average:** sums consecutive samples, then scales to an average.
2. **Voltage:** converted through a piecewise-linear calibration table (`calibrate_adc_value`), with a floor below which the reading is forced to zero.
3. **Current:** `delta = zero_counts − measured_counts`, a deadband to hide noise, then `amps = delta × (1 / counts_per_amp)`, optionally scaled or offset by calibration data.
4. **Smoothing:** exponential moving average on the current channels, plus a second low-pass stage in the control loop.

## GPIO map

| Function | Pin | Direction |
|---|---|---|
| Boost mode LED | PC8 | Output |
| Float mode LED | PC7 | Output |
| Auto/Manual select | PC6 | Input |
| Float/Boost select | PB15 | Input |
| RS-485 driver enable | PB0 | Output (high = transmit) |
| Ah selector SW1, SW2 | GPIOA (see `main.h`) | Input |
| ZCD rising / falling | See `main.h` (`ZCD_RISING_Pin`, `ZCD_FALLING_Pin`) | EXTI |

## Serial links

| Port | Link | Format |
|---|---|---|
| USART1 | Modbus RTU | See [MODBUS_MAP.md](MODBUS_MAP.md). Request frames are read as 8 bytes. |
| USART2 | Fuse board | ASCII frame `*$<data>#`; status flags at even character positions |
| USART3 | Nextion HMI | Commands received as `*$<code>#`; display updates sent as Nextion text commands terminated by `FF FF FF` |

## Charger variants

At boot `f_Select_Charger_Profile()` reads two selector pins and applies a profile (current setpoint range, overcurrent limit, changeover current, zero-current offsets, safe firing angle, handover clamp, and in some cases PID gains). Replace the profile values with your own and add a table to this document once measured.

| SW1 | SW2 | Profile |
|---|---|---|
| High | High | Small battery profile |
| Low | High | Medium battery profile |
| High | Low | Large battery profile |
| Low | Low | Unused (no profile applied) |

## Wiring and photos

Add schematics, wiring photos and scope captures to `images/` and link them here.
