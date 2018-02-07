**Previous Step:** [Downloading the Project](Installation-Download)


This section describes which requirements need to be installed before the installation and which will be installed during the installation. Make sure that your SD card has at least 8GB of memory. You might have to [expand the filesystem](http://elinux.org/RPi_raspi-config#expand_rootfs_-_Expand_root_partition_to_fill_SD_card) on the Pi because when you write the image not all of the space is used.

## Required OS Packages

The following packages are required before the installation:
* `rabbitmq-server`: Message Queueing Server (communication between manager, webinterface and worker). **Only required on manager!**
* `python-pip`: installation tool for python modules
* `python-dev`: required for netifaces python module
* `python-openssl`: already installed on Raspberry Pi but not on Banana Pi

To install on debian/raspbian:
```
apt-get -y update
apt-get -y install python-pip python-dev python-openssl python-pygame rabbitmq-server pigpio python-pigpio python3-pigpio

systemctl enable pigpiod
```
Make sure that your pip version is >1.5 because otherwise the installation of the tweepy module will fail. To update your pip version type `pip install 'pip>1.5' --upgrade`.

## Installed Python Packages
Following packages will be automatically installed during the installation using pip:
```
CherryPy>=3.8.0
CherryPy-SQLAlchemy>=0.5.2
Mako>=1.0.1
pika>=0.9.14
python-dateutil>=1.5
pytz
SQLAlchemy>=1.0.4
tweepy
logging
netifaces
python-gsmmodem
```
For an always up to date list see [the source code](../blob/master/requirements.txt).


**Next Step:** [Installing SecPi](Installation-SecPi)