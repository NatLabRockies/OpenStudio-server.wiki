# Configuring and resetting user docker deployments

This document assumes that you have installed the version of the docker client and server indicated in the [Packer template.](https://github.com/NREL/OpenStudio-server/blob/develop/docker/deployment/user_variables.json.template) For details on this process, please refer to the [official docker documentation](https://docs.docker.com/engine/installation/) for your platform.

### Scope

This document is an attempt to list the steps required to reset your docker environment should unknown errors begin to arise on locally managed hardware platforms. NREL does not have a supported turn-key solution for local deployments of the OpenStudio Server. As such, use of this product on user-owned systems requires the user to gain a moderate level of systems administration expertise. While this document is an effort to provide steps for managing deployments following a serious failure, the user is encouraged to gain some familiarity over time with diagnosing causes of failures by utilizing common system and log monitoring tools for their specific platforms. The OpenStudio Server is sufficiently extensible as to result in hardware level faults, which can be extremely difficult to diagnose. Should a workflow which faults on user-managed systems complete on AWS, hardware & operating configuration limitations may likely be at fault, and may not be supported.

Besides running out of storage space on the device, the following sections aim at providing help on challenges faced by the majority of users. It is expected that this documentation will be updated and improved over time. Everyone is expected to contribute to this documentation if helpful to the other users.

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

### Creating the docker deployment
Begin by pulling the version of OpenStudio Server you wish to deploy. In this example, we will provision 2.4.0
```sh
$ docker pull registry:2.6
2.6: Pulling from library/registry
81033e7c1d6a: Pull complete
<remainder omitted>

$ docker pull nrel/openstudio-server:2.4.0
2.4.0: Pulling from nrel/openstudio-server
556ab54f6580: Downloading [========================>                          ]  35.48MB/72.94MB
<remainder omitted>

$ docker pull nrel/openstudio-rserve:2.4.0
2.4.0: Pulling from nrel/openstudio-rserve
556ab54f6580: Already exists
<remainder omitted>

$ docker pull mongo
Using default tag: latest
latest: Pulling from library/mongo
c4bb02b17bb4: Extracting [=======================================>           ]  23.59MB/30.11MB
<remainder omitted>
```

Next, the docker swarm must be started and the local swarm registry populated with the retrieved docker images.
```sh
$ docker volume create --name=regdata
regdata

$ docker swarm init
Swarm initialized: current node (ud4ke0ytm8w9odxmj95a0meqs) is now a manager.
<remainder omitted>

$ docker service create --name registry --publish 5000:5000 --mount type=volume,source=regdata,destination=/var/lib/registry registry:2.6
tmbrl9pug5csb6e1oqm7ce38o

$ docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS               NAMES
6768c9b7d66a        registry:2.6        "/entrypoint.sh /e..."   32 seconds ago      Up 32 seconds       5000/tcp            registry.1.pyjn5mzjak49thgu0zkth3hma

$ docker tag nrel/openstudio-server:2.4.0 127.0.0.1:5000/openstudio-server

$ docker tag nrel/openstudio-rserve:2.4.0 127.0.0.1:5000/openstudio-rserve

$ docker tag mongo:latest 127.0.0.1:5000/mongo

$ docker push 127.0.0.1:5000/openstudio-server
The push refers to a repository [127.0.0.1:5000/openstudio-server]
ce3f35e89ebc: Pushed
<remainder omitted>

$ docker push 127.0.0.1:5000/openstudio-rserve
The push refers to a repository [127.0.0.1:5000/openstudio-rserve]
cd0100b7aa1c: Pushed
<remainder omitted>

$ docker push 127.0.0.1:5000/mongo
The push refers to a repository [127.0.0.1:5000/mongo]
42aa42432668: Pushed
<remainder omitted>
```

Finally, we copy in the docker-compose yml file to a convenient location (`$HOME` in this example) and configure several key deployment variables in it deploying the swarm. The keys should be set as follows:
 * `AWS_MAX_REQUESTS`: round((number_of_cpus + 10) * 1.2)
 * `AWS_MONGO_CORES`: ceil(number_of_cpus / 64)
 * `AWS_WEB_CORES`: ceil(number_of_cpus / 32)
 * `AWS_MAX_POOL`: 16 * WEB_CORES
 * `AWS_REX_MEM`: 512 * MAX_POOL
 * `AWS_OS_SERVER_NUMBER_OF_WORKERS`: number_of_cpus - WEB_CORES - MONGO_CORES - 3

In the example below vim is used. If you prefer emacs or another editor, please employ it. After the stack is deployed, wait for port 80 to be available, and then scale the worker containers to the value of `AWS_OS_SERVER_NUMBER_OF_WORKERS`. At this point, visit the OpenStudio Server Management Console node page and refresh until the correct number of worker containers are registered. The OpenStudio Server is at that point reconfigured.

```sh
$ cp /path/to/openstudio-server/docker/deployment/docker-compose.aws.yml $HOME/docker-compose.yml

$ sed -i 's/localhost/127.0.0.1/g' $HOME/docker-compose.yml

$ vi $HOME/docker-compose.yml

$ docker stack deploy osserver --compose-file=$HOME/docker-compose.yml
Creating service osserver_worker
Creating service osserver_rserve
Creating service osserver_db
Creating service osserver_web
Creating service osserver_web-background

$ docker service ls
ID                  NAME                      MODE                REPLICAS            IMAGE                                     PORTS
7ekviy349i50        osserver_db               replicated          1/1                 127.0.0.1:5000/mongo:latest               *:27017->27017/tcp
em5x3tglhn1d        osserver_rserve           replicated          1/1                 127.0.0.1:5000/openstudio-rserve:latest
5q220xctbzhh        osserver_web              replicated          1/1                 127.0.0.1:5000/openstudio-server:latest   *:80->80/tcp,*:443->443/tcp,*:8080->80/tcp
zetf796y6i62        osserver_web-background   replicated          1/1                 127.0.0.1:5000/openstudio-server:latest
wrl081fndoxl        osserver_worker           replicated          1/1                 127.0.0.1:5000/openstudio-server:latest
tmbrl9pug5cs        registry                  replicated          1/1                 registry:2.6                              *:5000->5000/tcp

$ while ( nc -zv $internalip 80 3>&1 1>&2- 2>&3- ) | awk -F ":" '$3 != " Connection refused" {exit 1}'; do sleep 5; done

$ docker service scale osserver_worker=42
osserver_worker scaled to 42

$ docker service ls
ID                  NAME                      MODE                REPLICAS            IMAGE                                     PORTS
7ekviy349i50        osserver_db               replicated          1/1                 127.0.0.1:5000/mongo:latest               *:27017->27017/tcp
em5x3tglhn1d        osserver_rserve           replicated          1/1                 127.0.0.1:5000/openstudio-rserve:latest
5q220xctbzhh        osserver_web              replicated          1/1                 127.0.0.1:5000/openstudio-server:latest   *:80->80/tcp,*:443->443/tcp,*:8080->80/tcp
zetf796y6i62        osserver_web-background   replicated          1/1                 127.0.0.1:5000/openstudio-server:latest
wrl081fndoxl        osserver_worker           replicated          42/42               127.0.0.1:5000/openstudio-server:latest
tmbrl9pug5cs        registry                  replicated          1/1                 registry:2.6                              *:5000->5000/tcp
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
