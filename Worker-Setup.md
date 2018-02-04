A worker can run on the same system as the manager, but can also be deployed on another system in the network. In any case the worker doesn't know its Pi ID and other config parameters in the beginning. For this case we implemented an initial config deployment mode where a worker will send its IP addresses to the manager in order to get its configuration. The manager will do a lookup for the Pi ID for the given address and send back the configuration file for the worker. After this initial deployment is completed the worker is fully functional.  

### Deploying another worker
When deploying a worker which is not running on the same system as the manager the certificates for the new worker have to be created on the manager and transferred to the new worker (e.g. via `scp`). To generate a new certificate execute `/opt/secpi/gen_cert.sh workerX.secpi.local client` where X can be a continuous number. Afterwards the generated files `worker2.secpi.local.cert.pem`, `worker2.secpi.local.key.pem` and the CA certificate `cacert.pem` have to be transferred to the new worker (`/opt/secpi/certs/`) and the config file (`/opt/secpi/worker/config.json`) has to be adapted:
```json
{
     "rabbitmq":{
         "master_ip": "192.168.0.102",
         "master_port": 5671,
         "user": "secpi",
         "password": "S3cP1",
         "cacert": "cacert.pem",
         "certfile": "worker2.secpi.local.cert.pem",
         "keyfile": "worker2.secpi.local.key.pem"     
     } 
}
```

**Next Step:** [Activating SecPi](Activating-SecPi)