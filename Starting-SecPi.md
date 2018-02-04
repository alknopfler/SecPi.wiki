This page describes how to start and stop the SecPi services and how to find some common problems.

# Installed Services
For each component there is a startup script installed under `/etc/init.d/`. Additionally a service file for Systemd is installed under `/etc/systemd/system`.

Following three startup scripts are installed (for a complete installation):
* `/etc/init.d/secpi-manager`: used to start the manager
* `/etc/init.d/secpi-webinterface`: used to start the webinterface
* `/etc/init.d/secpi-worker`: used to start the worker

All scripts support the default service command: `start`, `stop`, `restart`, `status`

# First Start
After a new install you should start the manager and webinterface first. You will have to do some configuration before you can start the worker.

To start the two service enter the following commands:
```
/etc/init.d/secpi-manager start
/etc/init.d/secpi-webinterface start
```

After configuring the necessary things (see [Configuration](Configuration)) you can start the worker:
```
/etc/init.d/secpi-worker start
```


# Common Problems
If there is an error in the initial config file sometimes the service fails to start. To check if the service is working use the `status` command of the startup scripts:
```
Mon Feb 08 23:37:53 root@raspberrypi2 on /dev/pts/0
/opt/secpi# /etc/init.d/secpi-manager status
● secpi-manager.service - LSB: SecPi Manager
   Loaded: loaded (/etc/init.d/secpi-manager)
   Active: active (exited) since Mon 2016-02-08 23:37:53 CET; 1s ago
  Process: 11181 ExecStop=/etc/init.d/secpi-manager stop (code=exited, status=0/SUCCESS)
  Process: 12838 ExecStart=/etc/init.d/secpi-manager start (code=exited, status=0/SUCCESS)

Feb 08 23:37:53 raspberrypi2 secpi-manager[12838]: Starting system secpi-manager daemon:.
Feb 08 23:37:53 raspberrypi2 systemd[1]: Started LSB: SecPi Manager.
```

If the process is marked as **_"active (exited)"_** it is likely that there was an error during startup. First check the log file of the component under `/var/log/secpi/`. If there are no new entries in the file the startup probably fails before the logging is even configured.

To check the error you have to manually start the python scripts. This can be done using the following commands (pick the one for the component you are debugging).
```
python /opt/secpi/manager/manager.py /opt/secpi
python /opt/secpi/webinterface/main.py /opt/secpi
python /opt/secpi/worker/worker.py /opt/secpi
```
All three scripts require the path to the installation directory as an argument passed to it.

Now you should be able to see the exception that is thrown and can check the appropriate config value in the `config.json` file of your component. You can cancel the execution of the script by pressing `Ctrl+c`.

**When you try to start the service again it is important to use the `restart` command! If you just use `start` the system thinks it is already active and won't start it again!**

### Valid Status
The following is an example of a valid status output:
```
Mon Feb 08 23:38:20 root@raspberrypi2 on /dev/pts/0
/opt/secpi# /etc/init.d/secpi-manager status
● secpi-manager.service - LSB: SecPi Manager
   Loaded: loaded (/etc/init.d/secpi-manager)
   Active: active (running) since Mon 2016-02-08 23:38:20 CET; 1s ago
  Process: 12917 ExecStop=/etc/init.d/secpi-manager stop (code=exited, status=0/SUCCESS)
  Process: 12924 ExecStart=/etc/init.d/secpi-manager start (code=exited, status=0/SUCCESS)
   CGroup: /system.slice/secpi-manager.service
           └─12929 python /opt/secpi/manager/manager.py /opt/secpi

Feb 08 23:38:20 raspberrypi2 secpi-manager[12924]: Starting system secpi-manager daemon:.
Feb 08 23:38:20 raspberrypi2 systemd[1]: Started LSB: SecPi Manager.
```
The service is marked as **_"active (running)"_** and the spawned process with its process ID is shown.

**Next Step:** [Configuration](Configuration)