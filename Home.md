# Welcome to the Hyperledger Composer wiki!

This wiki is used to track useful information about Hyperledger Composer for the Community.
Check out the sidebar on the right for links to specific topics.

### IMPORTANT: MAY 20th 2019: Ensure your composer users certificates do not expire.  There is a potential to be locked out of the business network if all users certificates expire.  Important education documentation has been added  [here](https://github.com/hyperledger/composer/wiki/HandlingCertificateRenewal) on Handling Certificate Renewal

### IMPORTANT: Aug 31st 2018: a recent Community announcement (from IBM, a main contributor) concerning Hyperledger Composer has been posted [here](https://lists.hyperledger.org/g/composer/message/125). If you're interested in getting involved with maintaining/enhancing Hyperledger Composer, or contributing in general, please post on either:

**Rocketchat channel:** #composer https://chat.hyperledger.org/channel/composer or #composer-contributors https://chat.hyperledger.org/channel/composer-contributors

**Email:**  Tracy Kuhrt on tkuhrt@linuxfoundation.org  See the '['Next Community Call' ](https://github.com/hyperledger/composer/wiki/NextCommunityCall)' link for the next proposed Composer community call.

The current release info regarding Hyperledger Composer (and Fabric compatibility) is summarised below - more info on content, fixes etc can be found on the Release page [**here**](https://github.com/hyperledger/composer/releases):

<a name="composertable"></a>

| Release Stream | Current Version | Release Notes  | Github | Docs Site | Fabric Image Version
| :---------------------- | :----------------------- |:----------------------- |:-----------------|:----------------|:----------------
| v0.20.x | **0.20.8**  ('latest') | [**latest**](https://github.com/hyperledger/composer/releases/tag/v0.20.8)  | [**0.20.x branch**](https://github.com/hyperledger/composer) |[**here**](https://hyperledger.github.io/composer/latest/)  | Use this Composer version for your development projects, PoCs, pilots etc.Supports Fabric 1.2.x (note: use 1.2.1 as opposed to 1.2.0), Fabric 1.3 and 1.4 also supported (toleration support).
| v0.19.x | **0.19.20**            | [**v0.19**](https://github.com/hyperledger/composer/releases/tag/v0.19.20)  | [**0.19.x branch**](https://github.com/hyperledger/composer/tree/v0.19.x) |[**here**](https://hyperledger.github.io/composer/v0.19)  | for Fabric 1.1 support - use this Composer version for your development projects, PoCs, pilots based on older Fabric 1.1
| v0.16.x | **0.16.6**             | [**v0.16**](https://github.com/hyperledger/composer/releases/tag/v0.16.6)  | [**0.16.x branch**](https://github.com/hyperledger/composer/tree/v0.16.x) |[**here**](https://hyperledger.github.io/composer/v0.16) |  Fabric 1.0.5 - supported, for needs-must environments - but it is an older version


Running with old v0.17.x or 0.18.x of Composer? - please uninstall and install v0.20.x (latest, as above) with Fabric v1.2 GA docker images (ie ensure ALSO you remove older 1.1 RC1 or 1.1 'alpha' Fabric docker images first, that went with those environments). Always read the [**release notes**](https://github.com/hyperledger/composer/releases) carefully for specific instructions - specifically  -'old' business cards from your composer card wallet (under $HOME/.composer usually) - might need removing - and/or 'upgrading' (different connection info) to connect to a new Fabric version. 


