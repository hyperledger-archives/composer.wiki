The following is a set of scenarios that should be possible using the Playground



## Playground and Runtime
This scenario will work both the runtime and playground

Install the unstable cli and composer playground

Obtain the unstable cli package:
```bash
$ npm install -g composer-cli@unstable
```

Obtain the unstable cli package:
```bash
$ npm install -g composer-playground@unstable
```

Obtain the unstable rest server package:
```bash
$ npm install -g composer-rest-server@unstable
```

Stand up a local fabric:
```
# Execute the following 5 steps, to stand up a runtime Fabric 
$ mkdir fabric-tools && cd fabric-tools
$ curl -O https://raw.githubusercontent.com/hyperledger/composer-tools/master/packages/fabric-dev-servers/fabric-dev-servers.zip
$ unzip fabric-dev-servers.zip
$ ./startFabric.sh # will remove containers that exist previously including dev-* containers
$ ./createPeerAdminCard.sh
```

Perform the following:
 - Navigate to the unstable [Playground on Bluemix](http://composer-playground-unstable.mybluemix.net/) and export the vehicle lifecycle business network
 - Deploy the BA using the CLI
 - Start the local playground via `composer-playground` command
 - Landing page should show PeerAdmin card created
 - Import the NetworkAdmin card created by the CLI
 - Connect to the VLD business network
 - Create two new participants in playground, Issue 2 IDentities and export the cards A and B (via 'Send it to someone else')
 - Import the Playground exported cards A and B using the CLI
 - Use the newly imported (playground export A) card to interact with the business network via CLI command(s)
 - Stand up the REST server using card B as the discovery ID 
 - Use the REST SERVER to interact with the business network
 - In Playground revoke A's ID
 - On the command line use A's card to interact with the CLI (the command should fail)