Air-time calculator
===================

[https://www.thethingsnetwork.org/airtime-calculator/](https://www.thethingsnetwork.org/airtime-calculator/)

Reference currents
==================

TBD.

What we know is that, according to STM32Cube, TX current is about 41.5mA and Rx current about 5.6mA with SMPS ON and 14dB (VCC=1.8V). Add around 1-2mA for HSE oscillator (TCXO), in addition to CPU usage (with lowpower-run it should not exceed 230µA at 2MHz)

Worst case transmission (51 bytes SF12 125KHz BW) is 2793.5ms.

Quick measurements with no sleep show ~50mA when transmitting. There is a short burst just before transmission which has not been yet identified.

  
![image2021-8-15_19-59-23](uploads/78adda7f376bbf4a6adb324c013e86ab/image2021-8-15_19-59-23.png)

  

Same measurement shows about 10mA receiving. Again, there is a short burst before transmission starts.

![image2021-8-15_20-0-56](uploads/97eefea81f8ab0e34c01b81fbc62fd3a/image2021-8-15_20-0-56.png)