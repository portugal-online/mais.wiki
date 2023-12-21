The platform sensors are still being evaluated.

Here's a list of the current sensors and their status.

Microphones
-----------

| Microphone    | Features                                                      | Notes                                                                                                                                                 |
| ------------- | ------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Vesper VM3011 | Zero-Power Listening, PDM output, configurable gain (for ZPL) | Can listen in background (ZPL) and adjust gain and notify CPU if threshold exceeded. Consumes only 10µA in ZPL mode. Currently preferred microphone. |
| TDK T5919     | PDM output, PIF filter for water/dust robustness              | Sleep/Low-Power/High-Qual currents: 9µA, 220µA, 590µA.                                                                                                |
| TDK T5819     | PDM output                                                    | Similar to T5919.                                                                                                                                     |
| Vesper VM1010 | Analogue.                                                     | Shares same PCB as VM3011. Still being evaluated.                                                                                                     |

Air Quality sensors
-------------------

| Sensor           | Features       | Notes                              |
| ---------------- | -------------- | ---------------------------------- |
| Bosch BME680     | IAQ            | Only for comparison                |
| Bosch BME688     | IAQ (software) | Closed-source libraries            |
| Renesas ZMOD4510 | OAQ            | Closed-source libraries (it looks) |

Temperature/Humidity
--------------------

| Sensor                                                               | Features                                             | Notes                                                                                                           |
| -------------------------------------------------------------------- | ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| [Sensirion SHT3C](sensirion-SHT3C) | Acq. between 0.7ms and 10.8ms. Low-power aquisition. | Same as used in GNSE. sleep mode 300nA. Acq. current: 288µA/478 μA. Average between 0.5µA and 4.9µA (1s window) |
| Renesas HS3001                                                       | Acq. between 0.55ms and 16.9ms (8-bit to 14-bit).    | sleep mode 600nA, average current between 1.2µA and 24.4µA (8-bit to 14-bit, 1s window)                         |