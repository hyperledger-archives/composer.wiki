# REST Server Verification
The composer REST server should be verified against the following platforms:
 - MacOS 10
 - Node v8.9.1

 # Reset the current environment
Kill any existing docker containers
```bash
$ docker kill $(docker ps -q)
$ docker rm $(docker ps -aq)
$ docker rmi $(docker images dev-* -q)
```

Clear out any old credentials and connection profile and card directories
```bash
$ rm -rf ~/.composer
$ rm -rf ~/.composer-credentials
$ rm -rf ~/.composer-connectionProfiles
```

Remove any globally installed version of the composer tools
```bash
$ npm uninstall -g composer-cli
$ npm uninstall -g composer-rest-server
$ npm uninstall -g composer-playground
```
# Install the Unstable versions of composer CLI, REST Server and playground that we want to test
```bash
$ npm install -g composer-cli@unstable
$ npm install -g composer-rest-server@unstable
$ npm install -g composer-playground@unstable
```

# Install the fabric tools
```bash
$ mkdir ~/fabric-tools && cd ~/fabric-tools
$ curl -O https://raw.githubusercontent.com/hyperledger/composer-tools/master/packages/fabric-dev-servers/fabric-dev-servers.zip
$ unzip fabric-dev-servers.zip
```

# Fire up the local fabric
The download command is self explanatory.
The `startFabric.sh` script will setup 1 Peer, 1 Orderer, 1 Fabric CA and 1 CouchDB, each running inside their own docker VM.
The `createPeerAdminCard.sh` script will create a new directory `$HOME/.composer` which will contain a `cards` directory which contains a newly created business card, tailored for the local fabric and a `client-data` directory which contains a public/private key pair of files and a file containing a certificate.
The `createPeerAdminCard.sh` also 'imports' the card that it just created into the local card store.

```bash
$ cd ~/fabric-tools
$ ./downloadFabric.sh
$ ./startFabric.sh
$ ./createPeerAdminCard.sh
```

Verify that the card was successfully imported into the store.
```bash
$ composer card list
```
```
Connection Profile: hlfv1
┌───────────────────────────────┬───────────┬─────────────────────────┐
│ Card Name                     │ UserId    │ Business Network        │
├───────────────────────────────┼───────────┼─────────────────────────┤
│ PeerAdmin@hlfv1               │ PeerAdmin │                         │
└───────────────────────────────┴───────────┴─────────────────────────┘
```
Now we'll install and start the digital property business network in 2 steps. 
1. Install a runtime (or deploy the Composer chaincode which requires the 'PeerAdmin' role in the running Fabric) 
2. Upload and start the business network (which requires a 'ChannelAdmin' role in the running Fabric) 

These userids are built into the docker images that are running.

```bash
$ composer runtime install -c PeerAdmin@hlfv1 -n digitalproperty-network
```

Now upload the business network definition and instantiate it in the chaincode.

```
$ composer network start -a digitalproperty-network.bna -c PeerAdmin@hlfv1 -A admin -S adminpw -f bnaadmin.card
```

Wow, that's a heck of a command. What does it do?

Firstly it instantiates and starts the business network using the identity defined in the card called PeerAdmin@hlfv1 which is already in the card store. (The user 'admin' with secret 'adminpw' is assigned as a 'Channel Admin' role in the docker container running the peer).
It then binds the `admin` userid in the CA server to be a 'NetworkAdmin' system role in the business network. Finally it writes out a new Business Network card for the newly bound admin identity called admin@digitalproperty-network to a file called bnaadmin.card.

Now, in order to actually be able to use this card, we have to import it into the card store.

```bash
composer card import -f bnaadmin.card
```

Verify that it was successfully imported
```base
composer card list
```
You should now see 2 business network cards listed:
```
Connection Profile: hlfv1
┌───────────────────────────────┬───────────┬─────────────────────────┐
│ Card Name                     │ UserId    │ Business Network        │
├───────────────────────────────┼───────────┼─────────────────────────┤
│ admin@digitalproperty-network │ admin     │ digitalproperty-network │
├───────────────────────────────┼───────────┼─────────────────────────┤
│ PeerAdmin@hlfv1               │ PeerAdmin │                         │
└───────────────────────────────┴───────────┴─────────────────────────┘
```

Verify that the business network has started successfully using the new card.  

Note that this step **must** be performed so that the certificates are retrieved and stored in the card (and replace the userid/secret). This essentially allows the card to be shareable across components once it has been exported.

