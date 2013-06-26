This component needs to be able to parse transaction from data used by bitcoind getrawtransaction or from binary data. 

Transaction data needs to be represented in such a way that it would be easy to work with it.

It is rather tedious, but I think we can borrow code from existing clients.

For example, Armory [PyTx](https://github.com/etotheipi/BitcoinArmory/blob/4d1b24d053b7ba29bf435513822d05a453e40a30/armoryengine.py#L4113), see also PyTxIn, PyTxOut.

Other candindates:

 * Electrum has wallet and tx manipulation more-or-less self contained, [see here](https://github.com/spesmilo/electrum/blob/master/lib/bitcoin.py)
 * https://github.com/richardkiss/pycoin

TODO: find which one is the best