Release 2.6.2 introduces initialize and finalize scripts for Analyses.  This is available only for Rails environments for which `Rails.application.config.job_manager == :resque`.  For most users, this means when OpenStudio is run via a Docker deployment or AMI.  This functionality is **not** available for local installs which use delayed_jobs for job management. This functionality is handled by the `run_initialization` and `run
finalization` methods in the Analysis class.

### Execution Context
Analysis initialize and finalize scripts run on the web node.  The PAT project is unpacked to `/mnt/openstudio/analyses/<analysis_id>`.  The scripts have access to the following environment variables:
````
SCRIPT_PATH # dir_path of running script
ANALYSIS_ID 
HOST_URL # URL for running server
RAILS_ROOT 
ANALYSIS_DIRECTORY #directory that project was unzipped to
````

### Project Structure
Relevant file structure for a PAT project is:
````
<root of project>/lib/<my additional files>
<root of project>/scripts/analysis/(initialize|finalize).sh
<root of project>/scripts/analysis/(initialize|finalize).args
````
Initialization and Finalization scripts uploaded via the PAT interface will be created with the appropriate name and directory structure.  Similarly, argument files will be created as appropriate when arguments are added via PAT interface.  Any additional files uploaded via PAT will be accessible in the `lib` directory with the original file name.