## About the command line scripts

In the root directory, you will find three non-standard scripts : 

1. utilsJson.sh
1. devRun.sh
1. productionPackager.sh

The purpose of the scripts is to "normalize" your project configuration settings into a single file: settings.json.  When you run `meteor` on the command line, you must set up environment variables in your profile.  This may not be convenient if you switch frequently from one project to another.  Also, when you build for deployment to a pre-production server you may want different settings.

The latter two scripts use functions from the first one: utilsJson.sh, to obtain shell variables from your settings.json file

The second script, devRun.sh, executes `meteor  --settings=settings.json`, but first it adjusts your execution environment according to any special criteria you have specified in settings.json, eg use Cucumber &/or Mocha testing with Velocity.

