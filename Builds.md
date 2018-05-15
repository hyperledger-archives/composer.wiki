# Hyperledger Composer Builds

The current builds run on [Travis](https://travis-ci.org/hyperledger/composer/), however there is currently a 'Composer Improvement Proposal' open to use the Hyperledger Jenkins build infrastructure instead:

[Use Jenkins for open source build automation #3134](https://github.com/hyperledger/composer/issues/3134)

This wiki page is intended as a bit of a whiteboard to collect together details of what Composer builds currently do, what they _should_ do, and how best to achieve that in Jenkins.

## Meet the builds

### Pull request build

**What is it for?** This build runs when anyone submits a pull request and is used to determine whether that pull request can be merged. Have a look at the _continuous-integration/travis-ci/pr_ check on a pull request.

**What does it do?** Runs tests. Lots and lots of tests.

### Merge build

**What is it for?** This build runs when a pull request gets merged.

**What does it do?** Deploys the unstable docs and playground, and publishes npm modules and docker images. (Plus tests!)

### Release build

**What is it for?** This is the one build to rule them all and runs whenever a new release is created!

**What does it do?** Mostly goes wrong! It's meant to deploys the latest docs and playground, and publishes release versions of the npm modules and docker images. (Everything else gets skipped for this build.)

## Build scripts

The build scripts can be found in the [.travis](https://github.com/hyperledger/composer/tree/master/.travis) directory, and these contain all the build logic. If something goes wrong with the build, the chances are that one of these scripts is the culprit!

## Travis

Essentially Travis just runs our scripts (see above) however it does occasionally cause problems of its own. Maybe it's one of these [common build problems](https://docs.travis-ci.com/user/common-build-problems/)?

The build is defined using https://github.com/hyperledger/composer/blob/master/.travis.yml

### Build jobs

Composer currently has 5 concurrent jobs. Each build requires 8 jobs in total. This can cause a bit of a queue to get pull requests merged in, so please cancel builds that you do not need, e.g. if you need to rebase/update your PR the old build may still be running.

### Caches

Travis keeps a [cache](https://travis-ci.org/hyperledger/composer/caches) of node_modules between builds. If there are odd node module problems in the build, it is possible that clearing the cache could fix them but **beware** we [do not shrinkwrap](https://github.com/hyperledger/composer/issues/651), so clearing the cache can also cause problems!

### Personal builds

Try to avoid using the main Composer builds to test your pull requests. Having said that, trying to run all the tests locally is liable to cause machines to turn up fans to maximum, so make the most of Travis and enable Travis builds on your fork. Pushing a branch to your fork will then result in a build without having to submit a pull request first.
