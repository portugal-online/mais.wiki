# I2C bus fault analysis

## Hardware-related faults
### I2CWHFLT1 Power Switch fault
A fault in the power switch will invalidate the I2C pullups, and will unpower all devices connected to the bus.

#### Detection 
SDA and SCL are consistently LOW when the powerzone is powered and the I2C controller is not enabled.


### I2CHWFLT2 SDA pullup shorted
The I2C pullup on SDA is shorted.
#### Detection
SDA is consistently HIGH even when the powerzone is powered and the SDA line is forced low by the microcontroller. This can be indistinguishable from I2CMCUFLT2.
### I2CHWFLT3 SDA pullup open
SDA is consistently LOW even when the powerzone is powered and the SDA line is floating by the microcontroller. This can be indistinguishable from I2CMCUFLT2 and I2CDEVFLT3. 

### I2CHWFLT4 SCL pullup shorted
SCL is consistently HIGH even when the powerzone is powered and the SCL line is forced low by the microcontroller. This can be indistinguishable from I2CMCUFLT2.
### I2CHWFLT5 SCL pullup open
SCL is consistently LOW even when the powerzone is powered and the SCL line is floating by the microcontroller. This can be indistinguishable from I2CMCUFLT2 and I2CDEVFLT4. If the device is applying clock-stretching, it should be reset (we don't use it). 

## Microcontroller faults
### I2CMCUFLT1 I2C controller stuck or in invalid state
### I2CMCUFLT2 I2C controller faulty
This can happen if the output transistors fail, and it won't be able to communicate, or if any other reason causes the device not to communicate.


## Device faults
### I2CDEVFLT1 Device not responding to address
### I2CDEVFLT2 Device responding to addresses other than its own
### I2CDEVFLT3 Device holding SDA low
### I2CDEVFLT4 Device holding SCL low
Clock-stretiching is not supported.



