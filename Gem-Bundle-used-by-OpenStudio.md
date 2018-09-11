As of OSS Release 2.6.2, OpenStudio models are run via the CLI with bundled Ruby gems that are independent of the OSS Gemfile.  By default, this will be the gems/versions defined in the OpenStudio Ruby Gemfile.lock file, but they can be updated using a [data point initialization script](https://github.com/NREL/OpenStudio-server/wiki/Initialize-and-Finalize-Scripts-for-Analyses-and-Data-Points).  

Example code to change the gems used by OpenStudio.

````
#!/usr/bin/env sh

echo $0

# ARGUMENTS:
# First argument is the name of the gem (openstudio-standards)
# Second argument is the name of the github repo (NREL/openstudio-standards)
# Third is the name of the branch (master)

# First check if there is a file that
# indicates the gem has already been updated.
GEMFILEUPDATE="/var/oscli/analysis_$SCRIPT_ANALYSIS_ID.lock"
if [ -e $GEMFILEUPDATE ]
then
    echo "***The gem bundle has already been updated"
    exit
fi

# Gemfile for the server
GEMFILE='/var/oscli/Gemfile'
GEMFILEDIR='/var/oscli'

# Replace this:
# gem 'openstudio-standards', '= 0.1.15'
OLDGEM="gem '$1'"
echo "***Replacing gem:"
echo "$OLDGEM"

# With this:
# gem 'openstudio-standards', github: 'NREL/openstudio-standards', branch: 'PNNL'
NEWGEM="gem '$1', github: '$2', branch: '$3'"
echo "***With gem:"
echo "$NEWGEM"

# Modify the reference Gemfile in place
cp /usr/local/openstudio-2.6.1/Ruby/Gemfile /var/oscli/
sed -i -e "s|$OLDGEM.*|$NEWGEM|g" $GEMFILE
echo "gem 'aws-sdk-s3', '~> 1'" >> $GEMFILE

# Show the modified Gemfile contents in the log
cd $GEMFILEDIR
echo "***Here is the modified Gemfile:"
cat $GEMFILE

# Set the required env vars
export HOME=/root
export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
export RUBYLIB=/usr/local/openstudio-2.6.1/Ruby:/usr/Ruby

# Update the specified gem in the bundle
echo "***Updating the specified gem:"
rm Gemfile.lock
rm -rf custom_gems
rm -rf .bundle
bundle _1.14.4_ install --path gems

# Note that the bundle has been updated
echo >> $GEMFILEUPDATE

````