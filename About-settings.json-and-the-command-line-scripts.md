### Linux shell scripts for development execution and pre-production deployment

In the root directory, you will find three non-standard scripts : 

1. utilsJson.sh
1. devRun.sh
1. productionPackager.sh

#### Purpose
The purpose of these scripts is to "normalize" your project configuration settings into exactly one single file: **settings.json**.  When you run `meteor` on the command line, you often need to set up environment variables, like MONGO_URL, in your profile.  This may not be convenient if you switch frequently from one project to another.  Also, when you build for deployment to a pre-production server you may want different settings.

Most developers handle this in their IDE, but if you are comfortable with Linux shell scripts, you may want to use these ones as a starting point, and adapt to your needs.

#### Description
The latter two scripts use functions from the first one: **utilsJson.sh**, to obtain shell variables from your **settings.json** file.  You will need to install [jq](http://stedolan.github.io/jq/).

The second script, **devRun.sh**, executes `meteor  --settings=settings.json`, but first it adjusts your execution environment accordingly to meet any special criteria you specify in settings.json, eg to use Cucumber &/or Mocha testing with Velocity.

The third script, **productionPackager.sh**, guides you through all the required steps to make an apk file ready for deployment to the [Google Play Store](https://play.google.com/), or to host an _unauthenticated app_ for download from your own server. Moreover, it builds a _tar.gz_ of your project ready for you to upload to your server host.

#### Server side scripts
**productionPackager.sh** uses Remote Procedure Calls (RPC) via Secure SHell (SSH) to install and start your application running.  It does not know anything about NGinx and SSL certificates nor will it help mess with settings of Nodejs or MongoDB,  You have to have done that already.   The [three scripts](https://gist.github.com/martinhbramwell/1e95dab33a03174f8cef) are : 

1. installProj.sh <tar.gz name> <apk name> - unpack and relocate artefacts ready for execution
2. fixRunEnv.sh - ensure Nodejs has all required modules installed
3. restartMeteor.sh - stops and restarts Meteor

To prepare these scripts properly and **safely** for SSH/RPC you will need to understand how to configure high-privilege scripts for execution by low-privilege users.  In brief - edit `sudo` settings with `visudo` : 

    yourself       ALL=(root) NOPASSWD: /home/meteor/restartMeteor.sh

#### The name/value pairs in `settings.json`

The diagrams below clarify the name/value elements of the settings.json file, in the contexts of Meteor development and Meteor deployment.  The lettered legend at the bottom of each image identifies either a single settings element (in upper case) or a group of settings elements (in italics).

The Meteoris Javascript file that reads settings.json and instantiates the publicly visible values internally is `lib/applications/meteoris/configs/config.js`

Here is the full explanation for the name value pairs, with reference to their appearance in the two images:

#####{application identification}
These three are grouped together in the diagrams as `{application identification}` and are used in various places to correctly identify your application, eg. in  [AtmosphereJS](https://atmospherejs.com/).  They are also required, along with the irreplaceable APK signing key, for building the Android APK file.

 - **public.APP_VERSION** ~ The version number to be used in GitHub versioning, Travis builds, etc. 
 - **public.ID** ~ The permanent, globally unique ID of your app, as explained in the Meteor documentation 
 - **public.PROJ_NAME** - The name of your project, which may, or may not, be the name of the containing `git` directory.  When deploying to production, the `*.tar.gz` file takes the name to of the directory, while the `*.apk` file takes the name specified here.

#####{android build settings}
These four are grouped together in the Production Deployment diagram as 

 - **ZIPALIGN_PATH** ~ indicates the path to the executable for the Android Developer's Kit file `zipalign`
 - **ALIGNMENT** ~ the byte-boundary  on which to align (probably always 4)
 - **KEYSTORE_PATH** ~ indicates the path to the keystore file that contains the jar signing key for you application
 - **KEYSTORE_PWD** ~ indicates the password required to decrypt the keystore file.


#####{android apk download location}
Correctly, or incorrectly there is no `settings.json` parameter for this.  It defaults to ${**public.PRODUCTION_MAIN_SERVER**}/dnld/${**public.PROJ_NAME**}.apk

#####public.PRODUCTION
When developing, the command `devRun.sh`, will start Meteor running.  In that case, **public.PRODUCTION** should be set to `false` so that **public.DEVELOPMENT_MAIN_SERVER** and **DEVELOPMENT_MONGO_SERVER** are used.  When deploying, the command `productionPackager.sh`, will generate the two key files: `meteoris.tar.gz` and `Meteoris.apk`.  **public.PRODUCTION** should be set to `true` so that **public.PRODUCTION_MAIN_SERVER** and **PRODUCTION_MONGO_SERVER** are used.

#####public.USE_MUGEN_GENERATOR
When developing, you can execute `devRun.sh` with **public.USE_MUGEN_GENERATOR** set `false`, in order to stop `Mugen` from appearing in your application, eg. for demonstration purposes.  `productionPackager.sh` forces the setting to `false`, so that `Mugen` is never available to the public.

#####public.PRODUCTION_MAIN_SERVER
This is the URL of your public production server

#####public.DEVELOPMENT_MAIN_SERVER
This is the URL of your development server.  Defaults to `http://localhost:3000`

#####PRODUCTION_MONGO_SERVER
This is the URL of the MongoDB server that you will use in production.  Since this setting is not a child of the `public` data structure, it is available to server-side code only.

#####DEVELOPMENT_MONGO_SERVER
This is the URL of the MongoDB server to use during development.  If you set it to null, meteor will use the default database at `.meteor/local/db`.

#####BLOB_MONGO_SERVER
This is an optional secondary Mongo database for oversized documents.  Set it the same as the main one, if you have no need of a separate server.

#####BUILD_DIRECTORY
The temporary directory you want `productionPackager.sh` to use when assembling your `*.tar.gz` and `*.apk` files.

#####DEBUG_MODE
Doesn't do anything.  It can be used together with **public.PRODUCTION**, to facilitate hiding or showing selected artefacts when giving demonstrations.

#####Mocha
Activate or deactivate testing with Mocha and Velocity

#####Cucumber
Activate or deactivate testing with Cucumber and Velocity

#### Development environment
![Development Environment](http://i.imgur.com/mdLoJZm.png)

#### Production environment
![Deployment Environment](http://i.imgur.com/vUeJirW.png)