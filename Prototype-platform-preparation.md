The current prototype platform is based on a NUCLEO STM32WL55 board plus an adapter shield, power supplies and a range of sensors.

A few steps are required to ensure a smooth and correct operation of the system. These involve applying a small hardware patch to both NUCLEO and Shield boards.

History
=======

2021/09/08 - updated patchlevel to 2 to add load switch discharge circuitry. Modification for I2C pullup switch made mandatory.

NUCLEO board
------------

The NUCLEO board needs three solder jumpers removed and some headers installed in order to be able to properly connect to the shield. Your board should already have these modifications in place, however please ensure that at least the solder jumpers have been removed.

### JUMPERS SB27, SB28 and SB32

The jumpers SB27, SB28 and SB32 need to be removed. These jumpers are located in the bottom side of the PCB. Use an hot air soldering station in order to remove the 0R (zero ohm) resistors that ship installed by default. A picture of the board from the bottom side of the PCB is shown below, with the jumper location highlighted in red, and with the jumpers previously removed. Ensure no solder joints are present after removal.

![nucleo_jumpers1](uploads/264dd2249be010ad099f875773ea17b9/nucleo_jumpers1.jpg)

### Headers JP9, JP2 and JP5.

Install two-pin 2.54mm pitch male headers in the top side of the PCB on the locations for JP9, JP2 and JP5. These headers will connect to the female sockets in the shield board.

Shield board
============

The shield board should connect on top of the NUCLEO board. Ensure the jumpers JP1, JP2, JP5 and JP9 are NOT populated before attempting to couple the boards, since the shield board has female connectors which should mate to these headers/jumpers.

Carefully connect the shield board to ensure the inner connectors (which connect to NUCLEO jumpers) properly connect and no pins are bended.

The shield board might need some hardware patches applied. The current patchlevel for this board is **Patchlevel 2**. Your shield board should already contain these patches - check the label on the bottom of the board for the current patchlevel applied.

Shield Patchlevel 2
-------------------

This patchlevel adds a discharge circuitry to the Ambient Sensor.  

![image2021-9-8_13-43-49](uploads/2f6e445940dbe40c85d06512218e5ca6/image2021-9-8_13-43-49.png)

![image2021-9-8_13-51-32](uploads/acb2b963dd7928e2233f1a6fd8a65aa2/image2021-9-8_13-51-32.png)

The discharge circuitry uses PA8 to control the output capacitors placed after the load switch. Although no damage can arise from activating both load switch and the discharge circuitry, the software shall sequence the operations so that when enabling the load switch the discharge circuitry (PA8) is disabled in advance.

Shield Patchlevel 1
-------------------

Four mandatory patches exist for the shield. The first two patches redirect the load switches control lines to a different GPIO ports. The third patch fixes a connection on the VBIAS line of the microphone load switch. The fourth disconnects the I2C pullups from the VCC supply line and connects them to a GPIO.

![shield_patchlevel2](uploads/36280d3d3d903a7f994c3d65831efd7d/shield_patchlevel2.jpg)

### Load switch redirection

Connect, using a small piece of wire, the left connector pins 23 and 25. Connect, using a similar method, the left connector pins 27 and 30. Refer to the above image for details.

### I2C power control

Cut, using a razor knife or similar equiment, the PCB trace that connect resistors R17 and R14 to the VCC line. The trace is located just top-right of resistor R14 (see above image).  
Connect, using a jumper wire, the top end of resistors R17/R11 to the rightmost connector on pin 13.

### Microphone load switch fix

Connect, using a solder bridge, pins 4 and 5 of IC7. This fixes the floating VBIAS input of the load switch.