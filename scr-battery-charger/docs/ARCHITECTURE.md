# Architecture

## Overview

The firmware is a classic **foreground/background** design on bare-metal STM32 HAL:

- **Interrupts / callbacks** do the time-critical work: firing-angle update on zero crossing, ADC acquisition and the control loop.
- **The `while(1)` main loop** polls slow tasks: fuse status, mode switches, Modbus register update and request handling, calibration menu, protection trips.

## Execution model

```mermaid
flowchart TD
    subgraph ISR[Interrupt context]
        ZCD[EXTI: ZCD rising / falling]
        ADC[DMA ADC complete callback]
        TIM[TIM16 period callback]
        UART[UART RX complete callbacks]
    end
    subgraph MAIN[Main loop]
        F[f_Fuse_Faults_check]
        S[f_SW_SensingModes]
        H[f_UpdateHoldingRegisters + Modbus]
        C[f_Calibration_Mode]
        T[f_Safety_trip_sensing]
    end
    ADC -->|updates gV_DC, gC_CT1, gC_CT2, gV_AC, setpoints| DATA[(Shared globals)]
    TIM -->|calls| LOOP[f_CC_CV_Control_loop]
    LOOP -->|writes gFinalAlfaAngle| DATA
    ZCD -->|loads gFinalAlfaAngle into TIM1/TIM2 compare, resets counter| PWM[Gate pulses]
    DATA --> MAIN
    UART --> DATA
    MAIN --> DATA
```

### Interrupt responsibilities

| Source | Handler | Responsibility |
|---|---|---|
| ZCD rising edge | `HAL_GPIO_EXTI_Callback` | Debounce, then load `gFinalAlfaAngle` into TIM1 CCR1 and restart its counter |
| ZCD falling edge | `HAL_GPIO_EXTI_Callback` | Same for TIM2 (opposite half cycle) |
| ADC DMA complete | `HAL_ADC_ConvCpltCallback` | Restart DMA, accumulate samples, average, convert to engineering units, apply calibration |
| TIM16 update | `HAL_TIM_PeriodElapsedCallback` | Run `f_CC_CV_Control_loop()` when enabled; tick the display timer |
| USART1 RX | `HAL_UART_RxCpltCallback` | Collect 8-byte Modbus request frames |
| USART2 RX | same | Parse `*$...#` frames from the fuse board |
| USART3 RX | same | Parse `*$...#` frames from the Nextion HMI (calibration commands) |

The control loop is enabled (`g_Control_loop_trigger_Flag = 0xFF`) only after the fuse check passes. Protection trips clear it again.

## Module map

| Function group | Functions | Description |
|---|---|---|
| Power control | `f_CC_CV_Control_loop`, `f_PID_Compute`, ZCD callback | Mode selection, setpoint generation, PID, slew limiting, firing angle |
| Acquisition | `HAL_ADC_ConvCpltCallback`, `calibrate_adc_value` | Sampling, averaging, scaling, interpolation |
| Protection | `f_Safety_trip_sensing`, `f_Fuse_Faults_check` | Trip timers, latched faults, fuse board status |
| User interface | `f_SW_SensingModes`, `f_LED_mode`, `f_DisplayupdateParameter`, `Nextion_SetText` | Mode switches, LEDs, display refresh |
| Calibration | `f_Calibration_Mode`, `f_Cmd_Code_filter`, `f_Calibration_DataHandler`, `f_Cali_*`, `f_Update_Calibrated_Variables`, `f_Apply_VDC_Scale` | Menu handling and persistence |
| Storage | `EEPROM_Read`, `EEPROM_Write` | I²C access to the AT24C32 |
| Communication | `f_processModbusRequest`, `f_handleReadHoldingRegisters`, `f_handleWriteSingleRegister`, `f_sendModbusException`, `f_ModRTU_CRC` | Modbus RTU slave |
| Configuration | `f_Select_Charger_Profile` | Jumper-selected variant parameters |

## Startup sequence

1. HAL init, clock and peripheral init (CubeMX-generated).
2. `f_Select_Charger_Profile()` reads the hardware selector pins and loads the variant parameters.
3. `f_Update_Calibrated_Variables()` loads calibration values from EEPROM, then `f_Apply_VDC_Scale()` rebuilds the voltage calibration table.
4. `f_Initilise_Default_pheripherals()` starts ADC+DMA, TIM16, UART receive interrupts and PWM channels, forces the gate outputs to the "off" angle, waits for settling, and decides whether AC is present.
5. Main loop runs.

## Data flow

```mermaid
flowchart LR
    RAW[ADC raw] --> AVG[Block average]
    AVG --> CAL[Calibration table / zero offset + deadband]
    CAL --> EMA[Filtering]
    EMA --> CTRL[Control loop]
    POT[Pot setpoints] --> CTRL
    CTRL --> ALPHA[Target alpha]
    ALPHA --> SLEW[Slew-rate limit]
    SLEW --> FINAL[gFinalAlfaAngle]
    FINAL --> ZCDISR[ZCD ISR loads timers]
```
