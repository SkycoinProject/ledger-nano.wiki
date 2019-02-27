# Skycoin ledger BOLOS app

## General overview

The application implements the APDU messages interface and UI to communicate with the Skycoin companion application. It covers the following functionalities:

* Retrieve a public key and display Skycoin address given a BIP44 path
* Retrieve a skycoin address (not implemented yet)
* Retrieve a signed public key (not implemented yet)
* Sign a basic Skycoin transaction given a BIP44 path (not implemented yet)
* Get application info(version)


**Note:**
[BIP32](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki) was replaced by [BIP44](https://github.com/bitcoin/bips/blob/master/bip-0044.mediawiki). One of the reasons for it was to register skycoin [here](https://github.com/satoshilabs/slips/blob/master/slip-0044.md).