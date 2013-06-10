Algorithm
=========

* In bitcoin, you create and sign the transaction as usual and compute its ```txid```. You send ```txid``` and transaction body **with input scripts/signature blanked** to counterparty.
* Altchain counterparty computes hash of the blanked body, call it ```blankhash```, and constructs transaction with special ```bitcointxid blankhash txid``` opcode. Broadcasts the transaction to altchain.
* Bitcoin party waits for altchain tx to confirm, at that point it releases the "uncensored" tx so altchain user receives the bitcoin funds.

Bitcointxid opcode rules
========================
* ```bitcointxid``` evaluates to true if txid (and blankhash is equal to tx body) are in bitcoin blockchain (altchain client must consult bitcoin for that).
* The transaction is constructed in such a way it is valid to be included in altchain ledger even if there is no matching ```txid/blankhash``` in bitcoin, however it's outputs are not spendable and inputs are free to be spent by another tx until bitcoin txid confirmed "freezes" the tx (at which point it consumes inputs, and it's outputs become spendable). Optionally there could be bitcoin block# parameter at which point the freeze occur (effectively dictating number of confirms).
* txs with inputs matching txid first (lower block height) will always win, which prevents doublespend scenario
