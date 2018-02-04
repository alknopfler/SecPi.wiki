After you have [started](Starting-SecPi) the webinterface you can begin to configure your setup. The first thing you have to do is configure your workers.

# Configuring a Worker
Click on the "Worker" tab of the webinterface to show the list of workers and the assigned [actions](Actions).

![Workers Webinterface](http://i.imgur.com/4YZr9qJ.png)

With a click on the green plus button you can add a new worker. It will show you a popup window which you have to fill in:

![Configure Worker](http://i.imgur.com/MCKS7XD.png)

You have to enter the following data:
* **Name:** A name for the worker. This can be freely defined.
* **IP Address:** This is the IP address of the worker. This one will be used to identify the worker on it's first start. It will get its Pi ID at the first start and remember it for the next time.
* **Description:** A description for your worker (maybe something like "at the front door", "at the garage" etc.)
* **Active:** If the worker is active or not. You can deactivate a worker completely with this checkbox.

With a click on the save button, the data is written to the database and shown in the table:

![list of workers](http://i.imgur.com/apX5dji.png)

Now you can also see the _Edit_, _Delete_ and _Copy_ buttons next to each line. With this button you can modify each line. The table you edit is automatically refreshed. If some data isn't showing up, you can manually refresh the table with the blue button on the top right.

![Editing buttons](http://i.imgur.com/pJIWAMX.png)

After adding something to one table, you have to refresh the association table if you want to change something in it. This is due to technical reasons and should be fixed in a future release (see issue #27).

# Setups, Zones and Sensors
Now that you have added a worker you can start to configure your sensors. On the setups tab you will see the following things:

![setups zones and sensors](http://i.imgur.com/QQEYJjf.png)

For more information about Setups, Zones and Sensors check out the [Introduction](Introduction#setups-zones--sensors).
First you have to create a Setup, then one or more Zones and then the Sensors with its Parameters.

## Setup
A setup just consists of a name and a description.

![new setup](http://i.imgur.com/dFyxzfw.png)

## Zone
Next create one or two new zones, depending on your setup.

![new zones](http://i.imgur.com/pH5GQWl.png)

## Setups <--> Zones
Next we have to add the associations between the setups and the zones. For this you might have to refresh the association table between the setups and the zones:

![setups and zones association](http://i.imgur.com/kTbllgo.png)

You will see a list of all setups and can add new zones to it with the green plus button. Now add all the zones to the setups you need.

![adding zones to setups](http://i.imgur.com/xr1D8Bq.png)

Now your "Setups <--> Zones" should look something like this:

![setups and zones](http://i.imgur.com/Gs3qg1f.png)

## Sensor
Now you can add some sensors to your setup. This is a little bit more complicated and requires some more information. But this guide will help you configure your sensors.

When adding a new sensor you will see this input dialog:

![new sensor](http://i.imgur.com/AmcfSsR.png)

You can already see an example configuration in the screenshot. This will add a GPIO sensor to the first zone. Currently you have to remember the ID of your worker and the zone you want the sensor to be in. (This might be replaced with names in a future release.)

Following things have to be configured:
* **Name:** A name for the sensor.
* **Description:** A description for the sensor.
* **Zone ID:** The ID of the zone you want to add the sensor to. The ID can be found in the first column of the zones table.
* **Worker ID:** The ID of the worker the sensor is attached to. The ID can also be found in the first column of the workers table on the "Workers" tab.
* **Class:** The name of the sensor class you want to use. For available classes see the [wiki page](Available-Classes).
* **Module:** The module of the sensor class. Also see the [wiki page](Available-Classes).

### Sensor Parameters
Most of the sensor will require some additional input. The parameters below the sensor are exactly for this. The parameters always have a key, value and description as well as an reference ID which references a sensor.

![sensor parameter](http://i.imgur.com/jpHRbBv.png)

The description can be left blank on most of the objects you create.

To find out which parameters a sensor requires, please visit the [Available Classes](Available-Classes) and/or the specific sensor wiki page.

Now that you have added the required parameters your table should look something like this:

![parameters](http://i.imgur.com/urwpkUg.png)

# Actions
Now that you have setup your sensors you might want to setup your actions. An action is something a worker does, reacting to an alarm. For information about the available actions check [this](Available-Classes) wiki page.

The config can be found under the "Actions" tab. An action is quite similar to a sensor in case of configuring it:

![new action](http://i.imgur.com/ZaHUkyi.png)

The difference is, that you don't configure a worker or zone id here. You assign an action to a worker on the workers tab (will be described a bit later).

After adding an action, you also have to configure the parameters for it. This works completely the same as for sensors.

## Assigning Actions to Workers
The next step is to assign the actions to the workers. This happens on the "Workers" tab. On the top of the "Workers <--> Actions" you can add a new action to the worker. This works similiar to the configuration of the Setups/Zones.

![new worker action](http://i.imgur.com/nFdX6Ri.png)

This assigns the action to the worker:

![workers actions assignment](http://i.imgur.com/H4llhX5.png)

# Notifiers
The last step is to create a new notifiers. Notifiers are running on the manager and send a notification to you after an alarm has appeared and the actions were executed. The notifiers are executed after the actions because all the data that is generated by the actions (like photos from the webcam) will be attached to some of the notifiers (like e-mail).

Generally they are configured like actions:

![new notifier](http://i.imgur.com/rUrZ7bN.png)

They also have parameters like before.

The notifiers don't have to be assigned to a worker because they are executed on the manager. You can deactivate them by setting the "Active" property of a notifier.  

**Next Step:** [Worker Setup](Worker-Setup)
