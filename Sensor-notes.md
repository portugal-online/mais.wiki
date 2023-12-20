# History

| Revision | Date       | Notes           |
|----------|------------|-----------------|
| 1.0      | 2022-03-23 | Initial version |


These are small notes about the sensors we have, and how we should sample them.

# T/H Sensor usage

The temperature and humidity sensors have dual purpose. They are used to not only to calculate the values to be sent over the air, they are also used internally.

For the purpose of over-temperature and over-humidity, the internal T/H sensor should be sampled at least once each 30 seconds, if the sensor is not faulty. However, if the external temperature sensor is not available, it should be sampled at least the OAQ calculator rate (1998ms)

The external T/H sensor should be samplet at the OAQ calculator rate, unless faulty, and used for OAQ calculations.

## Over-temperature  
The internal temperature sensor can trigger an over-temperature event, and can eventually put the system into disabled state if we reach a temperature fail threshold.
If the internal temperature sensor is unavailable, then the external temperature sensor is used but with different threshold values.

## Over-humididy
The internal humidity sensor can trigger an over-humidity event. If the sensor is not available, then no humidity checks are performed.

# OAQ
The OAQ sensor must be operated at the vendor rate of 1998ms. The OAQ calculations require a temperature anf humidity value, they should be sourced in this order of priority:
- External T/H sensor if available
- Internal T/H sensor if available
- Use 25degC and 50% hum if no T/H sensor is available.

The calculations require at least one sensor (if any is operational) working at the same sampling rate.

The OAQ outputs two OAQ values: an instantaneous OAQ, which should be only used to compute maximum OAQ values, and the EPA OAQ value, which is a 1h moving average. No other processing should be needed for OAQ.

# Microphone
The internal gain loop of the microphone has a low-pass of 1Hz, so ideally to capture maximums properly the gain should be read at least once each second. However, and to use a single sampling tick (from OAQ) a 2s readout is acceptable.

# General sensor handling

Sensor measurement and reading can fail due to several reasons:
- Sensor malfunction
- Sensor power faulty or inconsistent
- Communication channel fault 

A sensor malfunction or a sensor power issue can lead to other sensors in the same channel to exhibit communication channel errors. To overcome this, three separate channels are used:
- Channel 0 (BUS0) is the internal bus, and connects to the internal T/H sensor
- Channel 1 (BUS1) is the microphone bus, and connects to the microphone 
- Channel 2 (BUS2) is the external bus, and connects to the external T/H sensor and the OAQ sensor.

Each channel/BUS has its own power supply control (see BSP Powerzones documentation).

## Fault determination

Failure to measure or read a single sampling should not incur in fault. The sensor data should be marked as stale, but can nonetheless be used.

If two consecutive failures occur, then the sensor should be marked as inoperational, and the data should be marked as invalid.

## Recovery control

There is basic, limited recovery mechanisms to observe when a sensor fault is detected. These mechanisms can identify the source of the problem to a certain extent, and will present the upper layers with possible solutions for recovery. The recovery mechanism is still under work, but can to this point detect stuck I2C lines either due to MCU fault or to sensor fault, and power supply switch issues.