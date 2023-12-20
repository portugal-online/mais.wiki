* 2021/12/06: Updated to include MSBs of OAQ, since range is 0-500.
* 2022/03/05: Payload definition changes
* 2022/03/06: Updated bitranges to conform to standard
* 2022/03/07: Fixed LSB/MSB ranges for audio level
* 2022/03/11: Split payload main into two sub-types according to frequency and shifted code for payload health-check

Two types of payloads are sent over the air.

# Payload type main
This payload type is sent according to the frequency defined for the active profile:
- fair - transmit frequency according to data-rate (SF+BW) with a certain configurable slot port ratio.
- conservative - every 24 hours

Fair is the default mode.

| Byte offset | Bit offsets | Meaning      |
| ---         | ---         | ---          |
| 0           | [7:6]       | Payload type (00) |
| 0           | [5]         | Internal temp/hum health (1: valid, 0: not valid) |
| 0           | [4]         | External temp/hum health (1: valid, 0: not valid) |
| 0           | [3]         | Microphone health (1: valid, 0: not valid) |
| 0           | [2]         | OAQ health (1: valid, 0: not valid) |
| 0           | [1]         | EPA OAQ since last report (MSB [8]) |
| 0           | [0]         | Max OAQ (worst OAQ) since last report (MSB [8]) |
| 1           | [7:0]       | Avg ext. temp since last report |
| 2           | [7:1]       | Avg ext. hum since last report |
| 2           | [0]         | Max sound level (noisiest) since last report (MSB [4]) |
| 3           | [7:0]       | EPA OAQ since last report (LSB [7:0]) |
| 4           | [7:0]       | Max OAQ (worst OAQ) since last report (LSB [7:0])|
| 5           | [7:4]       | Max sound level (noisiest) since last report (LSB) |
| 5           | [3:0]       | Avg sound level since last report (LSB [3:0]) |
| 6           | [7:0]       | Max. internal temp since last report |
| 7           | [7:1]       | Max. internal hum since last report |
| 7           | [0]         | Avg sound level since last report (MSB) |

# Payload type health-check
This payload type is sent when only when there is relevant data to transmit. Number of sent packets of this type, will subtract/decrease frequency of transmitted packets of type main, when fair profile is active.

| Byte offset | Bit offsets | Meaning      |
| ---         | ---         | ---          |
| 0           | [7:6]       | Payload type (02) |
| 0           | [5:0]       | Number of audit msgs in this message |
| 1-3         | [7:0]       | Audit 1  |
| 4-6         | [7:0]       | Audit 2  |
| ...         | ...         | Audit N  |
| 46-48       | [7:0]       | Audit 16 (current max to align with TTN lowest data rate) |

Temperature values are encoded according to this formula (accuracy 0.25degC) , where X is the message field contents and T is the temperature in degrees C:

```math
T = (X-47)/4
```
Sound levels are reported using 5-bits, where "00000" (0) represents silence, and "11111"(31) represents the noisiest. Note that MSB's for sound levels are encoded in the humidity "fields" 

# Health reporting
Payload 'main' include sensor health report. "H" refers to the respective health bit in the payload.
| Sensor   | Bits | Description | 
| ---      | ---        | ---                                            |
| Internal T/H| H=1          | Sensor OK, internal temp/hum data report valid |
| Internal T/H| H=0          | Sensor not OK, internal temp/hum data report invalid |
| External T/H| H=1          | Sensor OK, external temp/hum data report valid |
| External T/H| H=0          | Sensor not OK, external temp/hum data report invalid |
| Microphone | H=1          | Microphone OK, sound report valid |
| Microphone | H=0          | Microphone not OK, sound report invalid |
| OAQ        | H=1          | OAQ OK, OAQ report valid |
| OAQ        | H=0, OAQ=511 | OAQ OK, OAQ report invalid (sensor stabilizing) |
| OAQ        | H=0, OAQ=0 | OAQ not OK, OAQ report invalid |

