The GPIO sensor is a sensor which detects a rising signal on a GPIO pin on the Raspberry Pi. Currently only the BCM format is implemented for GPIO pin numbering. To get more information about the pin layout please check:  
https://www.raspberrypi.org/documentation/usage/gpio/  
http://pinout.xyz/  

Class: `GPIOSensor`  
Module: `gpio_sensor`  

**Parameters for the Sensor:**
* gpio - Specifies the GPIO pin number (BCM format)  
* bouncetime - Time (in milliseconds) where the sensor will not trigger again after it detected something.

**Sample Config:**  
![](https://i.imgur.com/KKCFJcK.jpg)

Sensor we tested: http://www.amazon.de/WINGONEER-Pyroelectrische-Infrarot-Bewegung-Detektor/dp/B00BJMNV90/ref=sr_1_4?ie=UTF8&qid=1455294590&sr=8-4&keywords=pir+sensor
