This Wiki is a knowledge base to help Composer folks having issues we class as  "_we've seen something similar before"_ :-)  :1st_place_medal:  :2nd_place_medal: :3rd_place_medal: :rocket: 

See list of topic areas below. Click on one ; it will navigate you 'inline' to that topic breakout, you can check for answers there.

Each section has links to suggested solutions - you can open these in a new window:

* **Documented Resolutions** 
* **Stack Overflow threads**
* **Rocketchat threads**

If you still have an issue,  see link here on how to get help. the best place to get it answered is actually on [Stack Overflow](https://stackoverflow.com/questions/tagged/hyperledger-composer). You simply create a problem with: The actual problem title, background context, Composer version, Operating System/version, what steps you took to reach this issue, any supporting logs, script or model files - so as to help troubleshoot or identify where the problem lies. Thank you

Colons can be used to align columns.

| Tables        | Are           | Cool  | | Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:| | ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 | | col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 | | col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 | | zebra stripes | are neat      |    $1 |


:link:  [Blockchain Recap](#Blockchain)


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



<a name="Blockchain"></a>
:information_source:  Blockchain Recap

There are two place which "store" data in Hyperledger Fabric:

    * the ledger
    * the state database ('World state')

The ledger is the actual **"blockchain"**. It is a file-based ledger which stores serialized blocks. Each block has one or more transactions. Each transaction contains a 'read-write set' which modifies one or more key/value pairs. The ledger is the definitive source of data and is immutable.

The **state database** (or 'World State') holds the last known committed value for any given key - an indexed view into the chain’s transaction log. It is populated when each peer validates and commits a transaction. The state database can always be rebuilt from re-processing the ledger (ie replaying the transactions that led to that state). There are currently two options for the state database: an embedded LevelDB or an external CouchDB.

As an aside, if you are familiar with Hyperledger Fabric 'channels', there is a separate ledger for each channel.

The chain is a transaction log, structured as hash-linked blocks, where each block contains a sequence of _N_ transactions. The block header includes a hash of the block’s transactions, as well as a hash of the prior block’s header. In this way, all transactions on the ledger are sequenced and cryptographically linked together.

The state database is simply an indexed view into the chain’s transaction log, it can therefore be regenerated from the chain at any time.

Source: http://hyperledger-fabric.readthedocs.io/en/release/ledger.html
