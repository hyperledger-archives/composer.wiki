## What is a HSM ?
Hardware Security Module. It is a hardware cryptographic engine and a key store for storing private keys. You never want to give anyone your private key. Doing so compromises your security. Having access to a private key, for example, allows you to decrypt messages intended only for the private key owner, allows you to impersonate that other person, gives access to data you shouldn't be allowed to access.
Storing private keys on disk is only as secure as the access the operating system allows you to define. Storing private keys in a HSM provides far more security

## How do you interact with a HSM
HSM's can be created by multiple vendors and as such a vendor neutral way of interacting with HSMs is required. This specification is called PKCS#11. This specification requires some configuration information in order to interact with an HSM. This information is
- library - a platform native library which provides the implementation to communicate with the HSM
- slot - a number (it's meaning can be HSM specific)
- pin - a password/pin to allow access to the slot.

## How do you utilise a HSM when you need a private key ?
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
In general the changes to composer were quite small as the interaction required for HSM support in the node-sdk was very similar to what is there now. Most of the changes are confined the hlfconnectionmanager.js, the connection manager implementation for hlfv1. 

The Composer card create CLI function was changed to allow for a card to be created with only a public key. Obviously no private key is available, however you still need to provide PKCS#11 with the ability to locate the associated private key that is paired with the certificate. This is done by calculating the SKI (Subject Key Identifier) from the certificate and passing that value along with the certificate into the node-sdk in order to create the user and store it in the `client-data` section of the file card store.

There is a difference between capabilities between 0.16.x and next. In 0.16.x Composer will only work with a business network card store (either the file or in memory implementations we have). In the next release Composer will also work with the wallet implementation. This enables the Rest server to store the rest of the crypto information that would normally be stored in the file system in locations such as MongoDB. I would also expect the cloud store (coming soon) to also support something similar

### integrated and functional test changes
Both of these now test the HSM capability using something called `softhsm`. It is important to note that we use softhsm 2.0.0 rather than the latest release. The reason for this is that newer versions of softhsm autogenerate slot numbers when you initialise them making it more of a pain to automate. 2.0.0 honoured the slot number you wanted to use when you initialise hsm. Also for completeness I believe this is the version that fabric uses for their tests.

## Can I have some identities managed by HSM and some not ?
You can, but there are limitations and these limitations will be in both releases. I'm not sure in the real world whether that kind of scenario is sensible...
The limitations arise from from the following 2 CLI commands
- `composer network start` (and also `composer network deploy` but we try to forget that one exists now)
- `composer identity issue`
These CLI commands create new cards, but they are created using the connection profiles of the cards used to perform the task. 
### `composer network start`
This uses a fabric level admin identity, which we define with our composer tools as PeerAdmin@hlfv1. This identity is generated by `cryptogen` and so isn't HSM managed. So the problem is that the card created for the identity to be bound to a NetworkAdmin Participant won't be HSM managed either if you specify the `-S` for the secret. There are solutions to this problem.
- import the newly created card and manually modify the connection.json in the card store and add the hsm section as required. This will only work if you have specified -S option and the admin identity has not been enrolled
- unzip the newly created card, modify the connection.json and re-zip then import. Again this will only work if you have specified -S option and the admin identity has not been enrolled
- Before starting the network you request the admin identity using a card that has an HSM enabled profile then start the network but use the -C option. Delete the newly created card and use `composer card create` to build a new card from the public certificate you used in the -C option and the HSM enabled connection profile
### `composer identity issue`
This uses a business network level identity that can perform an issue request in the runtime but can also register a new user in the fabric ca (ie has issuer authority). In our composer dev server setup that is usually the admin identity created when do perform a start.
We know that the newly created card will only have a secret in so there are several ways to solve this problem
- unzip the card, modify connection.json and re-zip the card and then import it into the card store
- if you have already imported the card but you must not have used it, you can modify the connection.json in the card store
- you can do the following
   - enroll admin again using `identity request` with an HSM enabled card (the id and certs present don't matter as they are never used on this command). 
   - bind the new admin public cert to the NetworkAdmin#admin participant
   - create a new card file for this identity with an HSM enabled profile and include the new admin public cert in the card and import this card file, then use this new card to perform identity issue. 

This relies on the fact that you are allowed to enroll admin multiple times. If you have a different identity created using composer identity issue you can only enroll that user once. If it works for you then you don't have the fabric-ca fix that addresses a problem in the CA :-)

I will leave it as an exercise to work out the sequence of steps required to not use the fabric bootstrap registrar but rather a different identity (using just the Composer CLI commands, not the fabric-ca-client)

## Playground
No explicit support for playground in either release.

## Installing softhsm locally.
This is taken from the travis build scripts. For Mac users, sorry someone else needs to provide details here and there's no point trying to do this on windows
```
sudo apt-get -y install libssl-dev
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
the library can be found at `/usr/local/lib/softhsm/libsofthsm2.so` and this is the library you need to supply for the HSM library property or specify it in an environment variable and reference that environment variable in the connection profile as per the documentation.

# For Mac Users
To install locally on Mac, users will basically need to download and build the source code for SoftHSM.  There are some tools that you will need to achieve this and the best way to manage the installation and confiuration of all this is to use the [Homebrew](https://brew.sh/) package manager for MacOS

To check if you already have Homebrew, open a Terminal session and issue the command `brew --version`

If it's not installed then you can issue this command from a terminal to install it

```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

Once you have brew installed, you can install the pre-requisite software required to build SoftHSM by issuing the following commands
```
brew install automake
brew install libtool
brew install openssl
brew install gnu-tar
```

Now you need to download the SoftHSM source code using
```
mkdir ~/HSM && cd ~/HSM
curl -OL https://github.com/opendnssec/SoftHSMv2/archive/2.0.0.tar.gz
gtar zxvf 2.0.0.tar.gz 
cd SoftHSMv2-2.0.0
```

Now you can follow the instructions in the [SoftHSM Project](https://github.com/opendnssec/SoftHSMv2/tree/master) to build/install SoftHSM.  I'll put them here for convenience and because they're slightly different in the Travis build script for Composer.

First run:
```
sh ./autogen.sh
```
You should see some output like this:
```
glibtoolize: putting auxiliary files in '.'.
glibtoolize: copying file './ltmain.sh'
glibtoolize: putting macros in AC_CONFIG_MACRO_DIRS, 'm4'.
glibtoolize: copying file 'm4/libtool.m4'
glibtoolize: copying file 'm4/ltoptions.m4'
glibtoolize: copying file 'm4/ltsugar.m4'
glibtoolize: copying file 'm4/ltversion.m4'
glibtoolize: copying file 'm4/lt~obsolete.m4'
configure.ac:45: installing './compile'
configure.ac:182: installing './config.guess'
configure.ac:182: installing './config.sub'
configure.ac:37: installing './install-sh'
configure.ac:37: installing './missing'
src/bin/dump/Makefile.am: installing './depcomp'
parallel-tests: installing './test-driver'
```

If you have problems at this stage then make sure you have the Xcode command line tools installed. There are plenty of blog posts out there about this but you can usually just issue `sudo xcode-select --install` to install them.  
If you're still having problems, sometimes a `sudo xcode-select --reset` can fix things up nicely.


Next run this:
```
./configure --disable-non-paged-memory --disable-gost
```

You should get a lot more output at this stage but no errors.  
Now you can compile the code using 
```
make
```
This will again produce a lot of output but again, no errors.
Once made, you can now install the libraries using 
```
sudo make install
```
Again, no errors should result from this.

Once this has been completed, you should have a new command available to you:
```
/usr/local/bin/softhsm2-util
```

The default location of the config file is 

You can now use this to initialize a new slot in SoftHSM with a PIN with the following commands.

```
sudo mkdir -p /var/lib/softhsm/tokens
sudo chmod 777 /var/lib/softhsm/tokens
softhsm2-util --init-token --slot 0 --label "ForComposer" --so-pin 1234 --pin 98765432
```

You should see the following message indicating your success!
```
The token has been initialized.
```

If you are developing code or are just interested to run the HSM code against the SoftHSM that you just spent a lot of time getting going, then you can run the composer CLI integration tests to verify that the HSM library has been correctly built/installed.  To do this:

```
cd {CLONED_REPO_ROOT}/packages/composer-tests-integration
export INTEST=hlfv1
./scripts/run-integration-tests.sh
```
Once again, you should see no failures and you will be able to view the output of the tests that are tagged `@hsm`.

