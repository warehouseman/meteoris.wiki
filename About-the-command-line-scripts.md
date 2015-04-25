### Linux shell scripts for development execution and pre-production deployment

In the root directory, you will find three non-standard scripts : 

1. utilsJson.sh
1. devRun.sh
1. productionPackager.sh

#### Purpose
The purpose of the scripts is to "normalize" your project configuration settings into a single file: **settings.json**.  When you run `meteor` on the command line, you must set up environment variables in your profile.  This may not be convenient if you switch frequently from one project to another.  Also, when you build for deployment to a pre-production server you may want different settings.

Most developers handle this in their IDE.  If you are comfortable with Linux shell scripts, you may want to use these as a starting point, and adapt to your needs.

#### Description
The latter two scripts use functions from the first one: **utilsJson.sh**, to obtain shell variables from your **settings.json** file.  You will need to install `jq`.

The second script, **devRun.sh**, executes `meteor  --settings=settings.json`, but first it adjusts your execution environment according to any special criteria you specify in settings.json, eg to use Cucumber &/or Mocha testing with Velocity.

The third script, **productionPackager.sh**, guides you through all the required steps to make an apk file ready for deployment to the Google Play Store, or to host as an _unauthenticated app_ for download from your own server. It also builds a _tar.gz_ of your project for you to upload.
