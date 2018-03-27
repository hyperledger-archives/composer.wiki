# Managing the Composer Documentation

This is a short guide about the Composer documentation and includes some hints and tips about managing it. The docs that are published for Composer are hosted on the [GitHub Pages](https://help.github.com/categories/github-pages-basics/) static site. Since GitHub Pages is a static site hosting service, it doesn't support server-side code.

## Where is it?

The live documentation files (docs!) live in a branch called gh_pages under the main Composer project [here](https://github.com/hyperledger/composer/tree/gh-pages)

What you will see under that directory is:
* The current documentation that you will find at [https://hyperledger.github.io/composer/](https://hyperledger.github.io/composer/)
* Documentation for the releases that are currently being maintained
1. [latest](https://hyperledger.github.io/composer/latest/) ie. current code in the `latest` dubdirectory
2. [unstable](https://hyperledger.github.io/composer/latest-unstable/)  ie. pre-release docs for current release in the `unstable` directory
3. [next](https://hyperledger.github.io/composer/next/) ie. next release of code in the `next` subdirectory
4. [next-unstable pre-release docs](https://hyperledger.github.io/composer/next-unstable/) ie. next level of code to be released ie. pre-release docs for next release in the `next-unstable` directory
5. [v0.16 kept for compatability with fabric 1.0](https://hyperledger.github.io/composer/v0.16/) ie. kept for compatability with fabric 1.0 in the `v0.16` subdirectory

## How is the documentation produced?
The sources for the Composer docs live in the [composer-website](https://github.com/hyperledger/composer/tree/master/packages/composer-website) module in the main composer project under the `jekylldocs` subdirectory. 
How the live docs are produced is controlled by Travis builds. The confguration and code for this lives in the [.travis subdirectory](https://github.com/hyperledger/composer/tree/master/.travis) of the Composer project.
In there is a `base.sh` Bash script which sets up `BUILD_FOCUS` and `BUILD_RELEASE` environment variables for the rest of the build.  These environment variables are used to control:
* How the docs are built and where they are pushed to
* Where NPM modules from the build are pushed to
* How the docker images are built and tagged and where they are pushed to
* Where the updated Playground apps are pushed to in IBM Cloud (bluemix).
* Bumping the version number

When a Travis PR build is run it is configured with certain [environment variables](https://docs.travis-ci.com/user/environment-variables/) some of which come from Git ie. Branch/Tag name etc. 

When the `deploy_docs.sh` script is is run, it uses a preconfigured Git user to copy the sources for the docs straight out of the directory in which the build has just run, across into the relevant subdirectory of the `gh-pages` branch in the main Composer project. 

## How do the links work?
In the [jekylldocs](https://github.com/hyperledger/composer/tree/master/packages/composer-website/jekylldocs) subdirectory of the `composer-website` project, you'll see a whole bunch of files called _SOMETHING.yml
These are the configuration files that are used by the jekyll builder when the project is built using the tasks defined in the [package.json](https://github.com/hyperledger/composer/blob/master/packages/composer-website/package.json) file.

Again, you'll notice that there's a config file for each of the maintained documentation releases. 

Each of the config files is used by specific tasks in the package.json and once the build has worked out what it's building (ie. latest, next-unstable...) the relevant task is invoked. Simples!

## How to Manually Create some new docs for a given release

This is possible because we don't have the same PR process requirement for the `gh-pages` branch as we do for the main codebase. To add some context as to why this how-to section exists, the requirement arose to preserve the documentation for the v0.16.x version (tagged as being `latest`) 
