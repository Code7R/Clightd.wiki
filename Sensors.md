## Sensors support

Clightd supports both **Camera** and **ALS devices**.  
It offers an unified API to use them under _/org/clightd/clightd/Sensor_: `Capture` and `IsAvailable`.
When using these methods, if no device is specified, first supported sensor found will be used.  
Obviously, ALS devices have priority as they are less power hungry and offer better results.  

API also offers _/org/clightd/clightd/Sensor/Als_ and _/org/clightd/clightd/Sensor/Camera_ object paths that implement _org.clightd.clightd.Sensor_ interface, but only for chosen sensor type.

