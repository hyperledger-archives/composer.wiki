# Hyperledger Composer Builds

The current builds run on [Travis](https://travis-ci.org/hyperledger/composer/), however there is currently a 'Composer Improvement Proposal' open to use the Hyperledger Jenkins build infrastructure instead:

[Use Jenkins for open source build automation #3134](https://github.com/hyperledger/composer/issues/3134)

This wiki page is intended as a bit of a whiteboard to collect together details of what Composer builds currently do, what they _should_ do, and how best to achieve that in Jenkins.

## Meet the builds

### Pull request build

What is it for? This build runs when anyone submits a pull request and is used to determine whether that pull request can be merged. Have a look at the **continuous-integration/travis-ci/pr** check on a pull request.

What does it do? Runs tests. Lots and lots of tests.

### Merge build

What is it for? This build runs when a pull request gets merged.

What does it do? Deploys the unstable docs and playground, and publishes npm modules and docker images. (Plus tests!)

### Release build

What is it for? This is the one build to rule them all and runs whenever a new release is created!

What does it do? Mostly goes wrong! It's meant to deploys the latest docs and playground, and publishes release versions of the npm modules and docker images. (Everything else gets skipped for this build.)