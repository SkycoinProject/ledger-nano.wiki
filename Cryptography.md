## Keypair generation

## Generating address
The address is generated from the compressed public key. For the hashing, we are using SHA256 and RIPMD160, which are implemented in the Ledger SDK, as cx_ripemd160 and cx_sha256.

Firstly, we need to find RIPMD160(SHA256(SHA256(public key))), which will be the first 20 bytes of address. Next, there is a version byte and 4 bytes of checksum. To find checksum, we need to find SHA256, of the previous 20 bytes and take first 4.

After that, the address is transformed to base58.
## Signing transactions

Transaction has next form:

| *Length*  | *Type* | *Inner hash* | *Sigs num* | *Sigs per input* | *Input num* | *Input* | *Output num* |*Output* |
|-----------|--------|--------------|------------|------------------|-------------|---------|--------------|---------|
| 4 | 1 | 32 | 4 | 64 (signature) + 1 (key recovery) | 4 | 32 | 4 | 21 (address) + 8 (num of coins) + 8 (num of hours) |

Inner hash is SHA256 of the input and output