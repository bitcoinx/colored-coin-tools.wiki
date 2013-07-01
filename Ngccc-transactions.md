This component needs to be able to parse transaction from data used by bitcoind getrawtransaction or from binary data. 

Transaction data needs to be represented in such a way that it would be easy to work with it.

It is rather tedious, but I think we can borrow code from existing clients.

For example, Armory [PyTx](https://github.com/etotheipi/BitcoinArmory/blob/4d1b24d053b7ba29bf435513822d05a453e40a30/armoryengine.py#L4113), see also PyTxIn, PyTxOut.

Other candindates:

 * Electrum has wallet and tx manipulation more-or-less self contained, [see here](https://github.com/spesmilo/electrum/blob/master/lib/bitcoin.py)
 * https://github.com/richardkiss/pycoin

TODO: find which one is the best

---

I [Plazmotech] checked out Electrum, and what they provided, I would say, is sub par for a Coloured Coin client. Firstly, the quantity of external libraries and files it requires are too big to do such a simple task. Take a look [here](https://github.com/Plazmotech/Coloured-Coin-Client-Test).

Now, I don't know much about Coloured Coins, however, I believe the format it outputs is NOT ideal for Coloured Coin Tracing. The reason is, Electrum does not output the transaction in standard JSON transaction notation, (showing the inputs and the outputs value), but only shows how many coins went to each output.

Again, I don't know much about Coloured Coins but I believe this will make a difficult environment to work with.

Now we need someone to check PyCoin, or develop a good algorithm and writing it themselves.