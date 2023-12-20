
# Summary

This module orchestrates all application functionality. 
- It obtains configuration from config module and maintains its runtime state, making sure any persistent changes are written back to flash , via config module.
- It starts sensor collector and it then manages the read and reset cycle.
- It installs listeners in other modules to be able to process non-standard condition arising.
- It consults monitoring-policy module to eventually change state based on said abnormal conditions.
- It self triggers actions in a frquancy according to the network policy in effect.
- It is called by the link-messages module to apply the valid commands that come in via downlink messages.
- it uses audit-logger module to store important information that needs to be transmitted to network

# API

It exports the following functions.

```c
void UAIR_controller_start(void);

uint8_t UAIR_policy_set(config_id id, uint8_t value);
```

