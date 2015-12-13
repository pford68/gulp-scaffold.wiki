NPM is the package manager for NodeJS, used to download dependencies from a remote repository, like Maven can do, or like CPAN in PERL.

## package.json
The package.json file provides instructions to NPM.  

### devDependencies
These are needed for development.  You will see in atmosphere-client that some modules like angular, that seemingly are used by the client, are listed here.  The reason is that they are only required during the build process, not during deployment.  If we deploy the completed build to EBS, for example, without using continuous integration tools like Jenkins, then we do not need any modules that are incorporated already in the JavaScript bundle produced during the build process.

Note that any dependencies listed here will not be installed during the install phase on EBS.

### dependencies
These are downloaded during the install phase, when "npm install" is run during deployment, as on EBS.

### scripts
These are scripts or one-line commands run during the various phases of the NPM life-cycle:  pre-publish, preinstall, install, postinstall, start, test.
* __start__:  This used by NPM to start the NodeJS server.  This script would be called automatically by platforms like OpenShift or EBS when new code is uploaded to the Git repository.  (In OpenShift's case you must enable the use of npm for this by adding a "use_npm" marker.  See OpenShift's documentation for more information.)

  ```
  The script property of a package.json file
  ...
  "scripts": {
     "start": "node server.js"
  }
  ```

## Troubleshooting
### NPM Errors:  can't install some module(s)
* If using Mac OS X or Linux, try running npm with sudo.  In Windows, you may need to run the NodeJS command prompt as an administrator.
* Clear npm-cache:  npm cache clean.
* Update NPM:  npm update npm -g
* Update NodeJS


## Best Practices
### Don't check in the ``node_modules`` directory
The [NPM docs](https://docs.npmjs.com/misc/faq#should-i-check-my-node-modules-folder-into-git) advise against doing so.  If you are worried about bugs caused by updated modules, [shrinkwrap](https://docs.npmjs.com/cli/shrinkwrap) the NPM dependencies to lock down the versions.  Running ``npm shrinkwrap`` produces a package-shrinkwrap.json file that specifies the specific versions to download.  Subsequently when you run ``npm install`, the vversions specified in package-shrinkwrap.json are downloaded.

## Changelog
* https://github.com/npm/npm/blob/v3.0.0/CHANGELOG.md#flat-flat-flat
  * As of 6/25/2015, NPM no longer nests a module's dependencies within the module.  The structure of ``node_modules`` is now flat.