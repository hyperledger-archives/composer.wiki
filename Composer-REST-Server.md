# The Composer REST Server

## Overview  - reason for component existence – Why?

The Hyperledger Composer REST server is used to generate a REST interface to a deployed blockchain business network.

The code can be found [here](https://github.com/hyperledger/composer/tree/master/packages/composer-rest-server)

It is most often installed using `npm install -g composer-rest-server` and the current version can be found from the command line using `composer-rest-server -v`

## Components and and interactions with other Components - Where?
The REST server uses the [Loopback](https://loopback.io/doc/en/lb2/index.html) framework to dynamically create a REST API for clients to interact with and co-operates with code in the [loopback-connector-composer](https://github.com/hyperledger/composer/tree/master/packages/loopback-connector-composer) package in order to provide the service. 

## Code detail - What?

## How to enable trace/log
