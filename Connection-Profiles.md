## Introduction
Connection profiles are used by client side applications, playground, The rest server and unit tests to be able to connect to some type of distributed ledger. Connection profiles are used by `connectors` to determine how to connect to the required implementation. Currently there are 3 connectors
- embedded
- web
- hlfv1

A connection profile defines which connector to use and then also provides information about what to connect to and how, if required.
The connection profile format is different between 0.16.x and master. The format of each branch will be discussed separately.
In the case of the embedded and web connectors, their connection profiles are simple. A 0.16.x version for embedded and web look like
```
{
   name: 'embedded',
   type: 'embedded'
}
```
```
{
   name: 'web',
   type: 'web'
}

```
The master branch versions are almost identical except you replace `type` with `'x-type'`. Note you must surround x-type with single quotes.
Parsing of the embedded and web connection profiles are trival. The composer code has to parse just the basics of the connection profile (ie the type) to determine which connector should be used and will thus parse the rest of the connection profile. The embedded and web connectors don't make any further use of the connection profiles.
## 0.16.x Connection Profiles for hyperledger fabric
The format of these connection profiles are 'owned' by the composer codebase. 
`composer-connector-hlfv1/lib/hlfconnectionmanager.js` has code that parses hlfv1 connection profiles and creates all the required node-sdk objects required to communicate with a hyperledger fabric.
details of the structure of the connection profile can be found in the composer reference documentation.
[0.16.x Connection Profiles](https://hyperledger.github.io/composer/reference/connectionprofile)
- Although orderers is specified as an array and thus you can specify more than 1 orderer, the limitation in the node-sdk is that only the first orderer listed is used. There is no failover
### How many connection profiles do I need ?
Consider a fabric network that has multiple organisations. Each organisation will need to be able to install chaincode on their peers and each organisation will need to be able to transact or query on that network. Therefore each organisation will need a connection profile to install to only their peers and then they will need a different connection profile in order to transact/query on the business network. Finally it needs to be agreed who has the ability to start a network, and whoever that is will require a different connection profile again.
The multi-org tutorial describes the connection profile needs [multi-org](https://hyperledger.github.io/composer/tutorials/deploy-to-fabric-multi-org).
But here are some things that are worth pointing out
- a chaincode install connection profile in theory doesn't require an orderer definition but is unlikely to successfully parse (not tried it :-) )
- a chaincode install connection profile should only list the peers for the owners organisation it targets
- a transact/query connection profile should only define the MSPid for the owners organisation. 
- a transact/query connection profile will list peers for the specific organisation as well as peers in other organisations. For peers in the owners organisation you should specify the peers `eventURL` property. For peers in the other organisations, unless you know you specifically have the authority to do so, you should not specify the `eventURL` property.
- a query request is only ever sent to the first peer defined in the connection profile.
## Master 'Common Connection Profiles' for hyperledger fabric 1.1
As you can see it's a pain to have to maintain so many connection profiles for different tasks. Some of the goals of the common connection profile was to solve
- To address the multiple profile problem
- To move the concept of a connection profile into hyperledger fabric
Further work will hopefully be done in the future where there is no need to a connection profile file. You should be able to get the latest information from the fabric network. This will address the issue of how to handle a network that changes. Currently everyone needs to update their connection profile as the network changes (eg a new organisation joins the network).
So what's different
- The hlfv1 connector doesn't parse the connection profile, it is all done by the node-sdk. The connector will retrieve information from the node-sdk about the configuration to help it interact with the fabric appropriately where necessary
- A common connection profile describes all elements of the network, All the peers and their roles, all the orderers, all the ca's, all the organisations and all the channels.
Although we don't own the specification of these connection profiles anymore we have tried to provide some helpful documentation in our next docs. The single org tutorial and the multi-org tutorial provide examples and information as well as the connection profile reference (which also has a link to information in the node-sdk documentation).
   - [single-org](https://hyperledger.github.io/composer/next/tutorials/deploy-to-fabric-single-org)
   - [multi-org](https://hyperledger.github.io/composer/next/tutorials/deploy-to-fabric-multi-org)
   - [reference](https://hyperledger.github.io/composer/next/reference/connectionprofile)

Important points to note
- Common connection profiles can be defined as YAML or JSON. Composer supports the YAML format when creating a business network card, but converts it to JSON and it is always stored in the card store as JSON and also when exported
- all composer specific extensions to the profile format start with 'x-' for example
`x-type`, `x-commit-timeout`, `x-hsm`.
- Note that `type` from the 0.16.x is now `x-type` in the CCP. This also applies to the embedded and web connectors. This is the reason composer cannot delete cards in the card store that were put there by 0.16.x version. It also means that unit tests will fail if you upgrade from 0.16.x to master as the embedded profile needs to be changed.
- You have to have a client section, eg org will add their own definitions
- The peer roles all default to true unless specified otherwise
- The connector continues to send a query request to a single peer and it will be a peer in the clients organisation but not necessarily the first defined one. 
- Composer can only support a single channel interaction and as such if a CCP has multiple channels defined it will choose the first defined one (hopefully :-) )
- If you want to control what peers are used for query and what peers are used for chaincode events for example you should do this by setting the peer roles to false as required. 

