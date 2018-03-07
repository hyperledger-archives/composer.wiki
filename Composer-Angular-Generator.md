## Introduction

The Composer Angular Generator is used to generate an example web application from a provided business network archive (.bna). It takes a .bna, discovers the defined assets and produces a skeleton Angular application which interfaces with a REST server.

The main purpose is to provide a sample web application which allows developers to understand how their business network can become a complete application. This is a useful tool because it provides a functioning use case with a business network that the user can relate to.

Whilst having some comparable features, it is NOT a replacement for Composer Playground – it is a demo application and not a development environment.

## Code Location

The Composer Angular generator is a standalone npm package within Composer, which can be found via the following path:

`packages > generator-hyperledger-composer > generators > angular`

It is worth noting that the other generators, such as the business network generator, can be found within the generators folder. If another generator (such as React) was to be developed, it should be located here.

## Pre-Reqs

The Angular generator uses Yeoman – ‘_Yeoman is an open source client-side development stack, consisting of tools and frameworks intended to help developers build web applications_’. 
To install Yeoman run – `npm i –g yo`.

The following pre-reqs are required to use the generator:
* The Hyperledger Composer development tools
* A .bna which you would like to use to generate the application

## Generating

This will create a subdirectory named after the provided project name of your application. To start the application, navigate to the folder and run npm start. The application will begin running on localhost:4200.

## REST Server

The generated Angular app interfaces with a running REST server. There are two options in relation to the REST server:
* You can have an existing REST server stood up which the generator can be pointed to during the set-up.
* You can choose to create one when generating the application.

## Coding Practices

Due to the fact one of the main purposes of the generated app is to be an example/education tool, it is vital that good code practices are followed – comments/code re-use/variable naming/etc.

## Testing

As it stands, the testing for the Angular generator is very very limited.

Unit and protractor tests are automatically generated from the content within the .bna provided. Currently no integration tests exist… but they will soon!

The integration tests will deploy two sample networks and generate angular apps against them – one using an existing REST server and the other using a generated REST server

## Docs

We have one tutorial which explains how to go from a .bna to a generated Angular web application which works in parallel with a REST server.

## The Future

A large part of the motivation for completing the Angular generator is that it acts as a complete product for a user to understand and develop using Composer. A user should be able to view and use all of the core Composer features:
* Assets
* Participants
* Historian
* Transactions
* Events
* API Commands

If it is possible to generate a complete application via a single command and business network this has great potential for demos.