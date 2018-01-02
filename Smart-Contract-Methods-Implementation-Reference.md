Welcome to the eth-connect smart contracts wiki!

This wiki will include reference to smart contract method implementations within the library and their example Ethereum blockchain output when the methods interacted with.

**Note**:


##### Bytes

All smart contract function arguments that have type `bytes` - `bytes1-32` should be converted to `hex` before calling function.

##### Smart contract method types
1.	Call/View – The address of an access manager contract instance.
2.	Send – The address of a crowdSale.sol smart contract instance.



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

1.	connect – The address of an access manager contract instance.
2.	address contract – The address of a crowdSale.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.

**Returns**

Boolean – true/false if deadline reached and no bids

**Example Blockchain Output**

none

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

1.	connect – The address of an access manager contract instance.
2.	address contract – The address of a crowdSale.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.


**Returns**

Boolean – true/false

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

1.	connect – The address of an access manager contract instance.
2.	address contract – The address of a crowdSale.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.


**Returns**

Boolean – true/false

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

1.	connect – The address of an access manager contract instance.
2.	address contract – The address of a crowdSale.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.


**Returns**

Boolean – true/false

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

1.	connect – The address of an access manager contract instance.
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
***



### **getStatus**

```js
getStatus: (connect, contract, from) 
```

This method is called to get the current crowdsale status.

**Accessibility**

Public

**Type**

Call/View

**Conditions**

none

**Parameters**
1.	connect – The address of an access manager contract instance.
2.	address contract – The address of a crowdSale.sol smart contract instance.
3.	address from - The blockchain wallet/address used as the caller of the function.

**Returns**

1.	uint8 status – The crowdsale status. 

**Example Blockchain Output**

***

