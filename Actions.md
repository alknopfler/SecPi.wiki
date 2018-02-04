An action is a python script which is executed after a sensor detected something. Similar to the Sensor class the Action class is an abstract base class which can be used to create custom actions:

```python
from tools.action import Action

class MyAction(Action):
```

The parameters of an action are:
* **id:** The ID of the action in the database.
* **params:** A dict which contains additional parameters for the action (e.g. the path were data should be stored). This parameters are defined on the webinterface.

There are two functions which have to be overriden:
```python
def execute(self):
def cleanup(self):
```
* **execute:** When an alarm is raised the manager sends the execute command to all workers in order for them to execute their actions. E.g. taking pictures with the webcam.
* **cleanup:** When a new config is activated the old setup has to be deactivated and previously used resources should be cleaned up. E.g. GPIO pins of a buzzer should be cleaned up.