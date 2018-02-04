Each component of the alarm system has its own `config.json` file. This file contains necessary information for the component to start.

## Common Configuration
Most important is the RabbitMQ configuration. An example configuration can be viewed here:
```json
	"rabbitmq":{
		"master_ip": "10.0.0.100",
		"master_port": 5672,
		"user": "secpi",
		"password": "secpi",
		"cacert": "ca/cacert.pem",
		"certfile": "manager.secpi.local.cert.pem",
		"keyfile": "manager.secpi.local.key.pem"
	}

```
The config contains the IP address and port of the RabbitMQ Server as well as the user and password and the certificates. This configuration is necessary for each component and is basically always the same. The only exceptions are the `certfile` and `keyfile` parameters. This should point to the individual certificates and keys for each component.

## Webinterface Configuration
The `config.json` file for the webinterface contains some additional parameters:
```json
"server_cert": "web.secpi.local.cert.pem",
"server_key": "web.secpi.local.key.pem",
"server_ca_chain": "ca/cacert.pem"
```
This are the certificate, key and CA certificate chain for the website. The certificate is used to serve the webinterface using HTTPS.


## Worker Configuration
The worker configuration is probably the most interesting and uninteresting file at once. It contains the most information, because the worker doesn't have direct database access, but this is also the reason why it isn't useful to edit this file. The configuration gets send to the workers automatically by the worker when a [setup](Introduction#setups-zones--sensors) is activated or deactived. The worker then overwrites the current `config.json` file to save the config for the next restart and/or if there is no connection to the manager.

The only thing that can be edited locally is the RabbitMQ configuration. This part of the configuration isn't received from the worker and always taken from the last known configuration.
