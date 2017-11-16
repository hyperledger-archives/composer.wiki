# Playground Validation
The following describes manual testing required for Playground, to be complete prior to release. The aim of these tests are to try and guard against regressions, and it is the intention to move all of the listed manual tests to automated Protractor tests.

Testing is to be performed against the unstable versions of:
 - [Composer Playground on Bluemix](http://composer-playground-unstable.mybluemix.net/)
 - Hyperledger/composer-playground Docker image on local machine

## Obtaining Playground Unstable Local Image
Pre-requisites:
 - [Docker](https://docs.docker.com/engine/installation/#supported-platforms)
 - [Docker Compose](https://docs.docker.com/compose/install/)

Those working on Ubuntu may follow the following guide to automatically install all required components:

```
$ curl -O https://raw.githubusercontent.com/hyperledger/composer-sample-applications/master/packages/getting-started/scripts/prereqs-ubuntu.sh
$ chmod u+x prereqs-ubuntu.sh

$ ./prereqs-ubuntu.sh
```

To obtain the unstable local image:
 - Ensure machine has docker and docker-compose installed (above)
 - Clear any running containers

```
 docker ps -aq | xargs docker rm -f
 docker images -aq | xargs docker rmi -f
```

 - Get and run the install script
``` 
 $ mkdir ~/composer && cd ~/composer
 $ curl -sSL https://hyperledger.github.io/composer/unstable/install-hlfv1-unstable.sh | bash
```
 - You should now be able to see that the docker image for hyperledger/composer-playground is tagged with unstable.
 ```
    user@uvm:$ docker images
    REPOSITORY                        TAG                  IMAGE ID            CREATED             SIZE
    hyperledger/composer-playground   unstable             bbd4a7f443d4        15 hours ago        337 MB
 ```

You should now be able to access the unstable docker build image at http://localhost:8080

## Platform/OS Variations for Playground Testing
Playground testing should be performed on Ubuntu and OS-X operating systems.

Playground testing should be performed on the following browsers:
 - Chrome
 - Safari
 - Firefox
 - Edge
At a minimum, Safari (OS-X) and Chrome/firefox (Ubuntu) should be investigated. Different browsers may render components differently, and this needs to be accounted for, with issues raised as appropriate. A simple rendering issue may not invalidate the release build if it does not prevent user action. Such rendering issues can be added to "known issues" for the build release.

From the initial logon, the user should be presented with the “Hello World” landing page, with the Basic Sample Network loaded. And it is here we will start the Playground testing.

## Playground Test Areas

### General
Check that all page links are linking correctly (no 404s)

### Scripts and Scenarios

- [Validation Scripts](https://github.com/hyperledger/composer/wiki/Playground-Operational-Validation)
- [Scenarios](https://github.com/hyperledger/composer/wiki/Playground-Runtime-Scenarios)


### New Feature Testing

All new features added for the release, which will be named in the release notes outline, should be proven on the unstable build. At this point some exploratory testing needs to be investigated, in an attempt to break the delivered feature and/or knowingly drive it towards a state where features could be working from invalid information.

### Exploratory Testing

Different users will attempt different things, be starting from different points with different skill level. Options to consider

 - Add a new asset type to a model and a new transaction, or write a new model from a different business domain
 - Review the questions found in the week on StackOverflow & Rocket.Chat - how did the user get to the position they are in?
 - What new PRs have gone in this week - how could they deployed and used in the existing networks?
