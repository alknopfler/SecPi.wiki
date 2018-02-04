A sensor is a small python script which listens on something and generates an alarm.
This is implemented using an abstract base class from which custom sensors can be derived. The base class can be imported from the tools module like this:
```python
from tools.sensor import Sensor
```
Then a new derived class can be created:
```python
class MyCoolSensor(Sensor):
```

The init method gets three parameters passed to it like this:
```python
def __init__(self, id, params, worker):
	super(MyCoolSensor, self).__init__(id, params, worker)
```

* __id__: The ID of the sensor in the database.
* __params__: A dict which contains additional parameters for the sensor (e.g. the GPIO pin for a GPIO sensor). This parameters are defined on the webinterface. The init method of the Sensor class saves a reference to the params in `self.params`
* __worker__: A reference to the worker so an alarm can be triggered. This is also saved in the init method of the Sensor class as `self.worker`.
It is important to call the init method of the parent class so these variables are set up correctly.

There are two methods that have to be overriden:
```python
def activate(self):
def deactivate(self):
```

* __activate__: This method is called when the sensor should start to listen to events and post alarms.
* __deactivate__: This method is called when the sensor should stop listening to events. This is used to clean up any possible open connections, because after a call to this method the sensor object might be destroyed.

The base class has an `alarm` method that can be called to send an alarm to the manager:
```python
self.alarm("My sensor detected an event!")
``` 
