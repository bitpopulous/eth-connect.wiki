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

* [CrowdSale.sol](#crowdsalesol)
  * [checkNoBids()](#checknobids)
  * [checkDeadline()](#checkdeadline)
  * [borrowerChooseWinner()](#borrowerchoosewinner)
  * [getStatus()](#getstatus)
  * [getGroupsCount()](#getgroupscount)
  * [getGroup()](#getgroup)
  * [getPaidAmount()](#getpaidamount)
  * [getWinnerGroupIndex()](#getwinnergroupindex)
  * [getDeadlineReached()](#getdeadlinereached)
  * [getClosedNoBids()](#getclosednobids)
  * [closeCrowdsale()](#closecrowdsale)


* [Populous.sol](#populoussol)
  * [setCM()](#setcm)
  * [setDCM()](#setdcm)
  * [createCurrency()](#createcurrency)
  * [withdraw()](#withdraw)
  * [mintTokens()](#minttokens-1)
  * [destroyTokens()](#destroytokens)
  * [transfer()](#transfer)
  * [getLedgerEntry()](#getledgerentry)
  * [getCurrency()](#getcurrency)
  * [getCurrencySymbol()](#getcurrencysymbol)
  * [createCrowdsale()](#createcrowdsale)
  * [bid()](#bid)
  * [initialBid()](#initialbid)
  * [fundBeneficiary()](#fundbeneficiary)
  * [refundLosingGroups()](#refundlosinggroups)
  * [refundLosingGroupBidder()](#refundlosinggroupbidder)
  * [invoicePaymentReceived()](#invoicepaymentreceived)
  * [fundWinnerGroup()](#fundwinnergroup)
  * [fundWinnerGroupBidder()](#fundwinnergroupbidder)
  * [createDepositContract()](#createdepositcontract)
  * [deposit()](#deposit)
  * [releaseDeposit()](#releasedeposit)

* [CurrencyToken.sol](#currencytokensol)
  * [transferToContract()](#transfertocontract)
  * [balanceOf()](#balanceof)

* [DepositContractsManager.sol](#depositcontractsmanagersol)
  * [getDepositAddress()](#getdepositaddress)
  * [getActiveDepositList()](#getactivedepositlist)
  * [getActiveDeposit()](#getactivedeposit)


# **CurrencyToken.sol**


### **balanceOf**

```js
balanceOf: (connect, contract, from, _owner)
```

Checks the balance of an address without changing the state of the blockchain.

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
4. address _owner - The address to check.

**Returns**

1. uint256 - An unsigned integer representing the token balance of the address.

**Example Blockchain Output**

```js
BigNumber { s: 1, e: 0, c: [ 8 ] }
 ```


***


### **transferToContract**

```js
transferToContract: (connect, contract, from, _to, _value, _data)
```

The transferToContract function is called when transaction target is a contract.

**Accessibility**

Public

**Type**

Send

**Conditions**

The balance of sender must be > 0 and <= amount to transfer

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a Populous.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. address _to - The address to send the tokens to.
5. uint _value - The amount of tokens to transfer.
6. bytes _data - The payload/data that can accompany a transaction.

**Returns**

1. bool - A boolean value True/False to indicate a successful transfer

**Example Blockchain Output**

```js
{ tx: '0xf1a6fd5d3b5f2bf5367a5ca161b57184b4c7f983e4a60e77d7286fa97f9b621b',
  receipt:
   { transactionHash: '0xf1a6fd5d3b5f2bf5367a5ca161b57184b4c7f983e4a60e77d7286fa97f9b621b',
     transactionIndex: 0,
     blockHash: '0x54e1f9ac3cd48758853c2bb7f4f96f46ae610dfca56a1009982b03cb9e617ef6',
     blockNumber: 99,
     gasUsed: 44892,
     cumulativeGasUsed: 44892,
     contractAddress: null,
     logs: [ [Object], [Object], [Object] ],
     status: 1 },
  logs:
   [ { logIndex: 1,
       transactionIndex: 0,
       transactionHash: '0xf1a6fd5d3b5f2bf5367a5ca161b57184b4c7f983e4a60e77d7286fa97f9b621b',
       blockHash: '0x54e1f9ac3cd48758853c2bb7f4f96f46ae610dfca56a1009982b03cb9e617ef6',
       blockNumber: 99,
       address: '0x846fb89a01885ef18d8c197263a1eac78c039d8a',
       type: 'mined',
       event: 'Transfer',
       args: [Object] },
     { logIndex: 2,
       transactionIndex: 0,
       transactionHash: '0xf1a6fd5d3b5f2bf5367a5ca161b57184b4c7f983e4a60e77d7286fa97f9b621b',
       blockHash: '0x54e1f9ac3cd48758853c2bb7f4f96f46ae610dfca56a1009982b03cb9e617ef6',
       blockNumber: 99,
       address: '0x846fb89a01885ef18d8c197263a1eac78c039d8a',
       type: 'mined',
       event: 'ContractTransfer',
       args: [Object] } ] }
 ```

 Example output log with event arguments:

 ```js
{ logIndex: 1,
  transactionIndex: 0,
  transactionHash: '0xf1a6fd5d3b5f2bf5367a5ca161b57184b4c7f983e4a60e77d7286fa97f9b621b',
  blockHash: '0x54e1f9ac3cd48758853c2bb7f4f96f46ae610dfca56a1009982b03cb9e617ef6',
  blockNumber: 99,
  address: '0x846fb89a01885ef18d8c197263a1eac78c039d8a',
  type: 'mined',
  event: 'Transfer',
  args:
   { _from: '0xe67ee8ac17f7bc6039f14af87024e07860971919',
     _to: '0x8193082544141f74280174cb4b7e9fae8ba05f84',
     _value: BigNumber { s: 1, e: 0, c: [Array] } } }
 ```

***



# **Crowdsale.sol**


### **checkNoBids**

```js
checkNoBids: (connect, contract, from)
```

This method is called when we want to check if crowdsale deadline has reached and if there were any bids. If deadline reached change state to closed with reason being deadline reached and no bids.

**Accessibility**

Public

**Type**

Send

**Conditions**

Crowdsale deadline reached and no bids.

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a crowdSale.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.

**Returns**

1. bool – A boolean value true/false if deadline reached and no bids

**Example Blockchain Output**

none

***



### **closeCrowdsale**

```js
closeCrowdsale: (connect, contract, from)
```

This method closes an open crowdsale.

**Accessibility**

Public

**Type**

Send

**Conditions**

msg.sender should be the same with the address of server


**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a Populous.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.

**Returns**

1. bool - A boolean value to indicate(True/False) whether the transaction is successful or not

**Example Blockchain Output**

```js
{ tx: '0x0e155c4ca822d6adcba324e63fad34790664dd6a58d1c5f7a095bac6b5ffe275',
  receipt:
   { transactionHash: '0x0e155c4ca822d6adcba324e63fad34790664dd6a58d1c5f7a095bac6b5ffe275',
     transactionIndex: 0,
     blockHash: '0x497a26b1d875dd431fb00a67b706d51f3f3ec6fa108f17b1740fcf393843df0d',
     blockNumber: 952,
     gasUsed: 37684,
     cumulativeGasUsed: 37684,
     contractAddress: null,
     logs: [ [Object] ],
     status: 1 },
  logs: [] }
```
Status can be verified as closed by calling the public variable status in `crowdsale.sol` contract (e.g., `Crowdsale.at(crowdsale).status.call()`) which returns a closed state out of 6 states (Pending, Open, Closed, WaitingForInvoicePayment, PaymentReceived, Completed - from 0 to 5):
'2'

***



### **getClosedNoBids**

```js
getClosedNoBids: (connect, contract, from)
```

This method is called when we want to check the boolean value set after calling `checkNoBids`.

**Accessibility**

Public

**Type**

Call/View

**Conditions**

Crowdsale deadline reached with no bids.

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a crowdSale.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.


**Returns**

1. bool - A boolean value indicating true/false.

**Example Blockchain Output**

false
***



### **checkDeadline**

```js
checkDeadline: (connect, contract, from)
```

This method is called when we want to check if a crowdsale has reached its deadline. Default deadline is 24 hours from contract deplyment.

**Accessibility**

Public

**Type**

Send

**Conditions**

Crowdsale deadline reached.

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a crowdSale.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.


**Returns**

1. bool - A boolean value indicating true/false.

**Example Blockchain Output**

***


### **getDeadlineReached**

```js
getDeadlineReached: (connect, contract, from)
```

This method is called when we want to check the boolean value set after calling `checkDeadline`.

**Accessibility**

Public

**Type**

Call/View

**Conditions**

Crowdsale deadline reached.

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a crowdSale.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.

**Returns**

1. bool - A boolean value indicating true/false.

**Example Blockchain Output**

false
***



### **borrowerChooseWinner**

```js
borrowerChooseWinner: (connect, contract, from, groupIndex)
```

This method is called to allow a borrower to choose a bid winner group and checks amount raised from that group is > 0.

**Accessibility**

Public

**Type**

Send


**Conditions**

The crowdsale deadline must have not reached.

The msg.sender address must be = _server address set in AccessManager.sol smart contract.

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a crowdSale.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4.	uint _groupIndex - The selected index/location of the group in the groups array.

**Returns**

none

**Example Blockchain Output**

```js
{ tx: '0xb8c2987a86c591a7661bdbabfc0d6a7a4feaa01a7a68633fa1e33c07ca07fa25',
  receipt:
   { transactionHash: '0xb8c2987a86c591a7661bdbabfc0d6a7a4feaa01a7a68633fa1e33c07ca07fa25',
     transactionIndex: 0,
     blockHash: '0x2ebdd235d39ac7bb65ebb7b3ccc474296cead815bc430c92cbbef2c64980bf85',
     blockNumber: 132,
     gasUsed: 57784,
     cumulativeGasUsed: 57784,
     contractAddress: null,
     logs: [ [Object] ],
     status: 1 },
  logs:
   [ { logIndex: 0,
       transactionIndex: 0,
       transactionHash: '0xb8c2987a86c591a7661bdbabfc0d6a7a4feaa01a7a68633fa1e33c07ca07fa25',
       blockHash: '0x2ebdd235d39ac7bb65ebb7b3ccc474296cead815bc430c92cbbef2c64980bf85',
       blockNumber: 132,
       address: '0x69c72e1eed239903d08bcb80bf907d841a4150e0',
       type: 'mined',
       event: 'EventCrowdsaleClosed',
       args: [Object] } ] }
```

Example output log with event arguments:

```js
{ logIndex: 0,
  transactionIndex: 0,
  transactionHash: '0xf0937e7a4b5350a734bf9e8124c49fc03a9aa6b8c4478dc122c1c090ab217f29',
  blockHash: '0xd575745a5834e72f06af5cc7b8321ebc51f8a443e3307794e3ff9f6aa7c74c06',
  blockNumber: 1089,
  address: '0x5938b520fc1b7fb6a18283e068b606585e3ffeb4',
  type: 'mined',
  event: 'EventCrowdsaleClosed',
  args: { reasonCode: BigNumber { s: 1, e: 0, c: [Array] } } }
```


***



### **getStatus**

```js
getStatus: (connect, contract, from) 
```

This method is called to get the current crowdsale status. There are currently 6 possible statuses beginning from index 0 to 5 returned by this function: Pending, Open, Closed, WaitingForInvoicePayment, PaymentReceived, Completed. 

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

**Returns**

1.	uint8 status – The crowdsale status. 

**Example Blockchain Output**

String - '2'
***



### **getGroupsCount**

```js
getGroupsCount: (connect, contract, from) 
```

This method is called to get the number of groups in the groups array.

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

**Returns**

1.	uint count – The total number of created groups in the crowdsale. 

**Example Blockchain Output**

String - '2'

***



### **getGroup**

```js
getGroup: (connect, contract, from, groupIndex)
```

This method is called to get the details of a group located by its index/location in the group array. 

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
4.	uint groupIndex – The group index in the groups array.

**Returns**

1.	string name – The group name
2.	uint goal – The groups’ funding goal.
3.	uint biddersCount – The number of bidders in the group.
4.	uint amountRaised – The total amount raised by bidders bids in the group.
5.	Boolean hasReceivedTokensBack - A boolean value to indicate whether the group has received a refund of their tokens.

**Example Blockchain Output**
```js
[ 'test group',
  BigNumber { s: 1, e: 2, c: [ 900 ] },
  BigNumber { s: 1, e: 0, c: [ 2 ] },
  BigNumber { s: 1, e: 2, c: [ 900 ] },
  false ]
```
The group name is 'test group'; funding goal is 900; the group has two bidders; it raised 900 to reach its funding goal and; has not received tokens back
***


### **getPaidAmount**

```js
getPaidAmount: (connect, contract, from) 
```

This method is called to get the paid amount for crowdsale invoice.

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

**Returns**

1.	uint paidAmount – The total invoice paid amount. 

**Example Blockchain Output**

String - '1000'
***



### **getWinnerGroupIndex**

```js
getWinnerGroupIndex: (connect, contract, from) 
```

This method is called on a crowdsale smart contract to get its crowdsale winner group index.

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

**Returns**

1.	uint winnerGroupIndex – The index of the crowdsale winner group. 

**Example Blockchain Output**

String - '0'

***




# **Populous.sol**



### **setCM**

```js
setCM: (connect, contract, from, _crowdsaleManager)
```

Sets the crowdsale manager smart contract address.

**Accessibility**

Public

**Type**

Send

**Conditions**

msg.sender should be the same with the address of server

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a Populous.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4.      address _crowdsaleManager - The wallet address of crowdsale manager to set.

**Returns**

none

**Example Blockchain Output**

none

***


### **setDCM**

```js
setDCM: (connect, contract, from, _depositContractsManager)
```

Sets the deposit contracts manager smart contract address.

**Accessibility**

Public

**Type**

Send

**Conditions**

msg.sender should be the same with the address of server

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a Populous.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4.      address _depositContractsManager - The address of deposit contract manager to set.

**Returns**

none

**Example Blockchain Output**

none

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
{ tx: '0xe5125f86bffd573eaa46a7b629fa551eca155375f8f65dfa121128913a2d6f15',
  receipt:
   { transactionHash: '0xe5125f86bffd573eaa46a7b629fa551eca155375f8f65dfa121128913a2d6f15',
     transactionIndex: 0,
     blockHash: '0x5ac9f1a412830de91d1fb0ebffc156d726a08cf52805a3e92d7945c7ff7f033a',
     blockNumber: 479,
     gasUsed: 924913,
     cumulativeGasUsed: 924913,
     contractAddress: null,
     logs: [ [Object] ],
     status: 1 },
  logs:
   [ { logIndex: 0,
       transactionIndex: 0,
       transactionHash: '0xe5125f86bffd573eaa46a7b629fa551eca155375f8f65dfa121128913a2d6f15',
       blockHash: '0x5ac9f1a412830de91d1fb0ebffc156d726a08cf52805a3e92d7945c7ff7f033a',
       blockNumber: 479,
       address: '0x4001136d626561e3ef0a1d8bc6843840ac48e609',
       type: 'mined',
       event: 'EventNewCurrency',
       args: [Object] } ] }
```


Example output log with event arguments:

```js
{ logIndex: 0,
  transactionIndex: 0,
  transactionHash: '0x8c87009628ebdce36bba24db233361d80048179d362365dd23c6abf56d57191f',
  blockHash: '0xbf3dd9c2ea828941a886fe52b97014682f9ec2750d5edfedb7a12292c05dc18d',
  blockNumber: 1077,
  address: '0x61b837a56ac4bf4344d29748c9b72c1659909515',
  type: 'mined',
  event: 'EventNewCurrency',
  args:
   { tokenName: '0x47425020506f6b656e7300000000000000000000000000000000000000000000',
     decimalUnits: BigNumber { s: 1, e: 0, c: [Array] },
     tokenSymbol: '0x4742500000000000000000000000000000000000000000000000000000000000',
     addr: '0xe7d69fba85b055623fda0ae4c4281f2cce65fc9a' } }

```
***




### **withdraw**

```js
withdraw: (connect, contract, from, clientExternal, clientId, currency, amount)
```

Allows a token owner to withdraw from their wallet to another address.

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
4. address clientExternal - The address to transfer withdrawn amount to.
5. bytes32 clientId - The client ID.
6. bytes32 currency - The currency symbol, e.g., GBP.
7. uint amount - The amount to withdraw.

**Returns**

none

**Example Blockchain Output**

```js
{ tx: '0x6d1bfa81c4ad99dfa9955cf83fd3831e37aa752409f852c122a0924234ec8c1c',
  receipt:
   { transactionHash: '0x6d1bfa81c4ad99dfa9955cf83fd3831e37aa752409f852c122a0924234ec8c1c',
     transactionIndex: 0,
     blockHash: '0x876b11441e5b76d234e7281db2423edfac892defd3d4a31e7e049baeab42d4c1',
     blockNumber: 511,
     gasUsed: 103053,
     cumulativeGasUsed: 103053,
     contractAddress: null,
     logs: [ [Object], [Object] ],
     status: 1 },
  logs:
   [ { logIndex: 1,
       transactionIndex: 0,
       transactionHash: '0x6d1bfa81c4ad99dfa9955cf83fd3831e37aa752409f852c122a0924234ec8c1c',
       blockHash: '0x876b11441e5b76d234e7281db2423edfac892defd3d4a31e7e049baeab42d4c1',
       blockNumber: 511,
       address: '0x21fcfc7bb65796f2db0ed92a99413fa96e3efe7e',
       type: 'mined',
       event: 'EventWithdrawal',
       args: [Object] } ] }
 ```


Example output log with event arguments:

```js
{ logIndex: 1,
  transactionIndex: 0,
  transactionHash: '0xaed51c71aff328a4c617fe5a8d19b72ba0ecd83dd3dd611cb404cda7a78a1839',
  blockHash: '0xc0481be650aa9612a4f5fcc1be498a53ddc61c52a912cc70c2e589c125883b57',
  blockNumber: 1109,
  address: '0xa91e5f54c5502daf463703c767e41ce96518f44e',
  type: 'mined',
  event: 'EventWithdrawal',
  args:
   { to: '0x6e55ae486d6aab00b968b172deeebb898a70fa4d',
     clientId: '0x4100000000000000000000000000000000000000000000000000000000000000',
     currency: '0x5553440000000000000000000000000000000000000000000000000000000000',
     amount: BigNumber { s: 1, e: 0, c: [Array] } } }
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

msg.sender should be the same with the address of guardian.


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
{ tx: '0x65e0369c55abb696c52091b14f1620b5821811a51888171197c142c51f694f50',
  receipt:
   { transactionHash: '0x65e0369c55abb696c52091b14f1620b5821811a51888171197c142c51f694f50',
     transactionIndex: 0,
     blockHash: '0xe5c20bd59b8e353520f0754abd1c63c483ee349e6e3d4fa96c8ae5589eef41ef',
     blockNumber: 534,
     gasUsed: 47627,
     cumulativeGasUsed: 47627,
     contractAddress: null,
     logs: [ [Object] ],
     status: 1 },
  logs:
   [ { logIndex: 0,
       transactionIndex: 0,
       transactionHash: '0x65e0369c55abb696c52091b14f1620b5821811a51888171197c142c51f694f50',
       blockHash: '0xe5c20bd59b8e353520f0754abd1c63c483ee349e6e3d4fa96c8ae5589eef41ef',
       blockNumber: 534,
       address: '0x2a150f661083aa35fe00cb4457175bd8380aa481',
       type: 'mined',
       event: 'EventMintTokens',
       args: [Object] } ] }
 ```

Example output log with event arguments:


```js
{ logIndex: 0,
  transactionIndex: 0,
  transactionHash: '0xb68c7774fad6b6cf2c6d04a0b761d776a59f56630164af65c0742c74e44b62fa',
  blockHash: '0xa50e325ca534a13944ac3497f534d945feff869ff8df717f4e1dd2373cf17ca5',
  blockNumber: 1132,
  address: '0x02425027c2363fc494fc27301182aa1d554e105e',
  type: 'mined',
  event: 'EventMintTokens',
  args:
   { currency: '0x5553440000000000000000000000000000000000000000000000000000000000',
     amount: BigNumber { s: 1, e: 3, c: [Array] } } }
```

***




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
{ tx: '0x65e0369c55abb696c52091b14f1620b5821811a51888171197c142c51f694f50',
  receipt:
   { transactionHash: '0x65e0369c55abb696c52091b14f1620b5821811a51888171197c142c51f694f50',
     transactionIndex: 0,
     blockHash: '0xe5c20bd59b8e353520f0754abd1c63c483ee349e6e3d4fa96c8ae5589eef41ef',
     blockNumber: 534,
     gasUsed: 47627,
     cumulativeGasUsed: 47627,
     contractAddress: null,
     logs: [ [Object] ],
     status: 1 },
  logs:
   [ { logIndex: 0,
       transactionIndex: 0,
       transactionHash: '0x65e0369c55abb696c52091b14f1620b5821811a51888171197c142c51f694f50',
       blockHash: '0xe5c20bd59b8e353520f0754abd1c63c483ee349e6e3d4fa96c8ae5589eef41ef',
       blockNumber: 534,
       address: '0x2a150f661083aa35fe00cb4457175bd8380aa481',
       type: 'mined',
       event: 'EventDestroyTokens',
       args: [Object] } ] }
 ```

Example output log with event arguments:


```js
{ logIndex: 0,
  transactionIndex: 0,
  transactionHash: '0xb68c7774fad6b6cf2c6d04a0b761d776a59f56630164af65c0742c74e44b62fa',
  blockHash: '0xa50e325ca534a13944ac3497f534d945feff869ff8df717f4e1dd2373cf17ca5',
  blockNumber: 1132,
  address: '0x02425027c2363fc494fc27301182aa1d554e105e',
  type: 'mined',
  event: 'EventMintTokens',
  args:
   { currency: '0x5553440000000000000000000000000000000000000000000000000000000000',
     amount: BigNumber { s: 1, e: 3, c: [Array] } } }
```
***




### **transfer**

```js
transfer: (connect, contract, from, currency, from, to, amount)
```

Calls the `_transfer` method to make a transfer on the internal ledger.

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
4. bytes32 currency - The currency for transfer.
5. bytes32 from - The client to debit.
6. bytes32 to - The client to credit
7. uint amount - The amount to transfer.

**Returns**

none

**Example Blockchain Output**

```js
{ tx: '0x38a95b17c2fd2ecc5cdb6db14977535b1cdbfb9582d4242dcb14213f45e22239',
  receipt:
   { transactionHash: '0x38a95b17c2fd2ecc5cdb6db14977535b1cdbfb9582d4242dcb14213f45e22239',
     transactionIndex: 0,
     blockHash: '0x13638d9870968e3fe1e23ffe91cc5854c55daa9394a3af2a38b2d461fb52eb10',
     blockNumber: 701,
     gasUsed: 54275,
     cumulativeGasUsed: 54275,
     contractAddress: null,
     logs: [ [Object] ],
     status: 1 },
  logs:
   [ { logIndex: 0,
       transactionIndex: 0,
       transactionHash: '0x38a95b17c2fd2ecc5cdb6db14977535b1cdbfb9582d4242dcb14213f45e22239',
       blockHash: '0x13638d9870968e3fe1e23ffe91cc5854c55daa9394a3af2a38b2d461fb52eb10',
       blockNumber: 701,
       address: '0x6452ef71f480aa79cfa8b0c69626f0a01400d5cb',
       type: 'mined',
       event: 'EventInternalTransfer',
       args: [Object] } ] }
 ```

 Example output log with event arguments:

 ```js
{ logIndex: 0,
  transactionIndex: 0,
  transactionHash: '0x039e4b7e7b2c6f9a59f8a857015fcbcf13b86f7af7e67661825fcc6e6851f995',
  blockHash: '0x0264d93ab65911e815f5ad2fb745aea07336772c3202d2329ea74c9cb9a4c7d0',
  blockNumber: 1160,
  address: '0xe11682190c63d2f5eee3b7014181fbe500235beb',
  type: 'mined',
  event: 'EventInternalTransfer',
  args:
   { currency: '0x4742500000000000000000000000000000000000000000000000000000000000',
     fromId: '0x506f70756c6f7573000000000000000000000000000000000000000000000000',
     toId: '0x4100000000000000000000000000000000000000000000000000000000000000',
     amount: BigNumber { s: 1, e: 2, c: [Array] } } }
 ```

***



### **getLedgerEntry**

```js
getLedgerEntry: (connect, contract, from, currency, accountId)
```

Gets a ledger entry. The balance of a particular currency for a specified accountId.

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
5. bytes32 accountId - The entry id.

**Returns**

1. uint - The currency amount linked to the accountId on the internal currency ledger.

**Example Blockchain Output**

String - '470'

***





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






### **createCrowdsale**

```js
createCrowdsale: (connect, contract, from, _currencySymbol, _borrowerId, _invoiceId, _invoiceNumber, _invoiceAmount, _fundingGoal, _platformTaxPercent, _signedDocumentIPFSHash, _extraTime)
```

Creates a new Crowdsale contract instance for an invoice crowdsale.

**Accessibility**

Public

**Type**

Send

**Conditions**

1. msg.sender should be the same with the address of server

2. invoice Id and Number should not have been used in a previous crowdsale.

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a Populous.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. bytes32 _currencySymbol - The currency symbol, e.g., GBP.
5. bytes32 _borrowerId - The unique borrower ID.
6. bytes32 _invoiceId - The unique invoice ID.
7. string _invoiceNumber - The unique invoice number.
8. uint _invoiceAmount - The invoice amount.
9. uint _fundingGoal - The funding goal of the borrower.
10. uint _platformTaxPercent - The percentage charged by the platform.
11. string_signedDocumentIPFSHash - The hash of related invoice documentation saved on IPFS.
12. uint _extraTime - amount of time in minutes to be added to crowdsale deadline.


**Returns**

none

**Example Blockchain Output**

```js
{ tx: '0xbf269b83bb846b936545628c5d0ce5ae055bfdf5fd9f13025378f469565b6f45',
  receipt:
   { transactionHash: '0xbf269b83bb846b936545628c5d0ce5ae055bfdf5fd9f13025378f469565b6f45',
     transactionIndex: 0,
     blockHash: '0xc1fa9a2bd4cc79d4ad4bb176516fb7e0e5f4acf58659d6be6582984b2e897475',
     blockNumber: 787,
     gasUsed: 2383877,
     cumulativeGasUsed: 2383877,
     contractAddress: null,
     logs: [ [Object] ],
     status: 1 },
  logs:
   [ { logIndex: 0,
       transactionIndex: 0,
       transactionHash: '0xbf269b83bb846b936545628c5d0ce5ae055bfdf5fd9f13025378f469565b6f45',
       blockHash: '0xc1fa9a2bd4cc79d4ad4bb176516fb7e0e5f4acf58659d6be6582984b2e897475',
       blockNumber: 787,
       address: '0x442da029718dbe13a675d84061eac514ab87eb0e',
       type: 'mined',
       event: 'EventNewCrowdsale',
       args: [Object] } ] }
 ```


 Example output log with event arguments:

 ```js
{ logIndex: 0,
transactionIndex: 0,
transactionHash: '0xc9aba4bb17ed688b5ef19cae70d763ec7c7120aeb12b25851bdd542e689162e5',
blockHash: '0xc3b9fec78aaee920d526ac1df73419df6f14de7ef2a199cea616d2d57cb9dba8',
blockNumber: 36,
address: '0xef04281ab5b80c490a9faf43386e6968fb0f6929',
type: 'mined',
event: 'EventNewCrowdsale',
args:
{ crowdsale: '0x0d62b9eda58fb6afbc29e648d55bf1f66bf095b6',
_currencySymbol: '0x4742500000000000000000000000000000000000000000000000000000000000',
_borrowerId: '0x4200000000000000000000000000000000000000000000000000000000000000',
_invoiceId: '0x2338383838000000000000000000000000000000000000000000000000000000',
_invoiceNumber: '#8888',
_invoiceAmount: BigNumber { s: 1, e: 2, c: [Array] },
_fundingGoal: BigNumber { s: 1, e: 2, c: [Array] } } }
 ```
***




### **bid**

```js
bid: (connect, contract, from, crowdsaleAddr, groupIndex, bidderId, name, value)
```

Allows a bidder to place a bid in an invoice crowdsale.

**Accessibility**

Public

**Type**

Send

**Conditions**

1. msg.sender should be the same with the address of server.
2. Crowdsale must still be in an Open state and dead line not reached or passed.

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a Populous.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. address crowdsaleAddr - The address of the crowdsale contract.
5. uint groupIndex - The index/location of a group in a set of groups.
6. bytes32 bidderId - The bidder id/location in a set of bidders.
7. string name - The bidder name.
8. uint value - The bid value.
**Returns**

1. bool - A boolean value to indicate(True/False) whether the method call succeeded or not.

**Example Blockchain Output**

```js
{ tx: '0x506934bd9410c642badf9678f02fed3dc53b3da10d6f6acfe812d82eb3b4328b',
  receipt:
   { transactionHash: '0x506934bd9410c642badf9678f02fed3dc53b3da10d6f6acfe812d82eb3b4328b',
     transactionIndex: 0,
     blockHash: '0x17927a5b62db49f2177ec796d82e8a14664696c035f3a72d648dcdc12ac84f2c',
     blockNumber: 980,
     gasUsed: 242415,
     cumulativeGasUsed: 242415,
     contractAddress: null,
     logs: [ [Object], [Object], [Object], [Object] ],
     status: 1 },
  logs:
   [ { logIndex: 3,
       transactionIndex: 0,
       transactionHash: '0x506934bd9410c642badf9678f02fed3dc53b3da10d6f6acfe812d82eb3b4328b',
       blockHash: '0x17927a5b62db49f2177ec796d82e8a14664696c035f3a72d648dcdc12ac84f2c',
       blockNumber: 980,
       address: '0xb81c69208bafd07fbf28b205bfb8dfca1acf7558',
       type: 'mined',
       event: 'EventInternalTransfer',
       args: [Object] } ] }
 ```


Example output log with event arguments:

```js
{ logIndex: 3,
  transactionIndex: 0,
  transactionHash: '0x29e00be0ea0c96424cdcac8e8e8d57741b46b85863b4a13ab5d57993e1554b29',
  blockHash: '0xe421bb7a081129c5a1f54864900bd06ea9f71abcf800adba5bf9c6b91b4c4f5e',
  blockNumber: 1223,
  address: '0xde19dbaa78258d911e97e42a808736b894d6a206',
  type: 'mined',
  event: 'EventInternalTransfer',
  args:
   { currency: '0x4555520000000000000000000000000000000000000000000000000000000000',
     fromId: '0x4200000000000000000000000000000000000000000000000000000000000000',
     toId: '0x506f70756c6f7573000000000000000000000000000000000000000000000000',
     amount: BigNumber { s: 1, e: 2, c: [Array] } } }
crowdsale status 2
groups count BigNumber { s: 1, e: 0, c: [ 2 ] }
group details [ 'test group',
  BigNumber { s: 1, e: 2, c: [ 900 ] },
  BigNumber { s: 1, e: 0, c: [ 2 ] },
  BigNumber { s: 1, e: 2, c: [ 900 ] },
  false ]
```
***



### **initialBid**

```js
initialBid: (connect, contract, from, crowdsaleAddr, groupName, goal, bidderId, name, value)
```

Allows a first time bidder to create a new group if they do not already belong to a group and place an initial bid. This function will create a bidding group and call the bid() function to place bid.

**Accessibility**

Public

**Type**

Send

**Conditions**

1. msg.sender should be the same with the address of server.
2. Crowdsale must still be in an Open state and dead line not reached or passed.

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a Populous.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. address crowdsaleAddr - The address of the crowdsale contract.
5. string groupName - The name of the new investor group to be created.
6. uint goal - The group funding goal.
7. bytes32 bidderId - The bidder id/location in a set of bidders.
8. string name - The bidder name.
9. uint value - The bid value.

**Returns**

1. bool - A boolean value to indicate(True/False) whether the method call succeeded or not.

**Example Blockchain Output**

```js
{ tx: '0xfab8d570db93fd6334c2b66a803c5a8d898d775b80d467d4cfc8e4ee39663d63',
  receipt:
   { transactionHash: '0xfab8d570db93fd6334c2b66a803c5a8d898d775b80d467d4cfc8e4ee39663d63',
     transactionIndex: 0,
     blockHash: '0x1ee4bdc0fa0f74298b961d507ca4468a3dab9ef53263bb7cfbb587056e1f4540',
     blockNumber: 1058,
     gasUsed: 313374,
     cumulativeGasUsed: 313374,
     contractAddress: null,
     logs: [ [Object], [Object], [Object] ],
     status: 1 },
  logs:
   [ { logIndex: 2,
       transactionIndex: 0,
       transactionHash: '0xfab8d570db93fd6334c2b66a803c5a8d898d775b80d467d4cfc8e4ee39663d63',
       blockHash: '0x1ee4bdc0fa0f74298b961d507ca4468a3dab9ef53263bb7cfbb587056e1f4540',
       blockNumber: 1058,
       address: '0x5264cac698dd3fa76b0c1f8f26259c889b38dfc5',
       type: 'mined',
       event: 'EventInternalTransfer',
       args: [Object] } ] }
 ```

 Example output log with event arguments:

```js
{ logIndex: 2,
  transactionIndex: 0,
  transactionHash: '0x209116ae40a7009d46c3bc3612c29694a28219a772ab4013d4393137be4b2682',
  blockHash: '0xa9dcc694ee008eccceaa7a362372af97dcefdac4c67ccc2d08af2a2cc4426fd9',
  blockNumber: 1247,
  address: '0x48a090de443d4ff1a8db0b6516411c99aacfc383',
  type: 'mined',
  event: 'EventInternalTransfer',
  args:
   { currency: '0x4555520000000000000000000000000000000000000000000000000000000000',
     fromId: '0x4100000000000000000000000000000000000000000000000000000000000000',
     toId: '0x506f70756c6f7573000000000000000000000000000000000000000000000000',
     amount: BigNumber { s: 1, e: 2, c: [Array] } } }

```

***



### **fundBeneficiary**

```js
fundBeneficiary: (connect, contract, from, crowdsaleAddr)
```

Funds an invoice crowdsale address with tokens.

**Accessibility**

Public

**Type**

Send

**Conditions**

none

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a Populous.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. address crowdsaleAddr - The invoice crowdsale address to fund.

**Returns**

none

**Example Blockchain Output**

```js
{ tx: '0xc9d98dee6b6aa0c031f5636db9f6af671cf21c9d8be653a3b2b8dd88f20872fe',
  receipt:
   { transactionHash: '0xc9d98dee6b6aa0c031f5636db9f6af671cf21c9d8be653a3b2b8dd88f20872fe',
     transactionIndex: 0,
     blockHash: '0x4b01b4d424340983dcd3b02402e2019873362d11b6570c2830575c3a6bc2e570',
     blockNumber: 22,
     gasUsed: 104275,
     cumulativeGasUsed: 104275,
     contractAddress: null,
     logs: [ [Object], [Object], [Object] ],
     status: 1 },
  logs:
   [ { logIndex: 0,
       transactionIndex: 0,
       transactionHash: '0xc9d98dee6b6aa0c031f5636db9f6af671cf21c9d8be653a3b2b8dd88f20872fe',
       blockHash: '0x4b01b4d424340983dcd3b02402e2019873362d11b6570c2830575c3a6bc2e570',
       blockNumber: 22,
       address: '0x1a49d5f0639908b4d8df6048f6e8d5502bfb0f6b',
       type: 'mined',
       event: 'EventInternalTransfer',
       args: [Object] },
     { logIndex: 2,
       transactionIndex: 0,
       transactionHash: '0xc9d98dee6b6aa0c031f5636db9f6af671cf21c9d8be653a3b2b8dd88f20872fe',
       blockHash: '0x4b01b4d424340983dcd3b02402e2019873362d11b6570c2830575c3a6bc2e570',
       blockNumber: 22,
       address: '0x1a49d5f0639908b4d8df6048f6e8d5502bfb0f6b',
       type: 'mined',
       event: 'EventBeneficiaryFunded',
       args: [Object] } ] }
 ```

 Example output log with event arguments:

 ```js
logs[0]
{ logIndex: 0,
  transactionIndex: 0,
  transactionHash: '0xc9d98dee6b6aa0c031f5636db9f6af671cf21c9d8be653a3b2b8dd88f20872fe',
  blockHash: '0x4b01b4d424340983dcd3b02402e2019873362d11b6570c2830575c3a6bc2e570',
  blockNumber: 22,
  address: '0x1a49d5f0639908b4d8df6048f6e8d5502bfb0f6b',
  type: 'mined',
  event: 'EventInternalTransfer',
  args:
   { currency: '0x4742500000000000000000000000000000000000000000000000000000000000',
     fromId: '0x506f70756c6f7573000000000000000000000000000000000000000000000000',
     toId: '0x4200000000000000000000000000000000000000000000000000000000000000',
     amount: BigNumber { s: 1, e: 2, c: [Array] } } }

logs[1]
{ logIndex: 2,
  transactionIndex: 0,
  transactionHash: '0xcf34484785055263cb3009d7dfa3a73fdd781294d744576e93d78093dc8d8bb2',
  blockHash: '0x4d15e4a15da4bd93e93c8e005308f6edcea36f02a93d9d1a0dd3c5c4f5e068ee',
  blockNumber: 49,
  address: '0xfa942173c258aff787fc6e403246117f3e436311',
  type: 'mined',
  event: 'EventBeneficiaryFunded',
  args:
   { crowdsaleAddr: '0xbdb7515613c56debd6dcc9bac86c909a592f4dc8',
     borrowerId: '0x4200000000000000000000000000000000000000000000000000000000000000',
     currency: '0x4742500000000000000000000000000000000000000000000000000000000000',
     amount: BigNumber { s: 1, e: 2, c: [Array] } } }
 ```

***



### **refundLosingGroups**

```js
refundLosingGroups: (connect, contract, from, crowdsaleAddr)
```

Transfers refund to loosing groups after crowdsale has closed. This function has to be split, because it might exceed the gas limit, if the groups and bidders are too many.

**Accessibility**

Public

**Type**

Send

**Conditions**

none

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a Populous.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. address crowdsaleAddr - The invoice crowdsale address to fund.

**Returns**

none

**Example Blockchain Output**

```js
{ tx: '0x30bfef10e304ea8c85aedbcdd88d4f00f5607f752ba30c38474973e7eb289139',
  receipt:
   { transactionHash: '0x30bfef10e304ea8c85aedbcdd88d4f00f5607f752ba30c38474973e7eb289139',
     transactionIndex: 0,
     blockHash: '0x48afa755e15878ef307e2167fc28ec0f7b5b02dcb07e8d8f1d4e08f3be56668c',
     blockNumber: 131,
     gasUsed: 25662,
     cumulativeGasUsed: 25662,
     contractAddress: null,
     logs: [],
     status: 1 },
  logs: [] }
 ```

 

***






### **refundLosingGroupBidder**

```js
refundLosingGroupBidder: (connect, contract, from,  crowdsaleAddr, groupIndex, bidderIndex)
```

Transfers refund to a bidder after crowdsale has closed.

**Accessibility**

Public

**Type**

Send

**Conditions**

none

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a Populous.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. address crowdsaleAddr - The invoice crowdsale address to fund.
5. uint groupIndex - Group id used to find group among collection of groups.
6. uint bidderIndex - Bidder id used to find bidder among collection of bidders in a group.


**Returns**

none
**Example Blockchain Output**

```js
{ tx: '0x23c77dd72ac41d24bf8203e937f067abd0554deb00f97f66c327eb419c32cb45',
  receipt:
   { transactionHash: '0x23c77dd72ac41d24bf8203e937f067abd0554deb00f97f66c327eb419c32cb45',
     transactionIndex: 0,
     blockHash: '0xd1bcc041279d3465c8cb4ab406b4312970aacee24102dc83a7b830b8cc2288a8',
     blockNumber: 187,
     gasUsed: 165522,
     cumulativeGasUsed: 165522,
     contractAddress: null,
     logs: [ [Object], [Object] ],
     status: 1 },
  logs:
   [ { logIndex: 0,
       transactionIndex: 0,
       transactionHash: '0x23c77dd72ac41d24bf8203e937f067abd0554deb00f97f66c327eb419c32cb45',
       blockHash: '0xd1bcc041279d3465c8cb4ab406b4312970aacee24102dc83a7b830b8cc2288a8',
       blockNumber: 187,
       address: '0xe73d2f9f694a04130904cc391b401dc74446f637',
       type: 'mined',
       event: 'EventInternalTransfer',
       args: [Object] },
     { logIndex: 1,
       transactionIndex: 0,
       transactionHash: '0x23c77dd72ac41d24bf8203e937f067abd0554deb00f97f66c327eb419c32cb45',
       blockHash: '0xd1bcc041279d3465c8cb4ab406b4312970aacee24102dc83a7b830b8cc2288a8',
       blockNumber: 187,
       address: '0xe73d2f9f694a04130904cc391b401dc74446f637',
       type: 'mined',
       event: 'EventLosingGroupBidderRefunded',
       args: [Object] } ] }
 ```

 Example output log with event arguments:

 ```js
 logs[0] 
{ logIndex: 0,
  transactionIndex: 0,
  transactionHash: '0x23c77dd72ac41d24bf8203e937f067abd0554deb00f97f66c327eb419c32cb45',
  blockHash: '0xd1bcc041279d3465c8cb4ab406b4312970aacee24102dc83a7b830b8cc2288a8',
  blockNumber: 187,
  address: '0xe73d2f9f694a04130904cc391b401dc74446f637',
  type: 'mined',
  event: 'EventInternalTransfer',
  args:
   { currency: '0x524e440000000000000000000000000000000000000000000000000000000000',
     fromId: '0x506f70756c6f7573000000000000000000000000000000000000000000000000',
     toId: '0x4100000000000000000000000000000000000000000000000000000000000000',
     amount: BigNumber { s: 1, e: 2, c: [Array] } } }
logs[1]
 { logIndex: 1,
  transactionIndex: 0,
  transactionHash: '0x23c77dd72ac41d24bf8203e937f067abd0554deb00f97f66c327eb419c32cb45',
  blockHash: '0xd1bcc041279d3465c8cb4ab406b4312970aacee24102dc83a7b830b8cc2288a8',
  blockNumber: 187,
  address: '0xe73d2f9f694a04130904cc391b401dc74446f637',
  type: 'mined',
  event: 'EventLosingGroupBidderRefunded',
  args:
   { crowdsaleAddr: '0x3a08b3457d12152a954ee433fb81da3c821786fc',
     groupIndex: BigNumber { s: 1, e: 0, c: [Array] },
     bidderId: '0x4100000000000000000000000000000000000000000000000000000000000000',
     currency: '0x524e440000000000000000000000000000000000000000000000000000000000',
     amount: BigNumber { s: 1, e: 2, c: [Array] } } }
 ```

***



### **invoicePaymentReceived**

```js
invoicePaymentReceived: (connect, contract, from,  crowdsaleAddr, paidAmount)
```

Transfers payment to invoice crowdsale contract waiting for payment.

**Accessibility**

Public

**Type**

Send

**Conditions**

none

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a Populous.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. address crowdsaleAddr - The invoice crowdsale address to fund.
5. uint paidAmount - The amount to be paid.

**Returns**

none

**Example Blockchain Output**

```js
{ tx: '0xc69184f82cfa3f003714b34be8f3d5e21516ea35902a433a3db81d09fb4425f0',
  receipt:
   { transactionHash: '0xc69184f82cfa3f003714b34be8f3d5e21516ea35902a433a3db81d09fb4425f0',
     transactionIndex: 0,
     blockHash: '0x1f80e5c159c5383c715fe8c1dde9029edc464573441a4b94c02173dd6690199e',
     blockNumber: 213,
     gasUsed: 74843,
     cumulativeGasUsed: 74843,
     contractAddress: null,
     logs: [ [Object], [Object], [Object] ],
     status: 1 },
  logs:
   [ { logIndex: 0,
       transactionIndex: 0,
       transactionHash: '0xc69184f82cfa3f003714b34be8f3d5e21516ea35902a433a3db81d09fb4425f0',
       blockHash: '0x1f80e5c159c5383c715fe8c1dde9029edc464573441a4b94c02173dd6690199e',
       blockNumber: 213,
       address: '0xc7b734b2e9bd7b8023da1431ad55af1f56f5ac46',
       type: 'mined',
       event: 'EventMintTokens',
       args: [Object] },
     { logIndex: 2,
       transactionIndex: 0,
       transactionHash: '0xc69184f82cfa3f003714b34be8f3d5e21516ea35902a433a3db81d09fb4425f0',
       blockHash: '0x1f80e5c159c5383c715fe8c1dde9029edc464573441a4b94c02173dd6690199e',
       blockNumber: 213,
       address: '0xc7b734b2e9bd7b8023da1431ad55af1f56f5ac46',
       type: 'mined',
       event: 'EventPaymentReceived',
       args: [Object] } ] }
 ```

 Example output log with event arguments:

 ```js
logs[0] 
{ logIndex: 0,
  transactionIndex: 0,
  transactionHash: '0xc69184f82cfa3f003714b34be8f3d5e21516ea35902a433a3db81d09fb4425f0',
  blockHash: '0x1f80e5c159c5383c715fe8c1dde9029edc464573441a4b94c02173dd6690199e',
  blockNumber: 213,
  address: '0xc7b734b2e9bd7b8023da1431ad55af1f56f5ac46',
  type: 'mined',
  event: 'EventMintTokens',
  args:
   { currency: '0x4742500000000000000000000000000000000000000000000000000000000000',
     amount: BigNumber { s: 1, e: 2, c: [Array] } } }

logs[1]
{ logIndex: 2,
  transactionIndex: 0,
  transactionHash: '0x2e9fa2ad8c27b3ab86c837ff8ed9d2228f951d3971e2e1d13f7ab6f713302623',
  blockHash: '0x6129735942a6ff7eaeddb71fe9e7183ed6a0a97f270f1fbc7b3b73d9ae5d6423',
  blockNumber: 240,
  address: '0x17ea263dcc96c4e5cc06137f6801a1e685b83edf',
  type: 'mined',
  event: 'EventPaymentReceived',
  args:
   { crowdsaleAddr: '0xaa7e827615c16067a35d1bedf53b9c5fc2e84e9a',
     currency: '0x4742500000000000000000000000000000000000000000000000000000000000',
     amount: BigNumber { s: 1, e: 2, c: [Array] } } }
 ```

***




### **fundWinnerGroup**

```js
fundWinnerGroup: (connect, contract, from, crowdsaleAddr)
```

Transfers funds/payment to bidders in winner group based on contributions/total bid.

**Accessibility**

Public

**Type**

Send

**Conditions**

none

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a Populous.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. address crowdsaleAddr - The invoice crowdsale address to fund.

**Returns**

none

**Example Blockchain Output**

```js
{ tx: '0xc440b8a98e5b33921e86ac2c96509f90e3b948c25a03a08ed456744f8e3087dc',
  receipt:
   { transactionHash: '0xc440b8a98e5b33921e86ac2c96509f90e3b948c25a03a08ed456744f8e3087dc',
     transactionIndex: 0,
     blockHash: '0x0b03b96ca8fd47bfcb73bd6e145b8812c5e67cc42a273286a25b56bec0755721',
     blockNumber: 855,
     gasUsed: 175959,
     cumulativeGasUsed: 175959,
     contractAddress: null,
     logs: [ [Object], [Object], [Object] ],
     status: 1 },
  logs:
   [ { logIndex: 0,
       transactionIndex: 0,
       transactionHash: '0xc440b8a98e5b33921e86ac2c96509f90e3b948c25a03a08ed456744f8e3087dc',
       blockHash: '0x0b03b96ca8fd47bfcb73bd6e145b8812c5e67cc42a273286a25b56bec0755721',
       blockNumber: 855,
       address: '0x956ed502ff36e91d7e0f146d5aa4cc55a6c63ffa',
       type: 'mined',
       event: 'EventInternalTransfer',
       args: [Object] },
     { logIndex: 2,
       transactionIndex: 0,
       transactionHash: '0xc440b8a98e5b33921e86ac2c96509f90e3b948c25a03a08ed456744f8e3087dc',
       blockHash: '0x0b03b96ca8fd47bfcb73bd6e145b8812c5e67cc42a273286a25b56bec0755721',
       blockNumber: 855,
       address: '0x956ed502ff36e91d7e0f146d5aa4cc55a6c63ffa',
       type: 'mined',
       event: 'EventWinnerGroupBidderFunded',
       args: [Object] } ] }
 ```

 Example output log with event arguments:

 ```js
{ logIndex: 0,
  transactionIndex: 0,
  transactionHash: '0xc440b8a98e5b33921e86ac2c96509f90e3b948c25a03a08ed456744f8e3087dc',
  blockHash: '0x0b03b96ca8fd47bfcb73bd6e145b8812c5e67cc42a273286a25b56bec0755721',
  blockNumber: 855,
  address: '0x956ed502ff36e91d7e0f146d5aa4cc55a6c63ffa',
  type: 'mined',
  event: 'EventInternalTransfer',
  args:
   { currency: '0x4742500000000000000000000000000000000000000000000000000000000000',
     fromId: '0x506f70756c6f7573000000000000000000000000000000000000000000000000',
     toId: '0x4100000000000000000000000000000000000000000000000000000000000000',
     amount: BigNumber { s: 1, e: 2, c: [Array] } } }
 ```

***






### **fundWinnerGroupBidder**

```js
fundWinnerGroupBidder: (connect, contract, from, crowdsaleAddr, bidderIndex)
```

Transfers funds/payment to a bidder in winner group.

**Accessibility**

Public

**Type**

Send

**Conditions**

none

**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a Populous.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. address crowdsaleAddr - The invoice crowdsale address to fund.
5. uint bidderIndex - The ID used to find the bidder among collection of bidders in the winner group  with winnerGroupIndex.

**Returns**

none

**Example Blockchain Output**

```js

 ```

 Example output log with event arguments:

 ```js

 ```

***







### **createDepositContract**

```js
createDepositContract: (connect, contract, from, clientId)
```

This method creates a new deposit contract linked to a client ID. This function triggers an event when deposit contract is created


**Accessibility**

Public

**Type**

Send

**Conditions**

msg.sender or `from:` address should be the same with the address of server.


**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a Populous.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. bytes32 clientId - A client id linked to the deposit contract

**Returns**

none

**Example Blockchain Output**

```js
{ transactionHash: '0xfb9705f5c187c691fdf17a86932502073fd0c5e845791cf1c5bd49713619b114',
  transactionIndex: 0,
  blockHash: '0x40a82d5944a5e5bd171337bdbe7e6367d22288c824770eb4013dcb1acbbd2816',
  blockNumber: 873,
  gasUsed: 219944,
  cumulativeGasUsed: 219944,
  contractAddress: null,
  logs:
   [ { logIndex: 0,
       transactionIndex: 0,
       transactionHash: '0xfb9705f5c187c691fdf17a86932502073fd0c5e845791cf1c5bd49713619b114',
       blockHash: '0x40a82d5944a5e5bd171337bdbe7e6367d22288c824770eb4013dcb1acbbd2816',
       blockNumber: 873,
       address: '0x9dd6befb6b58c5b64b0cdd2a011c657b5955c2a0',
       data: '0x4100000000000000000000000000000000000000000000000000000000000000000000000000000000000000f2c50b6835ae27b9b5ab1efba188def7d8a222b2',
       topics: [Array],
       type: 'mined' } ],
  status: 1 }
 ```

 Example output log with event arguments:

 ```js
{ logIndex: 0,
  transactionIndex: 0,
  transactionHash: '0xfb9705f5c187c691fdf17a86932502073fd0c5e845791cf1c5bd49713619b114',
  blockHash: '0x40a82d5944a5e5bd171337bdbe7e6367d22288c824770eb4013dcb1acbbd2816',
  blockNumber: 873,
  address: '0x9dd6befb6b58c5b64b0cdd2a011c657b5955c2a0',
  type: 'mined',
  event: 'EventNewDepositContract',
  args:
   { clientId: '0x4100000000000000000000000000000000000000000000000000000000000000',
     depositContractAddress: '0xf2c50b6835ae27b9b5ab1efba188def7d8a222b2' } }
 ```

***






### **deposit**

```js
deposit: (connect, contract, from, clientId, tokenContract, receiveCurrency, depositAmount, receiveAmount)
```

Deposits an amount of tokens linked to a client ID. The client receives the receiveAmount in the receiveCurrency and  the amount is sent from populous and linked to clientId on the ledger in the specified currency. When the actor deposits funds into the platform, an equivalent amount of tokens is deposited into his account.

**Accessibility**

Public

**Type**

Send

**Conditions**

msg.sender or `from:` address should be the same with the address of server.


**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a Populous.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. bytes32 clientId - A client id linked to the deposit contract
5. address tokenContract - The token contract.
6. bytes32 receiveCurrency - The currency symbol.
7. uint depositAmount - The deposit amount.
8. uint receiveAmount - The receive amount.

**Returns**

1. bool - A boolean value indicating whether or not a deposit transaction has been made with success.

**Example Blockchain Output**

```js
{ tx: '0x444f4a1c837ced802fcadab24c4c70a7cdb6f081c2509da275f175f4fb21b4be',
  receipt:
   { transactionHash: '0x444f4a1c837ced802fcadab24c4c70a7cdb6f081c2509da275f175f4fb21b4be',
     transactionIndex: 0,
     blockHash: '0x8f47eb2b5b6ac874d1f2f88b21ce9cdf6f3db0dea39ab5935e9219e13dfaa0eb',
     blockNumber: 930,
     gasUsed: 189452,
     cumulativeGasUsed: 189452,
     contractAddress: null,
     logs: [ [Object], [Object], [Object] ],
     status: 1 },
  logs:
   [ { logIndex: 0,
       transactionIndex: 0,
       transactionHash: '0x444f4a1c837ced802fcadab24c4c70a7cdb6f081c2509da275f175f4fb21b4be',
       blockHash: '0x8f47eb2b5b6ac874d1f2f88b21ce9cdf6f3db0dea39ab5935e9219e13dfaa0eb',
       blockNumber: 930,
       address: '0xaa94069e20ffc3ef878f12a75e262ef94d2e7cca',
       type: 'mined',
       event: 'EventMintTokens',
       args: [Object] },
     { logIndex: 1,
       transactionIndex: 0,
       transactionHash: '0x444f4a1c837ced802fcadab24c4c70a7cdb6f081c2509da275f175f4fb21b4be',
       blockHash: '0x8f47eb2b5b6ac874d1f2f88b21ce9cdf6f3db0dea39ab5935e9219e13dfaa0eb',
       blockNumber: 930,
       address: '0xaa94069e20ffc3ef878f12a75e262ef94d2e7cca',
       type: 'mined',
       event: 'EventInternalTransfer',
       args: [Object] },
     { logIndex: 2,
       transactionIndex: 0,
       transactionHash: '0x444f4a1c837ced802fcadab24c4c70a7cdb6f081c2509da275f175f4fb21b4be',
       blockHash: '0x8f47eb2b5b6ac874d1f2f88b21ce9cdf6f3db0dea39ab5935e9219e13dfaa0eb',
       blockNumber: 930,
       address: '0xaa94069e20ffc3ef878f12a75e262ef94d2e7cca',
       type: 'mined',
       event: 'EventNewDeposit',
       args: [Object] } ] }
 ```

 Example output log with event arguments:

 ```js
{ logIndex: 0,
  transactionIndex: 0,
  transactionHash: '0x444f4a1c837ced802fcadab24c4c70a7cdb6f081c2509da275f175f4fb21b4be',
  blockHash: '0x8f47eb2b5b6ac874d1f2f88b21ce9cdf6f3db0dea39ab5935e9219e13dfaa0eb',
  blockNumber: 930,
  address: '0xaa94069e20ffc3ef878f12a75e262ef94d2e7cca',
  type: 'mined',
  event: 'EventMintTokens',
  args:
   { currency: '0x4742500000000000000000000000000000000000000000000000000000000000',
     amount: BigNumber { s: 1, e: 2, c: [Array] } } }



{ logIndex: 1,
  transactionIndex: 0,
  transactionHash: '0x95385ab0e350cfbe2f07a083ddf26dc98fb29c6b07fc42685c0868bcfef4d005',
  blockHash: '0x4f27567b8ef9740815e89a178c42287af4467f8760583286fb7410c89c824592',
  blockNumber: 957,
  address: '0x7159d2647df0038a536e88ad492160a15445ed03',
  type: 'mined',
  event: 'EventInternalTransfer',
  args:
   { currency: '0x4742500000000000000000000000000000000000000000000000000000000000',
     fromId: '0x506f70756c6f7573000000000000000000000000000000000000000000000000',
     toId: '0x4100000000000000000000000000000000000000000000000000000000000000',
     amount: BigNumber { s: 1, e: 2, c: [Array] } } }




{ logIndex: 2,
  transactionIndex: 0,
  transactionHash: '0xc98d00f7f5719115ced6f8a4182ae23544cfa0dda51082ffb2262d92ac7e5c1b',
  blockHash: '0x941afc3b7285f83648798abd6e64718cf6ec250690816efc62bb59e250637a64',
  blockNumber: 984,
  address: '0xb7273cbf442ba1d3d41ada428401297f84bb78b8',
  type: 'mined',
  event: 'EventNewDeposit',
  args:
   { clientId: '0x4100000000000000000000000000000000000000000000000000000000000000',
     tokenContract: '0x5757e6cefa56a3265885a0a5a567f7bbcfa24607',
     receiveCurrency: '0x4742500000000000000000000000000000000000000000000000000000000000',
     deposited: BigNumber { s: 1, e: 2, c: [Array] },
     received: BigNumber { s: 1, e: 2, c: [Array] },
     depositIndex: BigNumber { s: 1, e: 0, c: [Array] } } }
 ```

***





### **releaseDeposit**

```js
releaseDeposit: (connect, contract, from, clientId, tokenContract, releaseCurrency, receiver, depositIndex)
```

This method is called to release a deposit to an address/wallet.


**Accessibility**

Public

**Type**

Send

**Conditions**

msg.sender or `from:` address should be the same with the address of server.


**Parameters**

1.	connect – for network and port connection settings for running blockchain network client (e.g, Geth).
2.	address contract – The address of a Populous.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.
4. bytes32 clientId - A client id linked to the deposit contract
5. address tokenContract - The token contract.
6. bytes32 receiveCurrency - The currency symbol.
7. address receiver - The address/wallet of the receiver.
8. uint depositIndex - A boolean value indicating whether or not a deposit has been updated with success.

**Returns**

1. bool - A boolean value indicating whether or not a deposit transaction has been made with success.

**Example Blockchain Output**

```js
{ tx: '0xae37c5ce22dab2bcd6f00aca3029a3772e1b0c90982ace4d550af0e79d72a0b5',
  receipt:
   { transactionHash: '0xae37c5ce22dab2bcd6f00aca3029a3772e1b0c90982ace4d550af0e79d72a0b5',
     transactionIndex: 0,
     blockHash: '0x327b2dc62989d743772753817116533198d8acc598b9082e6a8914491e30576f',
     blockNumber: 937,
     gasUsed: 84200,
     cumulativeGasUsed: 84200,
     contractAddress: null,
     logs: [ [Object], [Object], [Object], [Object] ],
     status: 1 },
  logs:
   [ { logIndex: 1,
       transactionIndex: 0,
       transactionHash: '0xae37c5ce22dab2bcd6f00aca3029a3772e1b0c90982ace4d550af0e79d72a0b5',
       blockHash: '0x327b2dc62989d743772753817116533198d8acc598b9082e6a8914491e30576f',
       blockNumber: 937,
       address: '0xaa94069e20ffc3ef878f12a75e262ef94d2e7cca',
       type: 'mined',
       event: 'EventInternalTransfer',
       args: [Object] },
     { logIndex: 2,
       transactionIndex: 0,
       transactionHash: '0xae37c5ce22dab2bcd6f00aca3029a3772e1b0c90982ace4d550af0e79d72a0b5',
       blockHash: '0x327b2dc62989d743772753817116533198d8acc598b9082e6a8914491e30576f',
       blockNumber: 937,
       address: '0xaa94069e20ffc3ef878f12a75e262ef94d2e7cca',
       type: 'mined',
       event: 'EventDestroyTokens',
       args: [Object] },
     { logIndex: 3,
       transactionIndex: 0,
       transactionHash: '0xae37c5ce22dab2bcd6f00aca3029a3772e1b0c90982ace4d550af0e79d72a0b5',
       blockHash: '0x327b2dc62989d743772753817116533198d8acc598b9082e6a8914491e30576f',
       blockNumber: 937,
       address: '0xaa94069e20ffc3ef878f12a75e262ef94d2e7cca',
       type: 'mined',
       event: 'EventDepositReleased',
       args: [Object] } ] }
 ```

 Example output log with event arguments:

 ```js
{ logIndex: 1,
  transactionIndex: 0,
  transactionHash: '0xae37c5ce22dab2bcd6f00aca3029a3772e1b0c90982ace4d550af0e79d72a0b5',
  blockHash: '0x327b2dc62989d743772753817116533198d8acc598b9082e6a8914491e30576f',
  blockNumber: 937,
  address: '0xaa94069e20ffc3ef878f12a75e262ef94d2e7cca',
  type: 'mined',
  event: 'EventInternalTransfer',
  args:
   { currency: '0x4742500000000000000000000000000000000000000000000000000000000000',
     fromId: '0x4100000000000000000000000000000000000000000000000000000000000000',
     toId: '0x506f70756c6f7573000000000000000000000000000000000000000000000000',
     amount: BigNumber { s: 1, e: 2, c: [Array] } } }


{ logIndex: 2,
  transactionIndex: 0,
  transactionHash: '0x6a0dbf3b13850ac0b61bc3900269e13a482bf8bf9210faabe721811bddb3169f',
  blockHash: '0x0cf9346b2fee15d6375ea770dae6b4249e6261836cbf91590d5f4fda63f08bb5',
  blockNumber: 1018,
  address: '0x72c72295822d8a71e5648edff52209938faaa697',
  type: 'mined',
  event: 'EventDestroyTokens',
  args:
   { currency: '0x4742500000000000000000000000000000000000000000000000000000000000',
     amount: BigNumber { s: 1, e: 2, c: [Array] } } }



{ logIndex: 3,
  transactionIndex: 0,
  transactionHash: '0x817eb171a0b9ac1cfe932b65732c4e2c31f464f16875108d207890138d9a3f80',
  blockHash: '0x0abb406784d0787db36490d63adda83462be20344d4fffdd226e7272dac5fd46',
  blockNumber: 1045,
  address: '0x8006a3aa3519adf45cff659dfb3a39ebbb61027d',
  type: 'mined',
  event: 'EventDepositReleased',
  args:
   { clientId: '0x4100000000000000000000000000000000000000000000000000000000000000',
     tokenContract: '0x4c6a5973890c81de8166207084830e290a8d3651',
     releaseCurrency: '0x4742500000000000000000000000000000000000000000000000000000000000',
     deposited: BigNumber { s: 1, e: 2, c: [Array] },
     received: BigNumber { s: 1, e: 2, c: [Array] },
     depositIndex: BigNumber { s: 1, e: 0, c: [Array] } } }
 ```

***






# **DepositContractsManager.sol**



### **getDepositAddress**

```js
getDepositAddress: (connect, contract, from, clientId)
```

Gets the deposit address linked to a given client ID.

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
4. bytes32 clientId - The client id for which a deposit contract is created.

**Returns**

1. address - The deposit address.

**Example Blockchain Output**

```js
0x63ce305bb147d1b630fdaf0c9e9fd81154da14d2
 ```


***




### **getActiveDepositList**

```js 
getActiveDepositList: (connect, contract, from, clientId, tokenContract, receiveCurrency)
```

Gets the length of deposits linked to a given client ID, token contract and currency.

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
4. bytes32 clientId - The client id for which a deposit contract is created.
5. address tokenContract - The token contract
6. bytes32 receiveCurrency - The currency symbol

**Returns**

1. uint - The length of a deposit list linked to the client ID, token contract and currency.
2. uint - The token amount deposited.
3. uint - The token amount received.

**Example Blockchain Output**

```js
[ BigNumber { s: 1, e: 0, c: [ 1 ] },
  BigNumber { s: 1, e: 2, c: [ 200 ] },
  BigNumber { s: 1, e: 2, c: [ 190 ] } ]
 ```



***




### **getActiveDeposit**

```js
getActiveDeposit: (connect, contract, from, clientId, tokenContract, receiveCurrency, depositIndex)
```

Gets the details of a deposit.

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
4. bytes32 clientId - The client id for which a deposit contract is created.
5. address tokenContract - The token contract.
6. bytes32 receiveCurrency - The currency symbol.
7. uint depositIndex - The ID of a particular deposit in a deposit list.

**Returns**

1. uint - Deposited amount.
2. uint - Received amount.
3. bool - Boolean value to indicate if deposit is released or not.

**Example Blockchain Output**

```js
 [ BigNumber { s: 1, e: 0, c: [ 1 ] },
  BigNumber { s: 1, e: 2, c: [ 200 ] },
  BigNumber { s: 1, e: 2, c: [ 190 ] } ]
 ```
 

***

