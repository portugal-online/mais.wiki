# Context
uAir is a small device, equipped with sensors and connected to a LoRaWAN network, that will enable the sensing and monitoring of air quality, noise and temperature. At scale, a multitude of these devices will allow the generation and visualisation of heatmaps, of these metrics. 

# Requirements / Specification
Here we present a (work in progress) list of requirements entangled with specification:

## Platform 
| Capability  | Description           |            Extended Description              |
| ----------- | --------------------- | -------------------------------------------- |
| Resilience  | >-20C  <60C           | standard requirement                         | 
| Autonomy    | > 2 years             | core requirement                             |
| Int temp    | sensor                | self monit and fault tolerance of external   |
| Ext temp    | sensor                | core requirement                             |
| Humidity    | sensor                | core requirement and prerequisite of OAQ     |
| Audio       | microphone            | core requirement                             |
| OAQ standard| gas concent sensor    | O3 and/or NO2                                |

## Firmware

### ConfigDB
Key value store, using 2kB (1 page) of flash

| Capability  | Description           |            Extended Description              |
| ----------- | --------------------- | -------------------------------------------- |
| Tx policy   | Condition performance | conservative, fair, restricted               |
| .....       | .....                                                                |

### Audit logs
List of audit code events, using 15 pages of flash

| Capability  | Description           |            Extended Description              |
| ----------- | --------------------- | -------------------------------------------- |
| Audit code  | 3B statically sized   | seq_id (2B) + evcode (1B)                    |

[^1]: Use Timestamp valid ID (radical)?

### Audit code table
List of audit codes that can be written to audit logs as evcodes


| Module       | Audit code            |                  Description                 |
| ------------ | --------------------- | -------------------------------------------- |
| BSP          | --------------------- | Range 1-50                                   |
| Coordinator  | --------------------- | Range 51-80                                  |
| Coordinator  | 51                    | Sensor anomaly detected                      |
| Coordinator  | 52                    | Factory reset applied                        |
| Sensors      | --------------------- | Range 81-110                                 |
| Network      | --------------------- | Range 111-140                                |
| Network      | 111                   | Bad Command on Downlink Message              |
| Network      | 112                   | Network join failed                          |
| Config       | --------------------- | Range 141-170                                |
| Audits       | --------------------- | Range 171-200                                |
| Policy       | --------------------- | Range 201-230                                |
| Policy       | 201                   | Network policy changed                       |
| Other        | --------------------- | Range 231-255                                |


## Policy
| Capability  | Description           |            Extended Description              |
| ----------- | --------------------- | -------------------------------------------- |
| Behaviour   | Dynamic adjustments   | Config then Network then Self Mon            |
| Fallback    | External temperature  | TBD                                          |
| ...         | ...                   | ...                                          |

## LoRaWAN
| Capability  | Description           |            Extended Description              |
| ----------- | --------------------- | -------------------------------------------- |
| Structure   | use TTN               | other providers not envisioned               |
| Data Rate   | ADR                   | dynamic network params (bandwidth, SF, ...)  |
| Class       | A                     | small window after Tx                        |
| Uplink Msgs | Core and Health       | [network payloads defined](network-payloads) |
|Downlink Msg1| network policy        | fair (default), conservative + slot port ratio only if fair                 |
|Downlink Msg4| ack-health-check      | confirm health-check msg ID received         |
|Downlink Msg5| reset to factory      | (e.g, before RMA)                            |

# Architecture
The device comprises hardware and software/firmware that this page and subtree is dedicated to.

The following image presents a block diagram of the software architecture:
- the App implements the requirements that were identified
- the BSP/HAL provides an abstraction layer and essential code to control and monitor the hardware
- LoRaWAN lib provides the GNSE framework to connect and communicate using LoRaWAN network.
- STM32WLXX SDK lib provides baremetal development using low-level way of working with the MCU
- The hardware(hardware-specification) is specified [elsewhere](hardware-specification)

![uAir-firmware-Software_stack.drawio](uploads/e0e3f7d6532a3cefba48d4d7ba08c26a/uAir-firmware-Software_stack.drawio.png)


# Design

In the following image we present a block communication diagram to illustrate the relationship between modules, that are detailed in the [Software Modules](software-modules) page.
Regarding app, we can find, for each module box, both the module and its core responsibility. So we know that:
- main is for initializing
- config for remembering and updating its state
- controller for orchestrating the sequence of operations
- self-mon to apply policy on detected anomalies
- sensors to collect data and persist cumulative calculated values
- lora for dealing with messages to and from the network
- link-cmds to process and apply incoming messages
- logger used by all to register audits.

![uAir-firmware-modules.drawio](uploads/0e11e729a2270d5125b75f1a414532e0/uAir-firmware-modules.drawio.png)


# Footnotes
