OpenStudio Server can be deployed to machines running Docker.

1. Ensure that your target machine is running the versions of Docker client and server indicated in the [Packer template.](https://github.com/NREL/OpenStudio-server/blob/develop/docker/deployment/user_variables.json.template).

1. Copy [docker-compose.deploy.yml](https://github.com/NREL/OpenStudio-server/blob/master/docker-compose.deploy.yml) to the  target machine.  The below assumes it has been copied to `$HOME`.

1. log in to the target machine.

1. Initialize Docker Swarm:
```sh
$ docker swarm init
Swarm initialized: current node (ud4ke0ytm8w9odxmj95a0meqs) is now a manager.
<remainder omitted>
```
5. Set the key deployment variables according to 
 * `AWS_MAX_REQUESTS`: round((number_of_cpus + 10) * 1.2)
 * `AWS_MONGO_CORES`: ceil(number_of_cpus / 64)
 * `AWS_WEB_CORES`: ceil(number_of_cpus / 32)
 * `AWS_MAX_POOL`: 16 * WEB_CORES
 * `AWS_REX_MEM`: 512 * MAX_POOL
 * `OS_SERVER_NUMBER_OF_WORKERS`: number_of_cpus - WEB_CORES - MONGO_CORES - 3

6. Deploy the stack
```sh
$ docker stack deploy osserver --compose-file=$HOME/docker-compose.deploy.yml
Creating service osserver_worker
Creating service osserver_rserve
Creating service osserver_db
Creating service osserver_web
Creating service osserver_web-background
````
7. Confirm that stack is running:
````sh
$ docker service ls
... add output here
````
8. Wait until web application is responding on port 80 and then scale workers
````sh
$ while ( nc -zv 127.0.0.1 80 3>&1 1>&2- 2>&3- ) | awk -F ":" '$3 != " Connection refused" {exit 1}'; do sleep 5; done

$ docker service scale osserver_worker=42
osserver_worker scaled to 42
````


### Sample script for restarting the OpenStudio Server

This script will automate restarting the OpenStudio Server application if it has not crashed unexpectedly. If it has, please follow the instructions in the reset section.

```sh
#!/bin/bash -e
cd $HOME
docker stack rm osserver
while [ $(docker ps -q | wc -l) != 1 ]; do sleep 5; done
sleep 10
docker volume rm osdata
docker volume rm dbdata
docker stack deploy osserver --compose-file=$HOME/docker-compose.deploy.yml
while ( nc -zv 127.0.0.1 80 3>&1 1>&2- 2>&3- ) | awk -F ":" '$3 != " Connection refused" {exit 1}'; do sleep 5; done
docker service scale osserver_worker=42
echo 'osserver stack redeployed'
```
