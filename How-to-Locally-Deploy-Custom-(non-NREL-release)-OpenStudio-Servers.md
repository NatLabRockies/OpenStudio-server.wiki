# Running Custom OpenStudio Server Deployments

To utilize unique or one-off builds of the OpenStudio Server, several steps are involved. First, new container(s) must be built for the custom deployment. It is highly recommend you test them to ensure they work as expected - see the appropriate section of the [README](https://github.com/NREL/OpenStudio-server#running-the-docker-ci-testing-locally). Next, the containers must be provisioned on the deployment server, and finally the server restarted with the newly provisioned containers.

### Building custom containers

To build custom containers, begin by making the desired changes to a checked out version of the codebase. When satisfied with the changes rebuild the server and rserve images, and tag them appropriately.

```sh
$ cd /path/to/checkout/dir/openstudio-server

$ docker build -t openstudio-server:custom-build .
Sending build context to Docker daemon  1.088GB
Step 1/72 : FROM ubuntu:14.04
 ---> 54333f1de4ed
<output omitted>

$ cd docker/R

$ docker build -t openstudio-rserve:custom-build .
Sending build context to Docker daemon  2.491MB
Step 1/24 : FROM ubuntu:14.04
 ---> 54333f1de4ed
 <output omitted>
```

### Transferring images to a remote server

If the custom containers were built on the server they will be deployed on, please skip this step. Otherwise, begin by creating an account with [DockerHub](https://hub.docker.com/). The username created will be referred to as `dockerhubuser` from now own. Once you have created and validated an account, log into dockerhub and create a new repository. Name two repositories, openstudio-server and openstudio-rserve, so that new public repositories named `dockerhubuser/openstudio-server` and `dockerhubuser/openstudio-rserve` exist. Next, log into docker hub from the client where the custom builds were created, retag the newly built images, and push them to the newly created repository. If you have already created and pushed to this repository, don't worry - your old image will be automatically overwritten!

```sh
$ docker login
Login with your Docker ID to push and pull images from Docker Hub. If you don't have a Docker ID, head over to https://hub.docker.com to create one.
Username: dockerhubuser
Password: 
Login Succeeded

$ docker tag openstudio-server:custom-build dockerhubuser/openstudio-server:custom-build

$ docker tag openstudio-rserve:custom-build dockerhubuser/openstudio-rserve:custom-build

$ docker push dockerhubuser/openstudio-server:custom-build
The push refers to repository [docker.io/dockerhubuser/openstudio-server]
f8e26af8383c: Preparing
 <output omitted>


$ docker push dockerhubuser/openstudio-rserve:custom-build
The push refers to repository [docker.io/dockerhubuser/openstudio-rserve]
bfd84443aca5: Preparing
 <output omitted>
```

### Deploying the custom containers

Once the above is accomplished, follow the guide presented in the [User OpenStudio Server Deployment](https://github.com/NREL/OpenStudio-server/wiki/User-OpenStudio-Server-Deployment#creating-the-docker-deployment) section, but instead of pulling containers from `nrel/openstudio-server` and `nrel/openstudio-rserve` use the newly created dockerhub account repositories `dockerhubuser/openstudio-server` and `dockerhubuser/openstudio-rserve`. This will result in a fully custom OpenStudio server deployment.
