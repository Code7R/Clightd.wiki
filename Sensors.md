## Sensors support

Clightd supports both **Camera** and **ALS devices**.  
It offers an unified API to use them under _/org/clightd/clightd/Sensor_: `Capture` and `IsAvailable`.
When using these methods, if no device is specified, first supported sensor found will be used.  
Obviously, ALS devices have higher priority as they are less power hungry and offer better results.  

API also offers _/org/clightd/clightd/Sensor/Als_ and _/org/clightd/clightd/Sensor/Camera_ object paths that implement _org.clightd.clightd.Sensor_ interface, but only for chosen sensor type.

### ALS devices

Clightd should support any ALS device through udev. If you have an acpi-als device and it does not work properly, [it was reported](https://github.com/FedeDP/Clight/issues/111#issuecomment-573604758) that you may need an additional acpi call to enable the sensor:  
`echo \\_SB.PCI0.LPCB.EC0.ALSC 0x1 > /proc/acpi/call`.   
This call is needed at each reboot; thanks to u/bradbrad2x for its kind testing!


