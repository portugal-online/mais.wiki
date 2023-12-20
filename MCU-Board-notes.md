These are my (Alvaro) personal notes regarding the MCU. These are not intended to replace the information in the Reference Manual.

The MCU to be used is STM32WL55. The reference manual can be found here: [https://www.st.com/en/microcontrollers-microprocessors/stm32wl-series.html#documentation](https://www.st.com/en/microcontrollers-microprocessors/stm32wl-series.html#documentation)

  

The board
=========

The uAir board will consist of the following components:

*   MCU (STM32WL55)
*   Power Supply module (still being evaluated: place confluence reference here)
*   LSE 32.768KHz oscillator (TBD)
*   HSE 32MHz oscillator (TBD, needed for RF)
*   Load Switches (candidate TPS22860DBV, might change. Still TBD if we really need those for microphone)
*   Antenna (TBD, probably chip as in GNSE) and RF switches/passives.
*   Sensors:
    *   Microphone (candidate VM3011, others being evaluated)
    *   Air Quality Sensor (candidade ZMOD4510, others to be evaluated and/or used for comparison: BME680, BME688, place confluence reference)
    *   Temperature/Humidity sensor (candidate STHC3, HS3001 being evaluated, place confluende reference here)

The MCU
=======

The MCU used features a dual-core CPU (a Cortex-M4 (no FPU) and a Cortex-M0+).

The boot CPU is apparently always the M4.

Clocking
--------

The MCU can be clocked from several sources (HSI, MSI, HSE, LSE). For this project the MSI clock is to be used. The clock speed is still to be defined, and should ideally provide the lowest power consumption for the load.

The MCU can awake after the STOP1/STOP2 modes with a different clock. It's still unknown to me if we can choose the clock speed prior to entering sleep mode.

Note that the MCU features two power contexts (frequency scaling) which directly relate to the clock and speed to be used. These are called Range1 and Range2. See section 6.1.4 of the reference manual.

Run and Sleep modes
-------------------

The MCU features a complex power management system with several run modes and several sleep modes. A quick overview of the sleep modes is presented here. For more information refer to reference manual Table 44 and Table 45.

| Mode              | Description                                                                        | Notes                                                                                                                      |
| ----------------- | ---------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Run               | Normal run mode                                                                    |                                                                                                                            |
| Sleep             | Also called "sleep-now", is instigated by software. Swiches off CPU clock.         | Normal "WFI"                                                                                                               |
| LPRun             | Low-power run mode. MR disabled.                                                   | LPR bit                                                                                                                    |
| LPSleep           | Low-power sleep mode. MR disabled. Swiches off CPU clock.                          | LPR bit + WFI                                                                                                              |
| Stop0             | MR on, all clocks except HSI16,LSI and LSE off.                                    |                                                                                                                            |
| Stop1             | Same as Stop0, except MR off.                                                      |                                                                                                                            |
| Stop2             | Same as Stop1, but some devices can run.                                           | No DMA. CCS cleared. I2C3, LPUART, COMPx, LPTIM1, IWDG, EXTI still work, all other devices are etiher cleared or disabled. |
| Standby (w/SRAM2) | All clocks off except LSI and LSE, SRAM2 enabled (LPR on). Wakes up from MSI 4Mhz. | Wakeup is similar to a reset. SRAM1 is cleared, but SRAM2 is retained.                                                     |
| Standby           | Similar to above, but SRAM2 off, LPR off.                                          | Wakeup is similar to a reset.                                                                                              |
| Shutdown          | All clocks off except LSE.                                                         | Wakeup is similar to a reset. Radio resets in this mode.                                                                   |  

The radio
---------

The radio requires HSE clock, so upon activation I think it needs to be stable (as well as powered up). The power control for the HSE is a GPIO. Note that the HSE can itself add about 4mA current (this still needs to be characterized once a suitable TCXO is chosen). For now the NUCLEO TCXO will be evaluated.

In the MCU Run, Sleep and Stop 0 modes, the sub-GHz radio is prevented from entering Deep-Sleep mode.

When the CPU is in Shutdown mode, the sub-GHz radio cannot be activated and is forced in Deep-Sleep mode.