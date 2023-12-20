# Summary

This module is called by lora-wan module to validate and process incoming downlink messages. Given valid commands it then calls controller to apply operational changes to the device.

# API (TBD)

```
set_net_policy(conservative | fair | unrestricted) -> should be an enum defined in config /state

packet_ack(uint32_t id)

factory_reset(void) -> does powerdown + powerup restart
```
