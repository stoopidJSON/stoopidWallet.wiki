<a name="BitcoinWallet"></a>

## BitcoinWallet
Our Bitcoin functionality.

**Kind**: global class

* [BitcoinWallet](#BitcoinWallet)
    * [new BitcoinWallet()](#new_BitcoinWallet_new)
    * [.getBalance(addr)](#BitcoinWallet+getBalance) ⇒ <code>Number</code>
    * [.createWallet(network, key)](#BitcoinWallet+createWallet) ⇒ <code>Object</code>
    * [.sendBitcoin(amount, toAddr, wallet)](#BitcoinWallet+sendBitcoin) ⇒ <code>Promise.&lt;Number&gt;</code>

<a name="new_BitcoinWallet_new"></a>

### new BitcoinWallet()
Sets up our BlockCypher API

<a name="BitcoinWallet+getBalance"></a>

### bitcoinWallet.getBalance(addr) ⇒ <code>Number</code>
Gets the balance of an address.

**Kind**: instance method of [<code>BitcoinWallet</code>](#BitcoinWallet)
**Returns**: <code>Number</code> - - The balance.

| Param | Type | Description |
| --- | --- | --- |
| addr | <code>String</code> | The address to lookup. |

<a name="BitcoinWallet+createWallet"></a>

### bitcoinWallet.createWallet(network, key) ⇒ <code>Object</code>
Creates or restores a wallet.

**Kind**: instance method of [<code>BitcoinWallet</code>](#BitcoinWallet)
**Returns**: <code>Object</code> - - The active wallet object.

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| network | <code>String</code> | <code>mainnet</code> | The network for the wallet. |
| key | <code>Number</code> | <code>0</code> | The private key for a wallet to restore. |

<a name="BitcoinWallet+sendBitcoin"></a>

### bitcoinWallet.sendBitcoin(amount, toAddr, wallet) ⇒ <code>Promise.&lt;Number&gt;</code>
Creates a transaction.

**Kind**: instance method of [<code>BitcoinWallet</code>](#BitcoinWallet)
**Returns**: <code>Promise.&lt;Number&gt;</code> - - The transaction hash.

| Param | Type | Description |
| --- | --- | --- |
| amount | <code>Number</code> | The amount to send. |
| toAddr | <code>String</code> | The address to send Bitcoin too. |
| wallet | <code>Object</code> | The full wallet object for the sending account. |