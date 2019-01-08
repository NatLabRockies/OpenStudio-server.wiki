## Introduction
[todo] OpenStudio Server is a web application and distributed computing tool that provides: 

1. Mechanism to run OpenStudio simulations in the cloud using Amazon Machine Images
1. Algorithms to support Parametric Analysis [todo ]
1. Option for Docker-based deployment wherever Docker is supported.  **This option is only recommended for teams that are comfortable using Docker, Linux shell scripting, and the basics of a web application stack.**

## Support and Intended Usage
Support for OpenStudio Server is only available when it is deployed and run according to intended usage, as detailed below. To report an issue that you are experiencing with supported OpenStudio Server usage, please refer to our [todo add link] contribution guide.

#### Intended Usage: Deployment
There are three supported ways to run OpenStudio Server:
1. Locally:  PAT comes bundled with a local OpenStudio Server instance.  This can run small-scale [todo, add scale details] analyses on the machine where PAT is installed.  
2. Remotely on AWS using an AMI available via the PAT dropdown, or
3. Remotely on dedicated hardware as a Docker stack [todo add links]


#### Intended Usage: Scale
[todo revise]
OpenStudio Server is recommended for analyses that include fewer than 150,000 simulations.  (team: discuss number).  A simulation is a single OpenStudio model. Note that a single Parametric Analysis may run many simulations. OpenStudio Server is not optimized to scale beyond 150,000 simulations....

#### Intended Usage: Algorithmic vs Batch Jobs
[todo nick fill in]

### Table of Contents:
[todo add this?]
