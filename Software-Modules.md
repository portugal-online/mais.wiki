A list of modules, their respective responsibilities and API. This should probably be split to have a page for each module

# (0) BSP/HAL (AL)
- Responsibilities
- API
	- [Initialization](bsp-initialization)
	- [Microphone](bsp-microphone-api)
	- [Temperature and Humidity](bsp-internal-temperature-and-humidity-api)

# (1) main (NF/AL)
- Responsibilities
  - init BSP / HW
  - call controller/sequencer
  - loop without falling
# (2) [Config dictionary](config-dictionary) (JR)
- Responsibilities
  - provide config API
# (3) [controller / sequencer](controller-sequencer) (NF)
- Responsibility
  - run sensor-collector
  - schedule lora-wan transmission according to network policy
     - non-conditional tx of core payloads
     - conditional tx of health-check payloads
  - provide callback for sensor-collector and lora-wan to report errors
  - call self-mon to enable policy changes
  - add audit-logger to act on these conditions
# (4) [sensor collector](sensor-collector) (JP)
- Responsibilities
  - internal scheduler to sequence sensor reading
  - (re)calculate current value for each sensor topic
  - reset calculation for each sensor topic
# (5) [LoRaWAN](lora-wan) (NF)
- Responsibilities
  - Deal with Phy / MAC 
  - send and receive app data as a Class A device
  - send uplink messages
  - handle downlink messages
# (6) [link commands](link-commands) (NF)
- Responsibilities
  - processes downlink commands
  - updates config - calls (2)
  - changes state (TBD)
# (7) [self monitoring](self-monitoring) (NF)
- Responsibilities
  - policy change based on received events
# (8) [audit logger](audit-logger) (JR)
- Responsibilities
  - Append messages to log in 
  - Retrieve messages from log
  - Manages log space
