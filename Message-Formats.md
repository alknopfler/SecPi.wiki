## Log Message

* Queue: `log`
* Format: JSON
* Required Fields: all
* Sender: Worker
* Listener: Manager

```
{
	"sender": "<string>",
	"msg": "<string>",
	"level": <int>,
	"datetime": "<date as string>"
}
```

## Alarm

* Queue: `alarm`
* Format: JSON
* Required Fields: all
* Sender: Worker
* Listener: Manager

```
{
	"pi_id": <int>,
	"sensor_id": <int>,
	"message": "<string>"
}
```

## On/Off

* Queue: `on_off`
* Format: JSON
* Required Fields: all
* Sender: Webinterface
* Listener: Manager

```
{
	"active_state": <bool>
}
```

## Action

* Queue: `<pi_id>_action`
* Format: JSON
* Required Fields: `datetime`
* Sender: Manager
* Listener: Worker

```
{
	"msg": "<string>",
	"datetime": "<date as string>"
}
```

## Data

* Queue: `data`
* Format: Binary
* Required Fields: 
* Sender: Worker
* Listener: Manager

```
file as byte array
```
