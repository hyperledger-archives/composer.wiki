This Wiki is a knowledge base to help Composer folks having issues we class as  "_we've seen something similar before"_ :-)  :1st_place_medal:  :2nd_place_medal: :3rd_place_medal: :rocket: :recycle: :sos: . The idea is we help steer you towards a resolution :ok_man: 

Using is easy-peasy :last_quarter_moon_with_face: - find your topic area, and check out related issues. 



<a name="top"></a>

***

### :basecamp:  TOPIC INDEX   :basecamp:

Colons can be used to align columns.

| Topic       | Topic         | Topic  |
| ------------- |:-------------:| -----:|
| :link:  [Blockchain Recap](#recap)   | :link:  [Business Network Cards](#bizcards)| :link:  [Issues](#issue) |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |
| col 4 is      | centered      |   $12 |

***
Each topic area has links to suggested solutions (you can open these in a new window) sourced from:

* **Documented Resolutions** 
* **Stack Overflow threads**
* **Rocketchat threads**


If you still have an issue,  see :link:  [here ](#issue)    


LOTS OF TEXT
LOTS OF TEXT
LOTS OF TEXT
LOTS OF TEXT
LOTS OF TEXT
LOTS OF TEXT
LOTS OF TEXT
LOTS OF TEXT
LOTS OF TEXT
LOTS OF TEXT
LOTS OF TEXT
LOTS OF TEXT
LOTS OF TEXT
LOTS OF TEXT
LOTS OF TEXT
LOTS OF TEXT



<a name="recap"></a>

### :information_source:  Blockchain Recap

There are two place which "store" data in Hyperledger Fabric:

    * the ledger
    * the state database ('World state')

The ledger is the actual **"blockchain"**. It is a file-based ledger which stores serialized blocks. Each block has one or more transactions. Each transaction contains a 'read-write set' which modifies one or more key/value pairs. The ledger is the definitive source of data and is immutable.

The **state database** (or 'World State') holds the last known committed value for any given key - an indexed view into the chain’s transaction log. It is populated when each peer validates and commits a transaction. The state database can always be rebuilt from re-processing the ledger (ie replaying the transactions that led to that state). There are currently two options for the state database: an embedded LevelDB or an external CouchDB.

As an aside, if you are familiar with Hyperledger Fabric 'channels', there is a separate ledger for each channel.

The chain is a transaction log, structured as hash-linked blocks, where each block contains a sequence of _N_ transactions. The block header includes a hash of the block’s transactions, as well as a hash of the prior block’s header. In this way, all transactions on the ledger are sequenced and cryptographically linked together.

The state database is simply an indexed view into the chain’s transaction log, it can therefore be regenerated from the chain at any time.

Source: http://hyperledger-fabric.readthedocs.io/en/release/ledger.html

#### :card_index: [back to base camp :camping: ](#top)  

<a name="bizcards"></a>

### :information_source:  Business Network Cards

A Business Network Card provides the means to connect to a Composer business network which runs in a Composer runtime container. It is only possible to access a Composer business network through a valid Business Network Card. It consists of a connection profile, some metadata for the identity using it, and ultimately, a set of credentials (certificate/private key). An identity can have one or more cards, to connect to one or more business networks.

The benefits are that once you export a card, it is a portable card to connect to the Composer business network running on the blockchain network, so can be issued/given to someone (usually that real identity in that Organisation) to then transact on business network, on the blockchain network.

Best practices with cards:

When you create a card file (eg. user4.card, networkAdmin.card) on disk for the first time (eg, from CLI, Playground export or using APIs) - it will most likely just have the single-use enrolment id and secret (as opposed to the certificate/key combo). To populate that card, with the certificate/key info (so the user can use it and be recognised by your Certificate of Authority or CA instance) - ensure you follow the sequence below:

* Import the card (eg. composer card import --file networkAdmin.card` or `composer card import -f user4.card` ) into the CARD STORE (ie the only way to use the business network cards is to use either the CLI, Playground or the Composer APIs to actually import it into the cardstore 
* Ping the business network using that card (eg. composer network ping -c admin@tutorial-network` or `composer network ping -c user4@trade-network` ) so that it gets 'used' and therefore downloads the credentials (cert/key combo) into the card store
* Export the business network card (via Playground, CLI, APIs) to disk (eg. myfile.card). This is a file you can share (if you want someone else to use it  - and assuming of course this is the first time on this fabric blockchain network it is being imported :-) 

When you create a card (either by starting a Business Network for the first time, or by issuing an identity) the card has a one time secret in it. The first time you use a card,  it connects with a one-time secret and then certificates are downloaded and the secret is no longer valid. If you attempt to re-use the card with the secret in it, it registers a different identity.

More technical:

Together, both `cards` and `client-data` directories are an integral part of the whole card structure. `client-data` is where the hlfv1 composer connector will store the identity credentials for a card (either by importing or when it enrolls an identity). eg for `admin@tutorial-network` it will have the usual client crypto artifacts eg. 'admin' xx-priv, xx-pub (It’s what was previously stored in ~/.composer-credentials). 
The imported cards get persisted to the `cards` subdirectory.. If a card contains only an enrollment secret, this will get used on 'first use' to obtain the certificate, which will get stored initially only in`client-data`. Certainly includes the certificate and private key for the user identity (which come either directly from the imported business network card, or are retrieved using the enrollment secret from the imported business network card). If the card is subsequently exported then any certificate data gets retrieved from `client-data` and added to the card content that is handed back, If you like, one acts as the card store including busness network metadata elements and the other is the working client credentials store and cache.. 

#### :card_index: [back to base camp :camping: ](#top)   

<a name="issue"></a>

### :information_source:  Creating an Issue for a Composer problem

The best place to get it answered is actually on [Stack Overflow](https://stackoverflow.com/questions/tagged/hyperledger-composer). 

You simply create a problem with the tag 'hyperledger-composer'  and provide: 

* The problem title
* background context
* Composer version
* Operating System/version
* what steps you took to reach your current situation or state
* any supporting logs, script or model files - so as to help troubleshoot or identify where the problem lies. 

Thank you

#### :card_index: [back to base camp :camping: ](#top)   
