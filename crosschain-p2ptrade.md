This document describes cross-chain p2ptrade. The target altchain must have special properties for efficient operation outlined below.

More high-level description can be found at: https://bitcointalk.org/index.php?topic=91843

Assuming the altchain has actual economic value to support it, it can serve as proxy for (relatively) efficient zero-trust p2p market between fe. BTC and LTC thanks to arbitrage.

Algorithm
=========

* In bitcoin, you create and sign the transaction as usual and compute its ```txid```. You send ```txid``` and transaction body **with input scripts/signature blanked** to counterparty.
* Altchain counterparty computes hash of the blanked body, call it ```blankhash```, and constructs transaction with special ```bitcointxid blankhash txid``` opcode. Broadcasts the transaction to altchain.
* Bitcoin party waits for altchain tx to confirm and verify its outputs are proper, at that point it releases the "uncensored" tx so altchain user receives the bitcoin funds and enables the altchain tx at the same time (this is the atomic point).
* Bitcoin party releases its tx only if it is sufficiently confident the altchain will not reorg its transactions, thus possibly double spend. This might imply *many* confirmations in altchain comes first.

opcodes and altchain special rules
==================================
* ```bitcointxid``` evaluates to true if txid (and blankhash is equal to tx body) are in bitcoin blockchain (altchain client must consult bitcoin for that) and it's outputs are spendable (ie verify it's standard tx).
* The transaction is constructed in such a way it is valid to be included in altchain ledger even if there is no matching ```txid/blankhash``` in bitcoin
* Its outputs are not spendable and inputs are free to be spent by another tx (i know, ugly!) until bitcoin txid confirmed "freezes" the tx (at which point it consumes inputs, and it's outputs become spendable).
* Optionally there could be bitcoin block# parameter at which point the freeze occurs (effectively dictating number of confirms on bitcoin side).
* It is legal for inputs to be mentioned multiple times, first (in blockheight order) transaction which gets "frozen" wins and other same-input consumers become invalid.
