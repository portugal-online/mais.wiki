This is a list of system requirements that the device shall comply to.

Revision History
================

| Version | Date       | Description     |
| ------- | ---------- | --------------- |
| 0.1     | 2021/09/10 | Initial version |
| 0.2     | 2022/07/19 | Update for new product requirements |
  
Applicable documents
================
| Version | Description     |
| ------- | --------------- |
| 0.1     | [Product requirements](product-requirements) |


System requirements
===================

The system requirements are divided in several areas.

### Device lifecycle

SYSRQ-100

The device shall be able to function for at least 2 years after first installation without requiring any maintenance or battery replacement.

### Health and monitoring

##### SYSRQ-1

The device shall report health status information at least once a day.

##### SYSRQ-2

The health status report shall be sent using a confirmed uplink message

##### SYSRQ-3

The device shall, if the previously sent health message has not been confirmed, retry the health status transmission after 4 hours.

##### SYSRQ-4

The battery level shall be reported in the health status information with an 8-bit value ranging from the minimum battery level and the maximum battery level, as per the [Hardware Specification](hardware-specification) Operational Range.

##### SYSRQ-5

The first health status report transmitted after a power up or reboot shall,while the message reception is not acknowledged, be identified as the first report, and shall contain the reason for the last restart.

> ###### NOTE: this is to identify software restarts due to power loss, watchdog, etc.

##### SYSRQ-6

The report shall include the health status of each individual sensor.

##### SYSRQ-7

The report shall identify for all operational limits defined in the [Hardware Specification](hardware-specification) Environmental Limits if they have been surpassed since the last acknowledgement of the health status report.

##### SYSRQ-8

The device shall use a hardware-based watchdog to ensure that system restarts if the software locks up.