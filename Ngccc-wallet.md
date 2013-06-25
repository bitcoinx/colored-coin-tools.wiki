Wallet is responsible for keeping private keys, transaction outputs which correspond to them, also creating and signing transactions.

It is a relatively large piece of code, but we can borrow parts from:

 * [Armory](https://github.com/etotheipi/BitcoinArmory/blob/4d1b24d053b7ba29bf435513822d05a453e40a30/armoryengine.py#L2234)
 * Electrum (???)
 * https://github.com/richardkiss/pycoin supports BIP0032 deterministic wallets
 * other (???)

TODO: decide the best