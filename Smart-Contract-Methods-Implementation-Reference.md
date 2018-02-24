Welcome to the eth-connect smart contracts wiki!

This wiki includes reference to smart contract method implementations within the library and their example Ethereum blockchain output when the methods interacted with.

**Note**:


##### Bytes

All smart contract function arguments that have type `bytes` - `bytes1-32` should be converted to `hex` before calling function.

##### Smart contract method types

1.	Call/View – these functions are used to view data and do not change blockchain state.

2.	Send – these functions send transactions to the blockchain, alter its state and return transaction log and potential events from blockchain.

3. Gas costs - send functions require gas to call the function on the smart contract. e.g., 
```js 
.send({
            from: from,
            gas: 3000000,
        })
```

4. Numbers as String - some smart contract functions return type uint which is received in js as a String - '140' format. E.g., 
'140'
Using the `Number.parseInt` function on the output above returns 140.

5. hexString - some smart contract functions return type bytes32 - For example, `getCurrencySymbol` returns the bytes32 currency symbol, e.g., GBP as hexString. The web3 functions:  
```js 
web3.utils.toAscii(hexString)
``` 
 ```js 
web3.utils.toUtf8(hexString) 
``` 
can be used to convert this to a readable String. E.g., 
```js 
web3.utils.toUtf8("0x4d61726b65745061792e696f206973206465706c6f79696e6720536d61727420")
``` 
converts to "MarketPay.io is deploying Smart "



##### Table of Contents  



