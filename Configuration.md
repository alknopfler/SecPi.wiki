Here we will describe how to configure your SecPi installation.

# The Webinterface
After [installing](Installation) and [starting](Starting-SecPi) your SecPi you can access the webinterface. By default it runs on port 8443 with HTTPS. You can access it as following:
```
https://<rpi>:8443/
```
Replace `<rpi>` with your Raspberry Pis IP address or DNS name.

After authenticating with the user configured during the installation (default: admin, password: admin) you will see the home page of the webinterface:
![SecPi Webinterface Main Page](http://i.imgur.com/IzvoEtc.png)
You might get a certificate warning because of the automatically generated certificates, but this is no problem.

This page contains a dropdown list to activate and deactivate your setups and the unacknowledged alarms and log messages. The alarms and log messages are automatically refreshed every 5 seconds. You can stop and start this refresh with the according buttons. You can acknowledge all messages with the _"acknowledge all"_ button (surprise!). On your first start there shouldn't be any messages but after you start using SecPi this page will show you the most important things.

**IMPORTANT ADVICE** You could import the basic deployment using the next json config file:  [Examples to load in the webUI](https://github.com/alknopfler/SecPi/tree/master/SecPI-config-examples)

**Next Step:** [Creating a Setup](Creating-a-Setup)