<a name="EthereumWallet"></a>

## EthereumWallet
**Kind**: global class
**Todo**

- [ ] Offer other network connections and host our own master node.


* [EthereumWallet](#EthereumWallet)
    * [new EthereumWallet()](#new_EthereumWallet_new)
    * [.changeNetwork(network)](#EthereumWallet+changeNetwork)
    * [.createWallet()](#EthereumWallet+createWallet) ⇒ <code>Object</code>
    * [.importWallet(privateKey)](#EthereumWallet+importWallet) ⇒ <code>Object</code>
    * [.getTransactionCount(addr)](#EthereumWallet+getTransactionCount) ⇒ <code>Number</code>
    * [.getBalance(addr)](#EthereumWallet+getBalance) ⇒ <code>Promise.&lt;Number&gt;</code>
    * [.createTransaction(toAddr, val, wallet)](#EthereumWallet+createTransaction) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.sendTransaction(data)](#EthereumWallet+sendTransaction) ⇒ <code>String</code>

<a name="new_EthereumWallet_new"></a>

### new EthereumWallet()
Sets our web3 connection to ganache

<a name="EthereumWallet+changeNetwork"></a>

### ethereumWallet.changeNetwork(network)
Sets the active web3 connection

**Kind**: instance method of [<code>EthereumWallet</code>](#EthereumWallet)

| Param | Type | Description |
| --- | --- | --- |
| network | <code>String</code> | The type of connection. |

<a name="EthereumWallet+createWallet"></a>

### ethereumWallet.createWallet() ⇒ <code>Object</code>
Sets the active crypto for use.

**Kind**: instance method of [<code>EthereumWallet</code>](#EthereumWallet)
**Returns**: <code>Object</code> - - The full wallet object.
<a name="EthereumWallet+importWallet"></a>

### ethereumWallet.importWallet(privateKey) ⇒ <code>Object</code>
Imports an existing wallet from the private key.

**Kind**: instance method of [<code>EthereumWallet</code>](#EthereumWallet)
**Returns**: <code>Object</code> - - The full wallet object.

| Param | Type | Description |
| --- | --- | --- |
| privateKey | <code>String</code> | The private key we're restoring. |

<a name="EthereumWallet+getTransactionCount"></a>

### ethereumWallet.getTransactionCount(addr) ⇒ <code>Number</code>
Gets the number of transactions based on address.

**Kind**: instance method of [<code>EthereumWallet</code>](#EthereumWallet)
**Returns**: <code>Number</code> - - The number of transactions.

| Param | Type | Description |
| --- | --- | --- |
| addr | <code>String</code> | The address to query. |

<a name="EthereumWallet+getBalance"></a>

### ethereumWallet.getBalance(addr) ⇒ <code>Promise.&lt;Number&gt;</code>
Gets the balance of an address.

**Kind**: instance method of [<code>EthereumWallet</code>](#EthereumWallet)
**Returns**: <code>Promise.&lt;Number&gt;</code> - - The address balance.

| Param | Type | Description |
| --- | --- | --- |
| addr | <code>String</code> | The address to query. |

<a name="EthereumWallet+createTransaction"></a>

### ethereumWallet.createTransaction(toAddr, val, wallet) ⇒ <code>Promise.&lt;Object&gt;</code>
Creates and signs a new transaction.

**Kind**: instance method of [<code>EthereumWallet</code>](#EthereumWallet)
**Returns**: <code>Promise.&lt;Object&gt;</code> - - Confirmation of the set crypto type.

| Param | Type | Description |
| --- | --- | --- |
| toAddr | <code>String</code> | The recipient address |
| val | <code>Number</code> | The amount of ETH. |
| wallet | <code>Object</code> | The full wallet object. |

<a name="EthereumWallet+sendTransaction"></a>

### ethereumWallet.sendTransaction(data) ⇒ <code>String</code>
Broadcasts a previously signed transaction to the blockchain.

**Kind**: instance method of [<code>EthereumWallet</code>](#EthereumWallet)
**Returns**: <code>String</code> - - The transaction hash returned from the blockchain.

| Param | Type | Description |
| --- | --- | --- |
| data | <code>String</code> | The raw transaction data hash. |