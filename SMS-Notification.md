With the SMS notification it is possible to send SMS messages via an attached USB modem. In order to get the modem to work with Linux you might have to read some guides and do some setup (`apt-get install usb_modeswitch`).  

Note: The default value is automatically used if the parameter is not specified.  

Class: `Sms`  
Module: `sms`  

**Parameters:**
* port - Device file name of the modem. E.g. /dev/ttyUSB0
* baud - Baud rate for communication with the modem. Default: 115200
* network_timeout - Specifies the time the modem will wait for network coverage when trying to send a SMS. Default: 60 seconds
* pin - SIM PIN, if there is no PIN configured you don't have to configure it. Default: No SIM PIN
* recipients - List of phone numbers separated by ','.

**Sample Config:**  
![](http://i.imgur.com/qjCpCMC.jpg)