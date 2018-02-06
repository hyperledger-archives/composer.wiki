## What is a HSM
Hardware Security Module. It is a hardware cryptographic engine and a key store for storing private keys. You never want to give anyone your private key. Doing so compromises your security. Having access to a private key, for example, allows you to decrypt messages intended only for the private key owner, allows you to impersonate that other person, gives access to data you shouldn't be allowed to access.
Storing private keys on disk is only as secure as the access the operating system allows you to define. Storing private keys in a HSM provides far more security

## How do you interact with an HSM
HSM's can be created by multiple vendors and as such a vendor neutral way of interacting with HSMs is required. This specification is called PKCS#11. This specification requires some configuration information in order to interact with an HSM. This information is
- library - a platform native library which provides the implementation to communicate with the HSM
- slot - a number (it's meaning can be HSM specific)
- pin - a password/pin to allow access to the slot.

## How do you do things that require a private key
PKCS#11 provides an api that allows you to make a request of the HSM to perform some sort of activity that would require a private key. For example to create a CSR (Certificate Signing Request), which is something the fabric-ca accepts in order to generate a certificate for a registered user, you ask PKCS#11 to make a request to the HSM to create a CSR for you. If you already have a certificate then you are able to interact with the appropriate private key in an HSM by determining the SKI (Subject Key Indentifier) of that certificate.

## Composer support for HSM
Composer only provides access to an HSM from client side applications. Composer doesn't implement a PKCS#11 compliant api, this is provided by the fabric-node-sdk and we use the fabric-node-sdk api's in order to achieve this. In order to specify whether we want to work with a HSM or not depends on information stored in the connection profile. The information is or will be documented in our online docs
### Connection profile for 0.16.x
```
        {
            "name": "my-fabric-with-hsm",
            "type": "hlfv1",
            "orderers": [
                {
                    "url": "grpc://localhost:7050"
                }
            ],
            "ca": {
                "url": "http://localhost:7054",
                "name": "ca.org1.example.com"
            },
            "peers": [
                {
                    "requestURL": "grpc://localhost:7051",
                    "eventURL": "grpc://localhost:7053"
                },
            ],
            "channel": "composerchannel",
            "mspID": "Org1MSP",
            "timeout": "300",
            "hsm": {
                "library": "/usr/local/lib/myhsm.so",
                "slot": 0,
                "pin": 98765432
            }
        }

```
Note the `hsm` section
### Connection Profile for next release
```
"client": {
    "organization": "Org1",
    "connection": {
        "timeout": {
            "peer": {
                "endorser": "300",
                "eventHub": "300",
                "eventReg": "300"
            },
            "orderer": "300"
        }
    }
    "x-hsm": {
        "library": "/usr/local/lib/myhsm.so",
        "slot": 0,
        "pin": 98765432
    }
}
```
Note that this appears in the client section under the `x-hsm` property. Why is it x-hsm ? it's because even though the CCP defines the ability to configure this, it doesn't include a slot number only a label (and the node-sdk only supports a slot number whereas fabric uses a label). Also the node-sdk didn't add support in for that section of the CCP specification and so we have to have a composer only extension.

## Changes to Composer to support HSM and differences between 0.16.x and next releases
In general the changes to composer were quite small as the interaction required for HSM support in the node-sdk was very similar to what is there now. Most of the changes are confined the hlfconnection.js, the connection implementation for hlfv1. 

The Composer card create CLI function was changed to allow for a card to be created with only a public key. Obviously no private key is available, however you still need to provide PKCS#11 with the ability to locate the associated private key that is paired with the certificate. This is done by calculating the SKI (Subject Key Identifier) from the certificate and passing that value along with the certificate into the node-sdk in order to create the user and store it in the `client-data` section of the file card store.

There is a difference between capabilities between 0.16.x and next. In 0.16.x Composer will only work with a business network card store (either the file or in memory implementations we have). In the next release Composer will also work with the wallet implementation. This enables the Rest server to store the rest of the crypto information that would normally be stored in the file system in locations such as MongoDB. I would also expect the cloud store (coming soon) to also support something similar

### integrated and functional test changes
Both of these now test the HSM capability using something called `softhsm`. It is important to note that we use softhsm 2.0.0 rather than the latest release. The reason for this is that newer versions of softhsm autogenerate slot numbers when you initialise them making it more of a pain to automate. 2.0.0 honoured the slot number you wanted to use when you initialise hsm. Also for completeness I believe this is the version that fabric uses for their tests.

## Installing softhsm locally.
This is taken from the travis build scripts. For Mac users, sorry someone else needs to provide details here and there's no point trying to do this on windows
```
# install softhsm
mkdir softhsm
cd softhsm
curl -O https://dist.opendnssec.org/source/softhsm-2.0.0.tar.gz
tar -xvf softhsm-2.0.0.tar.gz
cd softhsm-2.0.0
./configure --disable-non-paged-memory --disable-gost
make
sudo make install

# now configure slot 0 with pin
sudo mkdir -p /var/lib/softhsm/tokens
sudo chmod 777 /var/lib/softhsm/tokens
softhsm2-util --init-token --slot 0 --label "ForComposer" --so-pin 1234 --pin 98765432
```