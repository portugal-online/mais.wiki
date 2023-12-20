* * *

**Programming mode/NUCLEO power**

If programming the board, or otherwise using the debug infrastructure present on the NUCLEO board, please ensure the power supply is set to 3V3, so that NUCLEO powers the shield and all the sensors. Only then you can power the NUCLEO board using the USB connectors.

* * *

Connectors
==========

![board_shield_connectors](uploads/efebe73fa73c595224ad22dee1da4476/board_shield_connectors.jpg)

Jumper information
==================

The prototype shield has a series of jumpers used for configuration and for current sensing.

![board_shield_jumpers](uploads/5afb699919c7aec173fe2126effc2457/board_shield_jumpers.jpg)

Configuration jumpers
---------------------

It is important to correctly set the configuration jumpers prior powering the boards.

### Supply selector

The supply selector is used to power the MCU and the sensors. It can be set to 3V3, which is sourced from the NUCLEO board and will require the NUCLEO board to be powered by USB, or to 1.8V which will be sourced from the DC/DC module.

### PSU bypass

If externally powering the board and there is desire not to use the DC/DC module, remove the module and install this jumper to bypass the DC/DC input-output. DO **NOT** INSTALL THIS JUMPER AND THE DC/DC MODULE AT SAME TIME!.

  

Current sensing jumpers
-----------------------

Some jumpers can be removed in order to perform current sensing.

Schematics
==========

[MAIS-NUCLEO-EVAL_P1.pdf](uploads/313cc7f2644ce0b3cc96a3766890e198/MAIS-NUCLEO-EVAL_P1.pdf)