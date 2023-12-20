# Summary

This module uses lorawan GNSE lora layer to perform the network and mac duties in the TTN network. 
- It uses this infrastructure to register uAir device in the TTN and to implement the uAir protocol on this network.
- It is called by the controller to transmit uplink messages with payloads of type main and of type health-check
- It handles downlink messages, passing then to link-commands module for processing.

# API

It exports the following functions:

```c
UAIR_net_init();

UAIR_net_send(uint8_t type, *struct payload);
```
