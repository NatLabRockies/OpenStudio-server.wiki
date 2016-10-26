# OpenStudio Server Wiki

This wiki should cover (primarily) four topics: legacy vagrant based AMI generation, docker based deployment (multi-platform), CLI use (via /bin/openstuido-meta) and the server API. These sections will be added over time.

## CLI Use

The CLI is primarily used for three actions against two sets of targets. The actions are:
* start an openstudio-server instance
* stop an openstudio-server instance
* submit / run an analysis on an openstudio-server instance

while the targets are:
* local (on the local computer's metal, not containerized or via a VM)
* remote (on a hosted server, potentially managed / provided by a third party)

To begin using the CLI, please see the [[getting-started|CLI##Getting-Started]] section of the CLI wiki. For help starting / stopping the server against local targets please see the [[local|CLI##Local]] section, and for remote targets please see the [[remote|CLI##Remote]] section.
