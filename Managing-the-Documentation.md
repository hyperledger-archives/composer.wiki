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
6. [v0.19 kept for compatability with fabric 1.1](https://hyperledger.github.io/composer/v0.19/) ie. kept for compatability with fabric 1.1 in the `v0.19` subdirectory

## How do I edit the docs?
So you want to fix a bug or make some changes to the existing documentation to make them better?
Well, the sources for the Composer docs live in the [composer-website](https://github.com/hyperledger/composer/tree/master/packages/composer-website) module in the main composer project under the `jekylldocs` subdirectory.  
So you'll simply need to follow the usual Composer development process. 
1. Create/Checkout a local branch based on the remote branch you want to change, that will contain your changes.
2. Make your desired changes to the files in the `<PROJECT_ROOT>/packages/composer-website/jekylldocs` subdirectory. 
3. Commit the changes into your branch 
4. Create a Pull Request to merge your changes back into the main Composer project.  

## How is the documentation produced? 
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

To add some context as to why this how-to section exists, the requirement arose to preserve the documentation for the v0.16.x version (tagged as being `latest`). This was mainly due to some people asking for continued help on pre-GA versions of fabric. 

This is possible because we don't have the same PR process requirement for the `gh-pages` branch as we do for the main codebase and any contributor can push changes to this branch.

### The Process

It's mainly an exercise in file manipulation with some pushing and pulling of Git repos for good measure.

1. Clone the main composer repo with your favourite GitHub client and checkout/switch to the branch whose docs you want to publish (e.g. `v0.16`)

2. Edit the file `<PROJECT_ROOT>/packages/composer-website/jekylldocs/_unstable.yml` to set the baseurl property to have the identifier that you want to be used in the docs e.g. `baseurl: "/composer/v0.16"`

3. Go back to the `<PROJECT_ROOT>/packages/composer-website` directory

4. You'll need to have ruby installed and the ability to modify the gems on your local machine (this often means becoming root when you run the next command) `sudo npm run jekyllserve`

This will cause the relevant ruby gems to be downloaded to your local machine and then the docs will be built from the `<PROJECT_ROOT>/packages/composer-website/jekylldocs` directory and placed into a `<PROJECT_ROOT>/packages/composer-website/jekylldocs/_site` directory.

It also spins up a server running on localhost which you can browse to check that everything looks hunky-dory.

5. Now, we want to save this content so that we can push it up into the gh-pages branch shortly so change directory into the `<PROJECT_ROOT>/packages/composer-website/jekylldocs/_site` directory and run `tar -zcvf /tmp/site.tgz .`
This creates a zipped tar archive in your `/tmp` directory of the content.

6. Checkout a local branch from the `gh-pages` branch of the Composer GitHub repo.  Note that you may want to do this in a separate working directory from a new clone since the branches are very different.

7. In your checked out branch, create a new directory to contain the content of the release that you want to preserve (e.g. `mkdir <PROJECT_ROOT/v0.16`)

8. Go into the directory and copy the archived site file into it `cd <PROJECT_ROOT/v0.16>` followed by `cp /tmp/site.tgz .`

9. Unzip the archive `tar -xvf site.tgz`

10. Remove the archive `rm site.tgz`

11. Push the updated local branch to the remote `gh-pages` branch using your favourite Git client (which is obviously Tower!).

In a matter of seconds/minutes you can then navigate to your newly created documentation at `https://hyperledger.github.io/composer/v0.16/` and the links between the pages should work.

