# Composer Node Red Nodes
## What is Node Red
Node-RED is a programming tool for wiring together hardware devices, APIs and online services in new and interesting ways. It provides a browser-based editor that makes it easy to wire together flows using the wide range of nodes in the palette that can be deployed to its runtime in a single-click. The docs for Node-RED can be found [here](https://nodered.org/docs/). To install Node-RED run `sudo npm install -g --unsafe-perm node-red`. To Run `node-red` and open a browser at the link shown on the command line after starting.

## Why do the nodes exist
The Hyperledger Composer Node-RED nodes exist to make it easy for developers to integrate everything with a Blockchain. For example you could create a Node-RED flow that takes data from a temperature sensor and if the temperature falls outside a certain range you could record that on a Blockchain.

## Architecture
There a three Hyperledger Composer Nodes, and a Configuration Node.
### Input node
This listens for events from a Blockchain and then sends a message containing the event data.

### Mid Flow Node
This Node can do all the crud operations, then propagate a message to the next node in the flow.

### Output Node
This node can also do all the crud operations but the node is at the end of the flow.

### Configuration Node
This node allows you to specify which card the node should use to connect to a Blockchain.

Each Node is made up of some HTML, that describes the appearance of the node on the palette and the properties for the node; and some JavaScript that processes messages. Within the JavaScript the Hyperledger Composer Javascript Client APIs are used to interact with a Blockchain.

## How to Develop
The source for the nodes is in the Composer-Tools repository. To test the nodes you need to clone the repository and switch to the `composer-tools/packages/node-red-contrib-composer` directory. Next you need to run `npm link` to package up the nodes. Then switch to `~/.node-red` and run `npm link node-red-contrib-composer`. This will create a sym link and allow any changes you have made to the nodes to be seen.