## RabbitMQ

Configuration for RabbitMQ Server with SSL.
Edit `/etc/rabbitmq/rabbitmq.config`:

	[
	  {rabbit, [
	     {ssl_listeners, [5671]},
	     {ssl_options, [{cacertfile,"/opt/secpi/certs/ca/cacert.pem"},
	                    {certfile,"/opt/secpi/certs/mq-server.secpi.local.cert.pem"},
	                    {keyfile,"/opt/secpi/certs/mq-server.secpi.local.key.pem"},
	                    {verify,verify_peer},
	                    {fail_if_no_peer_cert,false}]}
	   ]}
	].

The installer automatically generates a certificate authority and the required certificates. There is also a `gen_cert.sh` script which generates a certificate for a worker. It can be used as following:
```
gen_cert.sh <name> <extensions>
e.g.: (for a worker)
gen_cert.sh worker2.secpi.local client
```
For more information and scripts see: https://github.com/Berico-Technologies/CMF-AMQP-Configuration


Add User:
```
rabbitmqctl add_user secpi <password>
rabbitmqctl set_permissions secpi ".*" ".*" ".*"
```

Enable Web Admin:
```
rabbitmq-plugins enable rabbitmq_management
```

Make secpi user admin:
```
rabbitmqctl set_user_tags secpi administrator
```

Create and move certificates: e.g. /etc/rabbitmq/ssl.  
Make sure your SD card has at least 8 GB of memory. (needed for rabbitmq)  

## WebUI  

Make sure that you have a .htdigest file for authentication. The file can be created with the corresponding script in the webinterface directory (`./create_htdigest.sh <username> <password>`).

## Miscancelous  

Make sure your Pi's have synced times.  
Create the directories you need: /var/tmp/secpi_data, /var/tmp/manager and logging directory