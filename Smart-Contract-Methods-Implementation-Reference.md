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


# **DepositContract.sol**


# **withAccessManager.sol**


# **ERC20Token.sol**


# **CurrencyToken.sol**


# **Populous.sol**

