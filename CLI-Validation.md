The CLI should be verified against the following platforms:
 - Ubuntu Ubuntu 16:04
 - MacOS 10

A fresh virtualised image should be used where possible, to ensure that the process will be as that of a new user with a fresh machine. This does however preclude this process from detecting issues where a user already has some components (dependancies etc) pre-installed and may cause a conflict with script files provided.

## CLI Testing

On a fresh VM it is necessary to install the current unstable cli package, stand up a fabric (local), then deploy and interact with a BNA on that fabric.

Obtain the unstable cli package:
```bash
$ npm install -g composer-cli@unstable
```

Stand up a local fabric:
```
# Execute the following 5 steps, to stand up a runtime Fabric 
$ mkdir fabric-tools && cd fabric-tools
$ curl -O https://raw.githubusercontent.com/hyperledger/composer-tools/master/packages/fabric-dev-servers/fabric-dev-servers.zip
$ unzip fabric-dev-servers.zip
$ ./startFabric.sh # will remove containers that exist previously including dev-* containers
$ ./createPeerAdminCard.sh  # will create and import the PeerAdmin card to allow runtime install and network start
```

Obtain two BNA files from ['unstable' Composer Playground on Bluemix](http://composer-playground-unstable.mybluemix.net/). One of these should be the Basic Sample Network (my-basic-sample). Import a sample and then export the original sample, and an edited sample that has included a new Asset and Participant. This guide will assume that the 'Basic Sample Network' (`my-basic-sample` in its package.json) has been exported from Playground.

### CLI Commands

1) Build a new BNA file
    - create a directory  `mkdir cli-tests && cd cli-tests`
    - move the exported file into there with something like `mv ~/Downloads/basic-sample-network.bna .` 
    - unzip the exported BNA file with something like `unzip basic-sample-network.bna`
    - delete the original BNA file with something like `rm basic-sample-network.bna`
    - build a BNA by targeting the folder that was created on unzip ``` composer archive create -t dir -a my-basic-sample.bna -n . ```

2) Install a business network with a card at Fabric
    ``` composer runtime install --card PeerAdmin@hlfv1 --businessNetworkName basic-sample-network ```

3) Start the business network  
    ``` composer network start --card PeerAdmin@hlfv1 --networkAdmin admin --networkAdminEnrollSecret adminpw --archiveFile my-basic-sample.bna --file networkadmin ```

4) Import the network administrator identity  
    ```composer card import --file networkadmin ```

5) Check the network
    - ping: ``` composer network ping --card admin@my-basic-sample ```
    - list assets ``` composer network list --card admin@my-basic-sample -r org.acme.sample.SampleAsset ```

6) Update with the edited BNA
    - update ``` composer network update --card admin@my-basic-sample -a v2.bna ```
    - ping ``` composer network ping --card admin@my-basic-sample ```
    - list all ``` composer network list --card admin@my-basic-sample ```
    - check that the new items are listed

7) Create and check participants
    - create first ``` composer participant add --card admin@my-basic-sample -d '{"$class":"org.acme.sample.SampleParticipant","participantId":"bob","firstName":"bob","lastName":"bobbington"}' ```
    - create second ``` composer participant add --card admin@my-basic-sample -d '{"$class": "org.acme.sample.SampleParticipant","participantId": "participantId:111","firstName": "sally","lastName": "sallyington"}' ```
    - check ``` composer network list --card admin@my-basic-sample ```

8) Submit a transaction
    - submit a system transaction to add asset ```composer transaction submit --card admin@my-basic-sample -d '{"$class": "org.hyperledger.composer.system.AddAsset","registryType": "Asset","registryId": "org.acme.sample.SampleAsset", "targetRegistry" : "resource:org.hyperledger.composer.system.AssetRegistry#org.acme.sample.SampleAsset", "resources": [{"$class": "org.acme.sample.SampleAsset","assetId": "newAsset","owner": "resource:org.acme.sample.SampleParticipant#bob","value": "101"}]}'```
    - Submit a user transaction ```composer transaction submit --card admin@my-basic-sample -d '{"$class": "org.acme.sample.SampleTransaction",  "asset": "resource:org.acme.sample.SampleAsset#newAsset",  "newValue": "5"}'```
    - list all ``` composer network list --card admin@my-basic-sample ```
    - list assets ``` composer network list --card admin@my-basic-sample -r org.acme.sample.SampleAsset ```

9) Work with IDs
    - list current IDs ``` composer identity list  --card admin@my-basic-sample  ```
    - issue to bob ``` composer identity issue --card admin@my-basic-sample -u newUser1 -a "resource:org.acme.sample.SampleParticipant#bob" ``` (note the file name of the card created for this new identity)
    - list current IDs again ``` composer identity list --card admin@my-basic-sample ``` (check the state of the newUser1 ID is **ISSUED**)
    - import the card created by the _identity issue_ command above ``` composer card import --file newUser1@my-basic-sample.card ```
    - check the card has been imported ``` composer card list   ```
    - connect to the business network using the newUser1 card ``` composer network list --card newUser1@my-basic-sample ```
    - list current IDs again ``` composer identity list --card admin@my-basic-sample ``` (check the state of the newUser1 ID has changed to **ACTIVATED**)
    - Obtain the long uuid (identityId) for newUser1
    - revoke the id ``` composer identity revoke --card admin@my-basic-sample -u theLongUUID ```
    - list current IDs again ``` composer identity list --card admin@my-basic-sample ``` (check the state of the newUser1 ID has changed to **REVOKED**)
    - check that the id can't do anything ``` composer network list --card newUser1@my-basic-sample ```


