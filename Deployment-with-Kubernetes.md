# Deployment with Kubernetes

## Summary
With the 3.1 release, cloud-based deployment of OpenStudio Server will be updated to leverage the widely adopted open source tools, Kubernetes and Helm.   **The 3.1 release of OpenStudio Server (OSS), corresponding to the 3.1 release of OpenStudio, will no longer include code to stop and start remote AWS instances.** Applications like the Parametric Analysis Tool (PAT) will still be able to connect to cloud-based OSS instances ("Existing Remote Server" option) but management of these instances will be handled independently via Kubernetes and Helm charts.  The [openstudio-server-helm](https://github.com/NREL/openstudio-server-helm) repo provides documentation and scripts to facilitate deployment and debugging of OSS on a variety of cloud platforms.

  

## Background

Through version 3.0, cloud-based deployments of OpenStudio Server (OSS) have been managed via the `openstudio_meta start_remote` and `stop_remote` commands included in the OSS codebase.  These deploy Amazon Machine Image (AMI) builds of the OSS stack, including Docker Swarm for stack configuration and management.  There are a couple disadvantages to this approach:
 - AMIs are not compatible with cloud providers other than Amazon Web Services.
 - Code for building and publishing these AMIs is part of the OSS codebase, making updates and minor tweaks focused on deployment tweaking unwieldy. 
 - Debugging these AMI-based deployments requires understanding of the OSS Docker Swarm configuration specifics and precludes any standardized access to logs or other diagnostics for the deployed stack.  


[Kubernetes](https://kubernetes.io/) as a tool for orchestrating Docker-based deployments has matured significantly since OSS cloud-based deployment was first developed.  All major cloud providers now support Kubernetes services.  Kubernetes allows for dynamic scaling of workers, opening up opportunities for a single OSS deployment to use variable resources as required by the analysis load.


[Helm](https://helm.sh/) provides a management layer for Kubernetes, allowing for “Helm Charts” to be shared across users.  For deployment and management of OSS clusters, this means that any customization can be encapsulated in Helm configuration, decoupled from the main OSS codebase.  Moving to Helm for Kubernetes deployment allows users to leverage existing Helm charts for common use cases related to generic Kubernetes clusters, like debugging and status checks. The [openstudio-server-helm](https://github.com/NREL/openstudio-server-helm) repo provides documentation and scripts to facilitate deployment and debugging of OSS on a variety of cloud platforms.

