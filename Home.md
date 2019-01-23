## Introduction

OpenStudio Server is a web application and distributed computing tool intended to make parametric analysis of building energy models accessible to architects, engineers, and designers via the [OpenStudio PAT](http://nrel.github.io/OpenStudio-user-documentation/reference/parametric_studies/) GUI and a web dashboard. OpenStudio Server analyses are defined by PAT projects.  Each analysis may include many OpenStudio simulations, as determined by project configuration.

## Support and Intended Usage

Support for OpenStudio Server is only available when it is deployed and run according to intended usage, as detailed below. To report an issue that you are experiencing with supported OpenStudio Server usage, please refer to our [Contribution Guide](https://github.com/NREL/OpenStudio-server/blob/develop/CONTRIBUTING.md).

#### Intended Usage: Deployment and Scale
There are three supported ways to run OpenStudio Server:

1. PAT Locally: PAT comes bundled with a local OpenStudio Server instance.  This can run small-scale set of non-algorithmic based simulations. Each simulation is pre-defined in PAT. OpenStudio Server running in locally can handle around 100 simulations per project. 
2. PAT Remotely: PAT provides the ability to run simulations on AWS using an Amazon Machine Image (AMI) available via a drop down in the PAT UI. The simulations can be pre-defined in PAT or can be a configured algorithm (e.g. sampling, optimization, calibration, etc.). OpenStudio Server running remotely on AWS can handle around 50,000 simulations. In general, the application stack has been optimized for small- to medium-scale parametric analyses managed via PAT.
3. OpenStudio Server Remotely: It is possible to run OpenStudio Server on dedicated hardware using Docker Swarm. **This option is only recommended for teams that are comfortable using Docker, Docker Swarm, Linux shell scripting, and the basics of a web application stack.**  OpenStudio Server Remotely is recommended for analyses that run fewer than 150,000 simulations. PAT can be used to create the AWS cluster and submit the analysis; however, PAT is not recommended for monitoring the status of the simulations or state of the hardware being used in the Docker Swarm, rather the results should be browsed via the included web server. Analyses larger than 150,000 simulations are known to experience a variety of scale related hardware issues and may benefit from an alternate stack (e.g. [BuildStock Batch](https://github.com/NREL/buildstockbatch) - documentation can be found [here](http://buildstock-batch.s3-website-us-west-2.amazonaws.com).)

#### Intended Usage: Algorithmic vs Batch Jobs

OpenStudio Server is intended first and foremost to support algorithmic analysis of models. An algorithmic job is a analysis that requires iteration on batches of simulations (e.g. calibrations, optimizations). If the analysis is nothing more than a set of already created simulation input files, then a batch simulation stack may be a better fit for the use case. OpenStudio Server has a few algorithms that uses sampling to generate the batch (e.g. LHS, sobol) and should be limited to samples less than 150,000. 
