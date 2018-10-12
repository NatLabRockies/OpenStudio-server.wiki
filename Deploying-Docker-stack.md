OpenStudio Server can be deployed to machines running Docker.

1. Ensure that your target machine is running the versions of Docker client and server indicated in the [Packer template.](https://github.com/NREL/OpenStudio-server/blob/develop/docker/deployment/user_variables.json.template).

1. Create docker-compose.yml on target machine.  This defines the Docker stack to deploy. These instructions assume the file is present at `$HOME/docker-compose.yml`. The file should be created by copying [docker-compose.aws.yml](https://github.com/NREL/OpenStudio-server/blob/master/docker/deployment/docker-compose.aws.yml) and updating all image names to match [docker-compose.deploy.yml](https://github.com/NREL/OpenStudio-server/blob/master/docker-compose.deploy.yml).  To specify a specific version of OpenStudio Server, update the `:latest` tag to appropriate version.  For example `image: nrel/openstudio-server:2.7.0`.

1. log in to the target machine.

1. Initialize Docker Swarm:
```sh
$ docker swarm init
Swarm initialized: current node (ud4ke0ytm8w9odxmj95a0meqs) is now a manager.
<remainder omitted>
```
5. Set the environment variables used for configuring the deployment.  Suggested values are:
 * `AWS_MAX_REQUESTS`: round((number_of_cpus + 10) * 1.2)
 * `AWS_MONGO_CORES`: ceil(number_of_cpus / 64)
 * `AWS_WEB_CORES`: ceil(number_of_cpus / 32)
 * `AWS_MAX_POOL`: 16 * WEB_CORES
 * `AWS_REX_MEM`: 512 * MAX_POOL
 * `AWS_OS_SERVER_NUMBER_OF_WORKERS`: number_of_cpus - WEB_CORES - MONGO_CORES - 3

6. Deploy the stack
```sh
$ docker stack deploy osserver --compose-file=$HOME/docker-compose.yml
Creating service osserver_worker
Creating service osserver_rserve
Creating service osserver_db
Creating service osserver_web
Creating service osserver_web-background
Creating service osserver_queue
````
7. Confirm that stack is running:
````sh
$ docker service ls
ID                  NAME                      MODE                REPLICAS            IMAGE                           PORTS
ubq7vw1ikcuj        osserver_db               replicated          1/1                 mongo:3.4.10                    *:27017->27017/tcp
i3mw78ht7ao1        osserver_queue            replicated          1/1                 redis:4.0.6                     *:6379->6379/tcp
fx0cz4rogbdn        osserver_rserve           replicated          0/1                 nrel/openstudio-rserve:latest
i067gzxmrnde        osserver_web              replicated          0/1                 nrel/openstudio-server:latest   *:80->80/tcp, *:443->443/tcp
fxt4x9haeamd        osserver_web-background   replicated          0/1                 nrel/openstudio-server:latest
xbk3bw4iaakc        osserver_worker           replicated          0/1                 nrel/openstudio-server:latest
````
8. Wait until web application is responding on port 80 and then scale workers.  
````sh
$ while ( nc -zv 127.0.0.1 80 3>&1 1>&2- 2>&3- ) | awk -F ":" '$3 != " Connection refused" {exit 1}'; do sleep 5; done

$ docker service scale osserver_worker=$AWS_OS_SERVER_NUMBER_OF_WORKERS
osserver_worker scaled to 42
````

