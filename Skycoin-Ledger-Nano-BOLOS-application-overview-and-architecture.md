# How to create a skycoin module for Ledger

## The ledger environment

Ledger has two main products: ledger Blue and ledger Nano

ledger Blue is an advanced tablet that is out of the scope for what we wanna do here, so we are gonna put the focus on "ledger nano" for the rest of this document.

![Ledger blue](https://www.ledger.fr/wp-content/uploads/2016/11/b9178-1hikrifijojkpo4ikhpeowa.png)
![Ledger nano](https://cdn.shopify.com/s/files/1/2974/4858/products/nano-s-8_3x_grande_952f20b0-29bc-42b8-bcd5-1645ea2c4f18_767x.png?v=1532074689)

The document [Ledger Blue development environment](https://github.com/LedgerHQ/blue-devenv/) explains how to install the SDK to develop applications for [ledger nano](https://github.com/ledgerhq/nanos-secure-sdk) or [ledger blue](https://github.com/ledgerhq/blue-secure-sdk).

Ledger devices integrate an operating system they call "[BOLOS](https://ledger.readthedocs.io/en/latest/bolos/overview.html)". 
The ledger [hardware architecture](https://ledger.readthedocs.io/en/latest/bolos/hardware_architecture.html) is comprised of two microcontrollers: a ST31 "Secure Element" in charge of managing the memory of the device and the STM32 MCU in charge of the interface with the outside world.

> BOLOS is split between two hardware chips, one being secure (the ST31 Secure Element), and the other having JTAG enabled and acting as a proxy (the STM32 MCU)

![Hardware architechture](https://ledger.readthedocs.io/en/latest/_images/bolos_architecture.png)

The ST31 Secure Element and the BOLOS Kernel are in charge of making sure the device memory is safe. Meaning it is impossible to make any I/O operation on the device memory without going through the BOLOS Kernel API.


## Create ledger applications

BOLOS operating system allows loading "user applications".

To develop a compatible application the [documentation](https://github.com/LedgerHQ/blue-devenv/) recommends the following:
* an application compiled using BOLOS_ENV comprised of [LLMV clang compiler](https://llvm.org/) and a gcc cross compiler for the proper ARM target
* The application should link to the [ledger nano BOLOS_SDK](https://github.com/ledgerhq/nanos-secure-sdk)

It is then possible to build an application and load it on the device. There are [code examples](https://github.com/LedgerHQ/ledger-sample-apps) on [ledger's github account](https://github.com/LedgerHQ).

A quick overview on the code shows that any [simple hello world](https://github.com/LedgerHQ/ledger-sample-apps/tree/master/blue-app-helloworld) is full of BOLOS calls. Which means it is necessary to master the BOLOS environment before considering developing a Ledger application.

## BOLOS operating system

Still editing this section...

Questions left to answer:
* what are the possibilities the BOLOS environment offers 
* what are the features we need to implement a skycoin application (seed management, skycoin signature algorithm etc...)