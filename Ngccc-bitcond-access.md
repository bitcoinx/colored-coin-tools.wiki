Use JSOn-RPC API, it is fairly straightforward: https://bitcoin.it/wiki/API_reference_(JSON-RPC)

Particularly we need to be able to fetch transactions, also blocks, mempool contents.

[ABE](https://en.bitcoin.it/wiki/ABE) is able to get whole blockchain from bitcoind, we can borrow code from it.

Armory connects to bitcoind using Bitcoin protocol to get mempool transactions, is it a good idea, or not necessary anymore?