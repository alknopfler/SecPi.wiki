The TCP port listener sensor is a sensor which can be used for debugging and experimenting. It will raise an alarm if it detects an incoming TCP connection on a specified IP address and port.

Note: Since this sensor is just for debugging there might be some issues when using it within a real setup.

**Parameters for the Sensor:**
* ip - IP address where the socket will listen.
* port - TCP port where the socket will listen.

**Sample Config:**  
```json
"sensors": [
        {
            "id": 299,
            "module": "tcpportlistener",
            "class": "TCPPortListener",
            "params": {
                "ip": "192.168.0.100",
                "port": "6000"
            }
        }
    ]
```