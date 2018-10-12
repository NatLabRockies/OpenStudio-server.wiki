# Configuring and resetting user docker deployments

This document assumes that you have installed the version of the docker client and server indicated in the [Packer template.](https://github.com/NREL/OpenStudio-server/blob/develop/docker/deployment/user_variables.json.template) For details on this process, please refer to the [official docker documentation](https://docs.docker.com/engine/installation/) for your platform.

### Scope

This document is an attempt to list the steps required to reset your docker environment should unknown errors begin to arise on locally managed hardware platforms. NREL does not have a supported turn-key solution for local deployments of the OpenStudio Server. As such, use of this product on user-owned systems requires the user to gain a moderate level of systems administration expertise. While this document is an effort to provide steps for managing deployments following a serious failure, the user is encouraged to gain some familiarity over time with diagnosing causes of failures by utilizing common system and log monitoring tools for their specific platforms. The OpenStudio Server is sufficiently extensible as to result in hardware level faults, which can be extremely difficult to diagnose. Should a workflow which faults on user-managed systems complete on AWS, hardware & operating configuration limitations may likely be at fault, and may not be supported.

Besides running out of storage space on the device, the following sections aim at providing help on challenges faced by the majority of users. It is expected that this documentation will be updated and improved over time. Everyone is expected to contribute to this documentation if helpful to the other users.

### Deploying with Docker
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
All set!  When you are done, remove the stack:
````sh
$ docker stack rm osserver
Removing service osserver_db
Removing service osserver_queue
Removing service osserver_rserve
Removing service osserver_web
Removing service osserver_web-background
Removing service osserver_worker
Removing network osserver_default
````


### Resetting the docker environment
First all self-healing deployments must be stopped by terminating all stacks and services, which will allow exiting swarm mode.

```sh
$ docker stack ls
NAME                SERVICES
osserver            5

$ docker stack rm osserver
Removing service osserver_db
Removing service osserver_rserve
Removing service osserver_web
Removing service osserver_web-background
Removing service osserver_worker
Removing network osserver_default

$ docker service ls
ID                  NAME                MODE                REPLICAS            IMAGE               PORTS
nd3zz8c0y4rn        registry            replicated          1/1                 registry:2.6        *:5000->5000/tcp

$ docker service rm $(docker service ls -q)
nd3zz8c0y4rn

$ docker swarm leave -f
Node left the swarm.
```

Next, remove all local artifacts, beginning with containers, followed by volumes, and ending with images.

```sh
$ docker ps -a
CONTAINER ID        IMAGE                                     COMMAND                  CREATED             STATUS                       PORTS               NAMES
e2bcca7269ea        127.0.0.1:5000/openstudio-server:latest   "rails-entrypoint ..."   2 days ago          Exited (137) 8 minutes ago                       osserver_web.1.xmrm7r647gl3x7b7eehkkagma

$ docker rm -f $(docker ps -aq)
e2bcca7269ea

$ docker volume ls
DRIVER              VOLUME NAME
local               dbdata
local               osdata
local               regdata

$ docker volume rm $(docker volume ls -q)
dbdata
osdata
regdata

$ docker image rm -f $(docker image ls -aq)
<output omitted>

$ docker image ls -a
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
```

Finally, examine the docker daemon configuration and confirm each option is specified as desired with the official [docker daemon](https://docs.docker.com/engine/reference/commandline/dockerd/) command line reference. In the example below, the configuration options to validate are `-H fd://`. The default options for AWS deployments are specified in the DOCKERD_OPTIONS environment variable in the [AMI build template.](https://github.com/NREL/OpenStudio-server/blob/develop/docker/deployment/openstudio_server_docker_base.json)

```sh
$ ps aux | grep dockerd
root      1234  x.y  m.n 1234567 123456 ?      Ssl  Jan01  01:23 /usr/bin/dockerd -H fd://
```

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
docker stack deploy osserver --compose-file=$HOME/docker-compose.yml
while ( nc -zv 127.0.0.1 80 3>&1 1>&2- 2>&3- ) | awk -F ":" '$3 != " Connection refused" {exit 1}'; do sleep 5; done
docker service scale osserver_worker=42
echo 'osserver stack redeployed'
```
