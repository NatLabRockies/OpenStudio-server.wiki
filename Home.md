## Introduction
OpenStudio Server is a web application and distributed computing tool intended to make parametric analysis of building energy models accessible to engineers via [OpenStudio PAT](http://nrel.github.io/OpenStudio-user-documentation/reference/parametric_studies/) GUI and a bundled web dashboard. OpenStudio Server analyses are defined by PAT projects.  Each analysis may include many OpenStudio simulations, as determined by project configuration.


## Support and Intended Usage
Support for OpenStudio Server is only available when it is deployed and run according to intended usage, as detailed below. To report an issue that you are experiencing with supported OpenStudio Server usage, please refer to our [Contribution Guide](https://github.com/NREL/OpenStudio-server/blob/develop/CONTRIBUTING.md).

#### Intended Usage: Deployment
There are three supported ways to run OpenStudio Server:
1. Locally:  PAT comes bundled with a local OpenStudio Server instance.  This can run small-scale [todo, ry or nick add number] analyses on the machine where PAT is installed.  
2. Remotely on AWS using an Amazon Machine Image available via a drop down in the PAT UI, or
3. Remotely on dedicated hardware using Docker Swarm. **This option is only recommended for teams that are comfortable using Docker, Linux shell scripting, and the basics of a web application stack.**  [todo link to documentation]

#### Intended Usage: Scale
[todo - ry edit]
OpenStudio Server is recommended for analyses that run fewer than 150,000 OpenStudio simulations. The application stack has been optimized for small- to medium-scale parametric analyses managed via PAT and with results browseable via the included web server.  Larger analyses may benefit from an alternate stack.

#### Intended Usage: Algorithmic vs Batch Jobs
[todo - nick edit]
OpenStudio Server is intended first and foremost to support algorithmic analysis of models.  While it supports batch processing of up to 150,000 models, this is not the primary purpose of the tool.
