# Control Strategy

The control loop `f_CC_CV_Control_loop()` runs from the TIM16 update interrupt. Each pass it does three things:

1. **Filter** measurements (first-order low-pass, α = 0.05) into `gfiltered_voltage` and `gfiltered_current`.
2. **Select mode and setpoint** (CC or CV) from the switch states and the measured current/voltage.
3. **Run the matching PID** and convert its output into a firing angle for the SCRs.

## Firing angle

The SCRs are fired some time after each AC zero crossing. That delay is the *alpha* angle, expressed here in timer counts.

- A **larger** alpha count fires **later** in the half-cycle, so **less** power reaches the battery.
- A value of `FIRING_OFF_CONDITION` effectively disables firing.
- The ZCD interrupt loads `gFinalAlfaAngle` into the compare register of TIM1 (one half-cycle) or TIM2 (the other) and restarts the counter, so every gate pulse is synchronised to the mains.

```
target_alfa = FULL_STARTUP_ALFA_ANGLE - pid_output      (running)
target_alfa = FULL_STARTUP_ALFA_ANGLE + AC compensation (AC not yet valid)
```

A **slew-rate limiter** restricts how far `gFinalAlfaAngle` can move per control step, protecting the power stage from sudden jumps. Before the controller starts, the angle is forced to the "off" value.

## Operating modes

Two switches choose the behaviour:

| Auto/Manual | Float/Boost | Result |
|---|---|---|
| Manual | Float | CV at the float setpoint (potentiometer, clamped to its range) |
| Manual | Boost | CC with the current set by the potentiometer, then CV latch at the boost voltage |
| Auto | n/a | Fully automatic float → boost → finishing → float cycle |

### Manual boost

1. Charge in **CC** with a pot-selected current while voltage is below the boost-high limit.
2. When the filtered voltage stays above the limit for a debounce count, **latch CV** (`gManualCVLock`) and hold the boost voltage.
3. If the load current falls below the no-load threshold, return to CC and the float setpoint.

### Auto mode

```mermaid
stateDiagram-v2
    [*] --> Float_CV
    Float_CV --> Boost_CC: load current ≥ changeover for N cycles<br/>and V < boost-high
    Boost_CC --> Finishing: V > boost-low + margin
    Finishing --> Finishing: taper current setpoint with voltage
    Finishing --> Float_CV: V > boost-high for N cycles<br/>(CV lock set)
    Float_CV --> Float_CV: CV lock held until current drops<br/>below changeover
```

| Stage | Mode | Setpoint |
|---|---|---|
| Float | CV | Float voltage (potentiometer, clamped to a calibrated window) |
| Boost (bulk) | CC | Current from potentiometer |
| Finishing | CC, tapering | Current reduced linearly from `I_start` toward a floor as voltage rises; changes in 0.1 A steps |
| Return to float | CV | Float voltage, `gAutoCVLock` set so the charger does not immediately re-enter boost |

The lock is cleared when the current falls below the changeover threshold, meaning the battery accepted the charge and a new boost may be needed later.

## PID loops

| Loop | Used when | Setpoint | Measurement |
|---|---|---|---|
| `current_pid` | CC mode | `ramped_current` (ramped toward the current setpoint) | `gfiltered_current` |
| `voltage_pid` | CV mode | `ramped_voltage` (ramped toward the voltage setpoint) | `gfiltered_voltage` |
| `no_load_voltage_pid` | Load current below the no-load threshold | `ramped_voltage` | `gfiltered_voltage` |

`f_PID_Compute()` is a positional PID:

```
integral  += error
output     = Kp·error + Ki·integral + Kd·(error − prev_error)
```

Ramping the setpoint (`ramp_step`, `gRamp_steps`) avoids large steps in the reference and reduces overshoot at the start of each mode.

### Bumpless CC ↔ CV handover

When the active loop changes, the new loop's integrator is pre-loaded so its output equals what the old loop was already commanding:

```
integral = (FULL_STARTUP_ALFA_ANGLE − gFinalAlfaAngle) / Ki
```

For CV→CC the current error term is added and the integral is clamped to `ghandover_max_limit`. This prevents the firing angle jumping when control passes from one loop to the other.

## Startup

1. Firing is held off until AC is detected above `AC_ON_THRESHOLD`.
2. The first enabled iteration sets the angle to the off value and seeds the ramped voltage from the measured voltage.
3. The system then ramps toward the selected setpoint.

## Tunable parameters

Gains, thresholds, limits and the ramp step are variables or macros at the top of `main.c`. Some can be changed from the calibration menu (see [CALIBRATION_EEPROM.md](CALIBRATION_EEPROM.md)). Document your own tuned values and test results in this file after bench validation.