```bash
composer network ping -c admin@digitalproperty-network
```

Great stuff.  However, this card cannot be used by anyone else now, it must first be exported.
Why? Well, if you shared this to another user who tried to use it with their own fabric client connection e.g. playground, the composer runtime would go back to the CA server and re-enroll the user, getting new crypto material which wouldn't match what is already in place

To export the Business Network card
```bash
composer card export -n admin@digitalproperty-network -f bnaadmin-shared.card
```

You can then try to import this into Playground and see whether you can connect to the locally running Fabric.
Start up a local Playground
```bash
composer-playground
```
This should fire up a browser that connects to a server at http://localhost:8080/login
After clicking the 'Let's Blockchain' button then click the 'Import Business Network Card' and drop the file that we exported into the dialog that appears.

Check that the card can successfully be imported. 

Now click the 'Connect now' link on the card and check that Playground has successfully connected to the business network.


# Starting up the REST server in Single User mode

To do this we can use the existing card in the card and accepting the defaults:
```bash
$ composer-rest-server
? Enter the name of the business network card to use: **admin@digitalproperty-network**
? Specify if you want namespaces in the generated REST API: always use namespaces
? Specify if you want to enable authentication for the REST API using Passport: No
? Specify if you want to enable event publication over WebSockets: Yes
? Specify if you want to enable TLS security for the REST API: No

To restart the REST server using the same options, issue the following command:
   composer-rest-server -c admin@digitalproperty-network -n always -w true

Discovering types from business network definition ...
Discovered types from business network definition
Generating schemas for all types in business network definition ...
Generated schemas for all types in business network definition
Adding schemas for all types to Loopback ...
Added schemas for all types to Loopback
Web server listening at: http://localhost:3000
Browse your REST API at http://localhost:3000/explorer

```

Now, go to the server in your browser (http://localhost:3000) and use the UI to create a new Participant (POST to the Person type)
Verify that you get a good return code and that the newly created Participant is listed in a GET call 

Now issue a new Identity (POST /System/identities/issue) using the participant we just created 
Ensure a 200 return code and then download the card that is issued from the link in the UI.
Note: remember to add the namespace onto the participant when issuing the identity `net.biz.digitalPropertyNetwork.Person#exampleParticipant`

Check that you can import this card into the card store.
```bash
$ composer card import -f YourSpecifiedUserID\@digitalproperty-network.card
```
Test that you can CRUD other participants and types successfully and make sure that your changes are reflected in the Playground in the 'Test' tab.

Congratulations!

# Running the REST server in Multi-User Mode

Stop the currently running REST server using `Ctrl-C`.

You will need to setup an authentication strategy for the REST server so that individual clients can identify themselves.  
Follow the [Enabling Authentication documentation](https://hyperledger.github.io/composer/integrating/enabling-rest-authentication.html) to setup the REST server with authentication enabled using the GitHub OAuth Passport strategy.

Start the server back up in multi-user mode using
```bash
$ composer-rest-server -c admin@digitalproperty-network -m true
```

Note that the -m option implies the -a option implicitly and you will know that you're running in Multi-user mode since you can now see the 'Wallet' system type in the REST server explorer page. 

Now, navigate to the REST API explorer at http://localhost:3000/explorer/. If multiple user mode has been successfully enabled, any attempts to call one of the business network REST API operations using the REST API explorer should be rejected with an `Authorization Required` error message.

Authenticate your browser with GitHub by visiting 
http://localhost:3000/auth/github

Check that a token is displayed when you are redirected back to localhost.

Check that the wallet does not contain any business network cards by calling the GET operation on the /wallet endpoint and checking for an empty array response.

In the Playground UI, create a new Participant and Issue a new identity for that Participant.  Activate the identity (must be done before export) and then from the 'My Business Networks' page, export the Business Network card.

Back in the REST server UI, import the card into the wallet by calling the POST /wallet/import operation.

Check that the wallet does contain the business network card by again calling the  GET /wallet operation.

Now check that you can use the REST server UI to access the objects that you created in earlier steps.  You can also do this from the command line using the Access Token that's shown in the UI with something like:
```bash
curl -X GET -H 'Accept: application/json' -H 'X-Access-Token:<YOUR_ACCESS_TOKEN_HERE' 'http://localhost:3000/api/net.biz.digitalPropertyNetwork.Person'
``` 

Congratulations!