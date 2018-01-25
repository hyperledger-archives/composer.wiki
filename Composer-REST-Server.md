# The Composer REST Server

## Overview  - reason for component existence – Why?

The Hyperledger Composer REST server is used to generate a REST interface to a deployed blockchain business network.

The code can be found [here](https://github.com/hyperledger/composer/tree/master/packages/composer-rest-server)

It is most often installed using `npm install -g composer-rest-server` and the current version can be found from the command line using `composer-rest-server -v`

## Components and and interactions with other Components - Where?

The REST server uses the [Loopback](https://loopback.io/doc/en/lb2/index.html) framework to dynamically create a REST API for clients to interact with and co-operates with code in the [loopback-connector-composer](https://github.com/hyperledger/composer/tree/master/packages/loopback-connector-composer) package in order to provide the service.

An overall diagram showing the component interactions is below.

![Composer-REST-Server](https://github.com/samjsmith/BlockchainWork/blob/master/ComposerRESTServer.png)

## Code detail - What?

The REST server is most often run from the command line although there is capability for expert Loopback users to run it from their own modules.
LoopBack uses Javascript model objects to represent back-end data sources such as Blockchain business networks. The REST server takes advantage of this by querying the business network to retrieve the Business Network Definition from which is can then create a custom model which can then be used to generate a REST API.

When the server starts, it uses connection info in the composer.json file to determine which business network to connect to. It augments the auto-generated model with other system-specific objects (cards, identities etc.) specified in the model-config.json file before making the call to boot the loopback application.

## Booting the Loopback Application

The call to boot the loopback application runs the scripts defined in the [boot](https://github.com/hyperledger/composer/tree/master/packages/composer-rest-server/server/boot) dir (in alphabetical order!) which allows us to perform custom initialization.

### Boot Step 1

[authenticate.js](https://github.com/hyperledger/composer/blob/master/packages/composer-rest-server/server/boot/authentication.js) is run first and enables auth if the user has specified it on the command line

### Boot Step 2

[composer-discovery.js](https://github.com/hyperledger/composer/blob/master/packages/composer-rest-server/server/boot/composer-discovery.js) is run next and connects to the network using config either collected from the command line interactions or from environment variables.
It retrieves the model and queries, parses them and creates new Loopback models which are finally [registered](https://github.com/hyperledger/composer/blob/master/packages/composer-rest-server/server/boot/composer-discovery.js#L780-L784) with the Loopback connector.

This is the most complex of the boot scripts and uses code in the [loopback-connector-composer](https://github.com/hyperledger/composer/tree/master/packages/loopback-connector-composer) module to connect to the network (by implementing the Loopback Connector interface).

[businessnetworkconnector.js](https://github.com/hyperledger/composer/blob/master/packages/loopback-connector-composer/lib/businessnetworkconnector.js) contains the code that implements the connection and retrieval of the model and uses [businessnetworkconnector](https://github.com/hyperledger/composer/blob/master/packages/loopback-connector-composer/lib/businessnetworkconnector.js) as a convenience wrapper around a normal Composer BusinessNetworkConnection.

This discovery class also uses a few classes out of the [composer-common](https://github.com/hyperledger/composer/blob/master/packages/composer-common) module including

- [IdCard](https://github.com/hyperledger/composer/blob/master/packages/composer-common/lib/idcard.js) to read the details of an IdCard from an archive
- [LoopbackVisitor](https://github.com/hyperledger/composer/blob/master/packages/composer-common/lib/codegen/fromcto/loopback/loopbackvisitor.js) convenience methods 
- [ModelUtil](https://github.com/hyperledger/composer/blob/master/packages/composer-common/lib/modelutil.js) convenience methods
- [QueryAnalyzer](https://github.com/hyperledger/composer/blob/master/packages/composer-common/lib/query/queryanalyzer.js) convenience methods

### Boot Step 3

[composer-runtime.js](https://github.com/hyperledger/composer/blob/master/packages/composer-rest-server/server/boot/composer-runtime.js) only does anything if multi-user mode is enabled and adds a function hook for all REST methods that loads the ID and secret from the logged in user and adds a card to a local store for future use.

### Boot Step 4 

[root.js](https://github.com/hyperledger/composer/blob/master/packages/composer-rest-server/server/boot/root.js) is run last to set up the route to the `/explorer` path on the server

## Loopback Connector

At this stage it's worthwhile looking at the loopback-connector-composer module since this is where the actual work of running Composer APIs is done. It's the module that implements the interactions between NodeJS and the backend fabric and is responsible for mapping model methods to Composer API calls.

The connector is run from the loopback framework calling the `initialize` function that's exported from [index.js](https://github.com/hyperledger/composer/blob/master/packages/loopback-connector-composer/index.js)

This then constructs a [businessnetworkconnector.js](https://github.com/hyperledger/composer/blob/master/packages/loopback-connector-composer/lib/businessnetworkconnector.js) and once available the `connect` function is called which gets the class set up to make function requests to the Composer API when requested via Loopback from the REST server.

The connector also uses code in [filterparser.js](https://github.com/hyperledger/composer/blob/master/packages/loopback-connector-composer/lib/filterparser.js) to deal with queries that have been discovered from the business network and which have been transformed into Loopback filters. 

The composer connector was built according to guidelines documented [here](https://loopback.io/doc/en/lb2/Building-a-connector.html)




## How to enable trace/log