* [AccessManager.sol](#accessmanagersol)
  * [AccessManager()](#accessmanager)
  * [changeServer()](#changeserver)
  * [changeGuardian()](#changeguardian)
  * [changePopulous()](#changepopulous)
  * [isServer()](#isserver)
  * [isGuardian()](#isguardian)
  * [isPopulous()](#ispopulous)

* [CurrencyToken.sol](#currencytokensol)
  * [CurrencyToken()](#currencytoken)
  * [mintTokens()](#minttokens)
  * [destroyTokens()](#destroytokens)
  * [destroyTokensFrom()](#destroytokensfrom)

* [DepositContract.sol](#depositcontractsol)
  * [depositContract()](#depositcontract)
  * [transfer()](#transfer)
  * [balanceOf()](#balanceof)

* [ERC20Token.sol](#erc20tokensol)
    * [transfer()](#transfer)
    * [transferFrom()](#transferfrom)
    * [approve()](#approve)
    * [balanceOf()](#balanceof)
    * [allowance()](#allowance)

* [Populous.sol](#populoussol)
  * [Populous()](#populous)
  * [insertBlock()](#insertblock)
  * [insertSource()](#insertsource)
  * [createAddress()](#createaddress)
  * [createCurrency()](#createcurrency)
  * [withdrawPPT()](#withdrawppt)
  * [importPokens()](#importpokens)
  * [withdrawPoken()](#withdrawpoken)
  * [getCurrency()](#getcurrency)
  * [getCurrencySymbol()](#getcurrencysymbol)
  * [getDepositAddress()](#getdepositaddress)
  * [getRecord()](#getrecord)
  * [getRecordDocumentIndexes()](#getrecorddocumentindexes)

* [PopulousToken.sol](#populoustokensol)
  * [PopulousToken()](#populoustoken)
  * [faucet()](#faucet)

* [withAccessManager.sol](#withaccessmanagersol)
  * [withAccessManager()](#withaccessmanager)
  * [updateAccessManager()](#updateaccessmanager)





# **AccessManager.sol**


### **AccessManager**

```js
AccessManager: (connect, contract, from, _server, _guardian)
```
 
This method is a constructor, called when deploying the `AccessManager.sol` smart contract and sets the `server` and `guardian` addresses when the contract is deployed.

**Accessibility**

Public


**Type**

Send


**Conditions**

none

**Parameters**


1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a crowdSale.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. address _server - The address to set as the server
5. address _guardian - The address to set as the guardian.


**Returns**

none

**Example Blockchain Output**

***




### **changeServer**

```js 
changeServer: (connect, contract, from, _server)
```
 
This method is called when we want to modify the `server` address that is set by the constructor.

**Accessibility**

Public

**Type**

Send

**Conditions**

none

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a crowdSale.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. address _server – The new address to set as the server.

**Returns**

none

**Example Blockchain Output**


***


### **changeGuardian**

```js
changeGuardian: (connect, contract, from, _guardian)
```
 
This method is called when we want to modify the `guardian` address that is set by the constructor.

**Accessibility**

Public

**Type**

Send

**Conditions**

none

**Type**

Send

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a crowdSale.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4.	address _guardian – The new address to set as the guardian.

**Returns**

none

**Example Blockchain Output**



***

### **changePopulous**

```js
changePopulous: (connect, contract, from, _populous) 
```

This method is called when we want to modify the populous contract address.

**Accessibility**

Public

**Type**

Send

**Conditions**

from address must be the same as _guardian address. 

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a crowdSale.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4.	address _populous – The address to set as populous.

**Returns**

none

**Example Blockchain Output**

***




### **isServer**

```js
isServer: (connect, contract, from, sender) 
```

This is a constant method called when we want to check if an address is the `_server` address set by the constructor when deploying the contract.

**Accessibility**

Public


**Type**

Call/View


**Conditions**

none

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a crowdSale.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4.	address sender – The address to check.

**Returns**

Boolean – true/false


**Example Blockchain Output**

***


### **isGuardian**

```js
isGuardian: (connect, contract, from, sender)
```

This is a constant method called when we want to check if an address is the `_guardian` address set by the constructor when deploying the contract.

**Accessibility**

Public

**Type**

Call/View


**Conditions**

none

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a crowdSale.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4.	address sender – The address to check.

**Returns**

Boolean – true/false


**Example Blockchain Output**

***



### **isPopulous**

```js
isPopulous: (connect, contract, from, sender)
```

This is a constant method called when we want to check if an address is the populous address set by the `changePopulous()` function.

**Accessibility**

Public


**Type**

Call/View


**Conditions**

none

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a crowdSale.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4.	address sender – The address to check.

**Returns**

Boolean – true/false


**Example Blockchain Output**


***




# **DepositContract.sol**


### **DepositContract**

```js
DepositContract: (connect, contract, from, _clientId)
```

This method is a constructor, called when deploying the DepositContract.sol smart contract and sets the `clientId` and `manager` variable to msg.sender.

**Accessibility**

Public


**Type**

Send

**Conditions**

none

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a crowdSale.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. bytes32 _clientId - The client id for which a deposit contract is created.

**Returns**

none

**Example**

***





### **transfer**

```js
transfer: (connect, contract, from, populousTokenContract, _to, _value)
```

This method transfers an amount or '_value' of Populous tokens from the deposit contract instance to a '_to' address/wallet.

**Accessibility**

Public


**Type**

Send

**Conditions**

none

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a crowdSale.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. address populousTokenContract - The address of the ERC20 token contract for PPT which implements the transfer method.
5. uint256 _value - The amount of tokens to transfer.

**Returns**

1. Boolean success - boolean true or false indicating whether the transfer was successful or not.

**Example**

***


### **balanceOf**

```js
balanceOf: (connect, contract, from, populousTokenContract)
```

This method returns the Populous token balance of the current deposit contract instance using the ERC20 `balanceOf()` method.

**Accessibility**

Public

**Type**

Call/View

**Conditions**

none

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a crowdSale.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. address populousTokenContract - The address of the Populous token contract.

**Returns**

1. uint balance - An unsigned integer representing the returned token balance.

**Example**

***



# **withAccessManager.sol**


### **withAccessManager**

```js
withAccessManager: (connect, contract, from, _accessManager)
```

Sets the `AccessManager` contract address while deploying this contract`.

**Accessibility**

Public


**Type**

Send

**Conditions**

none

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a crowdSale.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. address _accessManager - The set address of accessManager contract.

**Returns**

none

**Example**

***




### **updateAccessManager**

```js
updateAccessManager: (connect, contract, from, _accessManager)
```

Updates the AccessManager contract address if msg.sender is `guardian`.

**Accessibility**

Public


**Type**

Send

**Conditions**

1. from address should be guardian

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a crowdSale.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. address _accessManager - The set address of accessManager contract.

**Returns**

none

**Example**

***




# **ERC20Token.sol**


### **transfer**

```js
transfer: (connect, contract, from, _to, _value)
```

Transfers tokens to a specified address from the message sender. 


**Accessibility**

Public

**Type**

Send

**Conditions**

Balance of the from address of msg.sender must be equal or greater than `_value` the amount to transfer.


**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a crowdSale.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. address _to - The address to send the tokens to.
5. uint _value - The amount of tokens to transfer.

**Returns**

1. bool - A boolean value True/False to indicate a successful transfer

**Example**

***



### **transferFrom**

```js
transferFrom: (connect, contract, from, _from, _to, _value)
```

Transfers tokens to an address on behalf of the owner of the tokens _from address.

**Accessibility**

Public


**Type**

Send

**Conditions**

none

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a crowdSale.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. address _from - The address to debit.
5. address _to - The address to credit.
6. uint256 _value - The amount to send.


**Returns**

1. bool - A boolean value True/False to indicate whether the transaction was successful or not.

**Example**

***



### **approve**

```js
approve: (connect, contract, from, _spender, _value)
```

Allows token owner with `from` address to approve another address `_spender` to spend an amount `_value` of their tokens on their behalf.

**Accessibility**

Public


**Type**

Send


**Conditions**

none

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a crowdSale.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. address _spender - The allowed address.
5. uint256 _value -  The allowed amount.

**Returns**

1. bool - A boolean value True/False to indicate whether the transaction was successful or not.

**Example**

***



### **balanceOf**

```js
balanceOf: (connect, contract, from, _owner)
```

Checks and returns the balance of an address `_owner` without changing the state of the blockchain.

**Accessibility**

Public


**Type**

Call/View

**Conditions**

none

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a crowdSale.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. address _owner - The address to check.

**Returns**

1. uint256 - An unsigned integer representing the token balance of the address.

**Example**

***



### **allowance**

```js
allowance: (connect, contract, from, _owner, _spender)
```

Checks for the balance of the tokens which a token `_owner` has approved another blockchain wallet owner `_spender` to spend.

**Accessibility**

Public

**Type**

Call/View

**Conditions**

none

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a crowdSale.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. address _owner - The address of the token owner.
5. address  _spender - The address of the allowed spender.

**Returns**

1. uint256 - An unsigned integer representing the remaining approved tokens.

**Example**

***


# **CurrencyToken.sol**


### **destroyTokens**

```js
destroyTokens: (connect, contract, from, currency, amount)
```

 Destroys a specified amount of tokens. The method uses a modifier from withAccessManager contract to only permit token guardian to use it.

**Accessibility**

Public

**Type**

Send

**Conditions**

msg.sender should be the same with the address of guardian.


**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a Populous.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. bytes32 currency - The related currency to destroy.
5. uint amount - The amount of tokens to destroy.

**Returns**

1. bool - A boolean value to indicate(True/False) whether the transaction is successful or not.

**Example Blockchain Output**

```js

 ```

Example output log with event arguments:


```js

```
***





### **destroyTokensFrom**

```js
destroyTokensFrom: (connect, contract, from, currency, amount)
```

 Destroys a specified amount of tokens. The method uses a modifier from withAccessManager contract to only permit token guardian to use it.

**Accessibility**

Public

**Type**

Send

**Conditions**

msg.sender should be the same with the address of guardian.


**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a Populous.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. bytes32 currency - The related currency to destroy.
5. uint amount - The amount of tokens to destroy.

**Returns**

1. bool - A boolean value to indicate(True/False) whether the transaction is successful or not.

**Example Blockchain Output**

```js

 ```

Example output log with event arguments:


```js

```
***





### **mintTokens**

```js
mintTokens: (connect, contract, from, currency, amount)
```

Mints/Generates a specified amount of tokens. The method calls '_mintTokens' and uses a modifier from withAccessManager contract to only permit populous to use it.

**Accessibility**

Public

**Type**

Send

**Conditions**

msg.sender or from address should be the same with the address of guardian.


**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a Populous.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. bytes32 currency - The related currency to mint.
5. uint amount - The amount of tokens to create.

**Returns**

1. bool - A boolean value to indicate(True/False) whether the transaction is successful or not.

**Example Blockchain Output**

```js

 ```

Example output log with event arguments:


```js

```

***




# **Populous.sol**


### **getCurrency**

```js
getCurrency: (connect, contract, from, currency)
```

Gets a currency address for a created currency.

**Accessibility**

Public

**Type**

Call/View

**Conditions**

none

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a Populous.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. bytes32 currency - The currency for transaction.

**Returns**

1. address - The currency address.

**Example Blockchain Output**

```js
0x92198c325936ba7ec7d502144311e9212f83ada3
 ```

***




### **getCurrencySymbol**

```js
getCurrencySymbol: (connect, contract, from, currency)
```

Gets the currency symbol of a currency.

**Accessibility**

Public

**Type**

Call/View

**Conditions**

none

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a Populous.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. address currency - The address of currency.

**Returns**

1. bytes32 - The currency sybmol, e.g., GBP.

**Example Blockchain Output**

```js
0x524e440000000000000000000000000000000000000000000000000000000000
 ```

This is a hex string which can be converted using web3 functions. E.g., 
 ```js
web3.utils.toAscii("0x4d61726b65745061792e696f206973206465706c6f79696e6720536d61727420") 
```
"MarketPay.io is deploying Smart "
 
***



### **createAddress**

```js
createAddress: (connect, contract, from, clientId)
```

This method creates a new deposit contract linked to a client ID. This function triggers an event when deposit contract is created


**Accessibility**

Public

**Type**

Send

**Conditions**

msg.sender or `from` address should be the same with the address of server.


**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a Populous.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. bytes32 clientId - A client id linked to the deposit contract

**Returns**

none

**Example Blockchain Output**

```js


 ```

 Example output log with event arguments:

 ```js

 ```

***




### **withdrawPPT**

```js
withdrawPPT: (connect, contract, from, pptAddress, accountId, depositContract, to, amount)
```

Allows a token owner to withdraw from their wallet to another address.

**Accessibility**

Public

**Type**

Send

**Conditions**

msg.sender should be the same with the address of server.

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a Populous.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. address pptAddress - The address of the Populous token contract 
5. bytes32 accountId - The account Id of the client
6. address depositContract - The address of the client's deposit contract 
7. address to - The wallet to send PPT to
8. uint amount - The amount to withdraw

**Returns**

none

**Example Blockchain Output**

```js

 ```


Example output log with event arguments:

```js


```
***



### **createCurrency**

```js
createCurrency: (connect, contract, from, _tokenName, _decimalUnits, _tokenSymbol)
```

This method is called when we want to create a new token/currency in ledger.

**Accessibility**

Public

**Type**

Send

**Conditions**

msg.sender should be the same with the address of guardian.

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a Populous.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4.	bytes32 _tokenName - The name of the new currency.
5.	uint8 _decimalUnits - The number of decimals the currency has.
6.	bytes32 _tokenSymbol - The currency symbol, e.g, GBP.


**Returns**

none

**Example Blockchain Output**

```js

```


Example output log with event arguments:

```js

```
***






### **insertBlock**

```js
insertBlock: (connect, contract, from, _crowdsaleId, _invoiceId, _ipfsHash, _awsHash, _dataType)
```

Creates a new document record for a crowdsale.

**Accessibility**

Public


**Type**

Send


**Conditions**

msg.sender or `from` address should be the same with the address of `server`.

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a crowdSale.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. bytes32 _crowdsaleId - The id of the crowdsale
5. bytes32 _invoiceId - The invoice id
6. bytes _ipfsHash - The 46 length hash for a crowdsale documentation stored on ipfs
7. bytes _awsHash - The aws hash of a crowdsale documentation stored on aws
8. bytes32 _dataType - The data type of the crowdsale documentation

**Returns**

none

**Example**

***






### **insertSource**

```js
insertSource: (connect, contract, from, _crowdsaleId, _dataHash, _dataSource, _dataType)
```

Creates a new document record for a crowdsale.

**Accessibility**

Public


**Type**

Call/View
**Conditions**

There should be an existing crowdsale record or block inserted using the `insertBlock()` function.

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a crowdSale.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. bytes32 _crowdsaleId - The id of the crowdsale
5. bytes _dataHash - The hash for a crowdsale documentation
6. bytes _dataSource - The data source
7. bytes32 _dataType - The data type of the crowdsale documentation

**Returns**

none

**Example**

***




### **importPokens**

```js
importPokens: (connect, contract, from, currency, from, accountId)
```

Allows a poken owner to import the pokens. This will destroy the pokens from their wallet using the `destroyFrom()` method.

**Accessibility**

Public

**Conditions**

1. msg.sender or `from` address should be the same with the address of server.
2. The currency must exist.
3. The balance of the address from should be greater than zero.

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a crowdSale.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. bytes32 currency - The currency symbol
5. address from - The address to import and destroy the pokens from.
6. bytes32 accountId - The client's Id

**Returns**

none

**Example**

***






### **withdrawPoken**

```js
withdrawPoken: (connect, contract, from, accountId, to, amount, currency)
```

Mints and transfers an amount of pokens to the wallet - address `to`.

**Accessibility**

Public

**Conditions**

1. msg.sender or `from` address should be the same with the address of `server`.
2. The currency must exist.

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a crowdSale.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. bytes32 currency - The currency symbol
5. address to - The address to transfer the pokens to.
6. bytes32 accountId - The client's Id
7. uint amount - The amount of pokens to mint and transfer to address to.

**Returns**

none

**Example**

***




### **getDepositAddress**

```js
getDepositAddress: (connect, contract, from, clientId)
```

Gets the deposit address linked to a given client ID.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a crowdSale.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. bytes32 clientId - The client id for which a deposit contract is created.

**Returns**

1. address - The deposit address.

**Example**

***


e. string conversion_rate - The conversion rate

**Returns**

None

**Example**

***





### **getRecord**

```js
getRecord: (connect, contract, from, _crowdsaleId, documentIndex)
```

Gets an inserted crowdsale record/block at a particular index. 


**Accessibility**

Public

**Conditions**

none

**Parameters**


1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a crowdSale.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. bytes32 _crowdsaleId - The crowdsale Id
5. uint documentIndex - The index of the documentation in a crowdsale block.


**Returns**

1. bytes32 invoiceId - The invoice Id for the crowdsale.
2. bytes32 dataHash - The hash of the crowdsale documentation
3. bytes32 dataSource - The source of the crowdsale documentation
4. bytes32 dataType - The data type for the crowdsale documentation


**Example**

***




### **getRecordDocumentIndexes**

```js
getRecordDocumentIndexes: (connect, contract, from, _crowdsaleId)
```

Gets the total number of inserted crowdsale record/blocks for a particular crowdsale Id. 


**Accessibility**

Public

**Conditions**

none

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a crowdSale.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. bytes32 _crowdsaleId - The crowdsale Id


**Returns**

1. uint length - The number of crowdsale records for a crowdsale Id.


**Example**

***



