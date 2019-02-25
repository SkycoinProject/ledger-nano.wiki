# Skycoin ledger BOLOS app

## General overview

The application implements the APDU messages interface and UI to communicate with the Skycoin companion application. It covers the following functionalities:

* Retrieve a public key and display Skycoin address given a *BIP32 path
* Retrieve a signed public key (not implemented yet)
* Sign a basic Skycoin transaction given a *BIP32 path (not implemented yet)
* Get application info


**Note:**
[BIP32](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki) will be replaced by [BIP44](https://github.com/bitcoin/bips/blob/master/bip-0044.mediawiki) in next few days. One of the reasons is to register skycoin [here](https://github.com/satoshilabs/slips/blob/master/slip-0044.md).