# REST Server Verification
The composer REST server should be verified against the following platforms:
 - Ubuntu 14:04 & Ubuntu 16:04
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
Use the 1-line install here: 
```bash
$ cd ~/fabric-tools
$ ./downloadFabric.sh
$ ./startFabric.sh
$ ./createPeerAdminCard.sh
```

The download command is self explanatory.
The `startFabric.sh` script will se-tup 1 Peer, 1 Orderer, 1 Fabric CA and 1 CouchDB, each running inside their own docker VM.
The `createPeerAdminCard.sh` script will create a new directory `$HOME/.composer` which will contain a `cards` directory which contains a newly created business card, tailored for the local fabric and a `client-data` directory which contains a public/private key pair of files and a file containing a certificate.
The `createPeerAdminCard.sh` also 'imports' the card that it just created into the local card store.

Verify that the card was successfully imported into the store.
```bash
$ composer card list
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

Verify that the business network has started successfully using the new card
```bash
composer network ping -c admin@digitalproperty-network.card
```

Great stuff.  However, this card cannot be used by anyone else now, it must first be exported.
(Why? Well if you shared this to another user who tried to use it with their own fabric client connection e.g. playground, the composer runtime would go back to the CA server and re-enroll the user, getting new crypto material which wouldn't match what is already in place)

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

If you click the 'Connect now' link on the card then you will probably receive an error saying something like `Error: Error trying to ping. Error: Composer runtime (0.15.1-20171116023036) is not compatible with client (0.15.0)` 


# Starting up the REST server in Single User mode

To do this we can use the existing card that we've already exported.
```bash
$ composer-rest-server -c bnaadmin-shared.card -n never
```
In a more realistic deployment scenario, you'd create a new Participant and issue it with a new Identity and export the business network card for the REST server to run as.

Now, go to the server in your browser (http://localhost:3000) and use the UI to create a new Participant (POST on /Person)
Verify that you get a good return code and that the newly created Participant is listed in a GET call 

Now issue a new Identity (POST /System/identities/issue) using the participant we just created and using a random userid 
(which is eventually assoiated in the CA server with the certificate - I think).

# Running the REST server in Multi-User Mode

<TODO>
Document the exact steps to do this once I've tried it!
</TODO>