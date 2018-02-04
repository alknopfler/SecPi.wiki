**Previous Step:** [Installing Requirements](Installation-Requirements)

To install SecPi on your system simply start the `install.sh` script inside the previously downloaded folder.
```
Mon Feb 08 14:44:15 root@raspberrypi2 on /dev/pts/0
~/secpi/dev# ./install.sh 
  _________            __________.__                    
 /   _____/ ____   ____\______   \__|                   
 \_____  \_/ __ \_/ ___\|     ___/  |                   
 /        \  ___/\  \___|    |   |  |                   
/_______  /\___  >\___  >____|   |__|                   
        \/     \/     \/                                
.___                 __         .__  .__                
|   | ____   _______/  |______  |  | |  |   ___________ 
|   |/    \ /  ___/\   __\__  \ |  | |  | _/ __ \_  __ \
|   |   |  \\___ \  |  |  / __ \|  |_|  |_\  ___/|  | \/
|___|___|  /____  > |__| (____  /____/____/\___  >__|   
         \/     \/            \/               \/       
...
```

## Installation Parameters
The installer will ask you some things which are required for the installation. The following list describes what the entered values are used for. Don't worry you won't have to read all this text before the installation. Just start the installation and if one options isn't clear check this list for its meaning.

* **User and Group for SecPi:** This is the user under which secpi should run. Normally this will be the user and group `root` because SecPi will most likely require access to the GPIO ports.
* **Installation Type:** There are four installation types available
  * **_Complete Auto-installation:_** This will install all the components with the default-install-config params without any question.
  * **_Complete installation:_** This will install the manager, webinterface and worker. For a new setup this will probably the best choice.
  * **_Management Installation:_** This will only install the manager and webinterface. This can be used if the current Raspberry Pi doesn't have any sensors (e.g.: GPIO sensor) or actions (e.g.: webcam) attached. 
  * **_Worker Installation:_** This should be used if you want to add another worker to your setup. It will only install the worker component on your Raspberry Pi.
* **RabbitMQ Server IP and Port:** This is the IP and Port of the of the RabbitMQ Server. If this is a new complete/manager installation this will be the IP address of the current system. If you are installing an additional worker, this will be the IP address of the manager. The port will default to 5671, which in most cases will be correct.
* **RabbitMQ User and Password:** SecPi uses this user and password to connect to the RabbitMQ Server. On a manager installation the user will be created and the required permissions will be set using `rabbitmqctl`.
* **Generate CA and certificates?** SecPi uses SSL/TLS encrypted connections to the RabbitMQ Server to communicate securely over the network. The webinterface is also served via HTTPS. The encryption requires valid certificates to validate the identity of the clients (our scripts) and the server. If `yes` is choosen for this option a new _Certificate Authority_ will be generated inside the SecPi installation folder. This CA will then be used to automatically generate and sign certificates for SecPi. 
  * **_CA Domain:_** This is the domain name used for the certificate authority. If you have an existing DNS infrastructure you might want to set this to something specific, else you can leave the default of `secpi.local`. The only part where this might be important is the webinterface. The browser will show you a certificate error if the url you use to access the webinterface isn't the same as the name+domain of the certificate. This doesn't break the encrypted connection but will show you a warning in your browser, which you can accept/skip.
  * **_Webserver Certificate Name:_** The name for the webserver certificate. If you are using DNS entries you should use the hostname of your Raspberry Pi. If you access your Pi with its IP address this isn't important and can be something like `web`. Some names are already reserved because they will be used to generate the client certificates for the RabbitMQ service. Currently the following names are reserved:
    * `manager`
    * `webui`
    * `mq-server`
    * `worker1`
* **Webinterface User and Password:** You have to authenticate yourself before you can access the SecPi webinterface. The user you specify here can then be used to access the webinterface. After the installation you can change the password and add users using the webinterface itself. For more information see [the webinterface wiki page](Webinterface).
* **RabbitMQ Config:** If this is a new installation and you didn't have previously used RabbitMQ we can configure the RabbitMQ service for your. This will copy a small config file with the SSL configuration to `/etc/rabbitmq`. 

## What is installed?
So what will the installation do with your system?

SecPi will by default be **installed** to
```
/opt/secpi
```

The **data that is generated** (like alarm data, webcam images etc.) will be written to
```
/var/tmp/secpi
```

**Log files** are created under
```
/var/log/secpi
```

**PID Files** are created under
```
/var/run
```
starting with `secpi-`

Depending on your choices the following files and folders will be created inside the `/opt/secpi` folder.
* `manager`: Contains the source files for the manager.
* `webinterface`: Contains the source files for the webinterface.
* `worker`: Contains the source files for the worker.
* `tools`: Common source files for all three parts (like db utils etc.).
* `certs`: Folder for all the certificates. This is also created, even if the CA isn't generated by us, because certificates are loaded relative to this path.
* `certs/ca`: Folder for the Certificate Authority that can be automatically generated.
* `gen_cert.sh`: Script to generate and sign a certificate using the generated CA. Requires two parameters:
  * Certificate Name: the Subject/Common Name of the certificate (including the domain!)
  * Extensions: Either `client` or `server`, depending on the use of the certificate. For worker certificates this should be `client`. Only for webinterface or RabbitMQ server is `server` required (but this certificates should have already been generated for you).
* `logging.conf`: Python logging config.
* `data.db`: SQLite Database file which contains the config.

The three main folders (`manager`, `webinterface` and `worker`) each contain a `config.json` file which contains some configuration values for each component to start. More information about the `config.json` files can be found [here](Config-Files).

**Next Step:** [Starting SecPi](Starting-SecPi)