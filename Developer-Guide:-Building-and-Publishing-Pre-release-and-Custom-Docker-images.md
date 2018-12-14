*Note that presently any images published will be publicly accessible*

To publish a custom docker image tagged according to the format `^.*\-{1}[a-z]+[0-9]+` (examples: 2.7.2-rc0, 2.7.1-custom2 ), follow these steps:

1) Update [deploy_docker.sh](https://github.com/NREL/OpenStudio-server/blob/develop/docker/deployment/scripts/deploy_docker.sh) to uncomment the block corresponding to `my-branch-name`.  [Note this is currently in the custom-docker-publishing PR but should be merged soon]
2) Update [version.rb](https://github.com/NREL/OpenStudio-server/blob/develop/server/app/lib/openstudio_server/version.rb) to include relevant extension name with specified format.
3) Push.

TODO: move this workflow to be triggered by tag.  Version in tag should be checked against version in file.  Extension should be parsed and populated from tag rather than requiring changes to the version.rb file for each pre-release or custom publishing.

TODO: update once custom-docker-publishing branch is merged

