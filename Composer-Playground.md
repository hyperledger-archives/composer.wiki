# Composer Playground

## Overview - reason for component existence – Why?
The Hyperledger Composer Playground is used to create and test business networks, and create and switch between identities. It can be used to interact with a real Blockchain or used in web mode where the user interacts with a simulated blockchain

The code can be found [here](https://github.com/hyperledger/composer/tree/master/packages/composer-playground)

It is most often installed using npm install -g composer-playground and by default runs on port 8080 but this can be configured by using the --port argument

## Architecture
Each page in Hyperledger Composer Playground is made up of multiple components and directives. Each component has styling (SCSS), html, and typescript. Each of the components interacts with multiple services. The services interact with the composer API and other libraries.

![](https://github.com/caroline-church/skills-transfer/blob/master/component.png)

The playground uses the composer proxy connector and the connector server to interact with the blockchain The proxy connector communicates with the connector server via Socket I/O. The two packages are needed so that the interactions are done outside of the browser. In web mode all the data is stored in local storage. The playground API is an express app. It is responsible for starting the connector server. The playground API also gets the samples from npm, and creates a route for the playground to retrieve the config that is set in the COMPOSER_CONFIG environment variable (more on this later). The playground communicates with the playground API via http. 

![](https://github.com/caroline-church/skills-transfer/blob/master/overview.png)

## How To build /run
### Dev
From the `composer-playground` directory run `npm start`
From the `composer-playground-api` directory run 'npm start'

This will start both the playground and playground api. By default the playground runs on port 3000 and the playground api runs on port 15699

### Prod
First you need to build the playground, from the `composer-playground` directory run `npm run build:prod`
Then you can start the playground, run `node cli.js` This will start both the playground and the playground api. By default it runs on port 8080. The port can be changed by using the `--port` argument.

## COMPOSER_CONFIG Environment Variable
There is an environment variable that is used to set if the playground should be run in web only mode.

`COMPOSER_CONFIG={"webonly":true}`

##How to debug problems
To debug problems you can use Chrome developer tools. Break points can be set in the code and the code can then be stepped through. 





