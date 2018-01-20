# OpenStudio Server Wiki

This wiki should cover (primarily) four topics: legacy vagrant based AMI generation, docker based deployment (multi-platform), CLI use (via [/bin/openstuido-meta](https://github.com/NREL/OpenStudio-server/blob/dockerize/bin/openstudio_meta)) and the server API. These sections will be added over time.

## CLI Use

The CLI is primarily used for three actions against two sets of targets. The actions are:
* start an openstudio-server instance
* stop an openstudio-server instance
* submit / run an analysis on an openstudio-server instance

while the targets are:
* local (on the local computer's metal, not containerized or via a VM)
* remote (on a hosted server, potentially managed / provided by a third party)

To begin using the CLI, please see the [[getting-started|CLI#getting-started]] section of the CLI wiki. For help starting / stopping the server against local targets please see the [[local|CLI#local]] section, and for remote targets please see the [[remote|CLI#remote]] section. For details on submitting jobs / analyses, please refer to the [[jobs|CLI#jobs]] section.

## User deployment of the OpenStudio Server via docker

Using the OpenStudio Server on personal or enterprise hardware requires that the user have a moderate background in configuring the computing resources in question. See the [[caveat|User-OpenStudio-Server-Deployment#caveat-lector]] section of the wiki for more details. Generally speaking, the actions required when managing a user deployment are:
* [[configuring and deploying|User-OpenStudio-Server-Deployment#creating-the-docker-deployment]] the server after installing docker and cloning the openstudio-server repository
* [[redeploying|User-OpenStudio-Server-Deployment#sample-script-for-restarting-the-openstudio-server]] the server should it begin to behave abnormally
* [[resetting the docker environment|User-OpenStudio-Server-Deployment#resetting-the-docker-environment]] should a redeployment fail to resolve issues

Should issues persist after attempting the above, please file an issue in the openstudio-server repository.
