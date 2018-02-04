The temperature sensor is able to detect if the temperature within a room is not within the configured range. This sensor class was implemented for the One Wire Digital Temperature **DS18B20** sensor. For details about the wiring please check out https://www.samculley.co.uk/raspberry-pi-temperature-monitor/. In order for the sensor to work with your Raspberry Pi you have to edit the `/boot/config.txt` file and add `dtoverlay=w1-gpio` to it (reboot afterwards).  

Class: `TemperatureSensor`  
Module: `temperature_sensor`  

**Parameters for the Sensor:**
* device_id - Serial number/id under which the sensor will appear at /sys/bus/w1/devices/.
* min - Minimum temperature (°C) which is allowed.
* max - Maximum temperature (°C) which is allowed.
* bouncetime - Time (in seconds) where the sensor will not trigger again after it detected something.  

**Sample Config:**  
![](https://i.imgur.com/VyiHzSR.jpg)