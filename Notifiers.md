The notifier is a python script which is executed on the manager when an alarm was raised in order to send an alert with some information to the owner. When an alarm is raised there will be a configured time interval (default is 30 seconds) where the manager waits for data which is produced by the actions on the workers. Afterwards all configured notifiers will send their notifications.  
The Notifiers class is an abstract class which can be used to create custom notifications:  
```python
from tools.notifier import Notifier

class MyNotification(Notifier):
```
The parameters of a notifier are:
* **id:** The ID of the notifier/notification in the database.
* **params:** A dict which contains additional parameters for the notifier/notification (e.g. settings for the mail server). This parameters are defined on the webinterface.

There are two functions which have to be overriden:
```python
def notify(self, info):
def cleanup(self):
```
* **notify:** The notify method contains the code to inform the owner that an alarm has occurred. The info parameter is a dictionary which contains information about which sensor on which worker raised the alarm.
* **cleanup:** When a new config is activated the old setup has to be deactivated and previously used resources should be cleaned up. E.g. Closing the connection to the USB modem