JavaScript API allow to build DAPPs, integrated with MEC. Its easy to use and powerfull in the business.

## Layers section: `mec.layers.`:

***

### mec.layers.init
This function prepearing object ` mec.mng.CP.Getter ` which is required to Get All available sub-networks or search specific one. 
NOTE: if you are going to create your own chain with mec, you don't have to do ` mec.init() `
```JavaScript
mec.layers.init("1234")
// no callback
```
* Inputs
**string** - your password, by default it set to 1234, and can't be changed at v0.1.0

### mec.layers.getInterface()
This function prepeare interfaces of sub-networks for future connection.
This function is required for starting, because it creates global object which used by other functions, unless your are working with your network.
```JavaScript
mec.layers.getInterface()
// or async
mec.layers.getInterface().then(res => { console.log(res) })
```
* Inputs
* Outputs
```
[ { name: 'main',
    enode: 'enode://b61f72cb88eed0ea9c2214492186a473774a8a9bb318194ac38d3900062a11a0b48d1a4e8d36e04432c2e287e485f2f30a38cc9d0230a81d8fde59724ea313fa@212.20.41.42:30303',
    address: '0x0000000000000000000000000000000000000000',
    abi: [ [Object], [Object], [Object] ] },
  { name: 'signup',
    enode: 'enode://b61f72cb88eed0ea9c2214492186a473774a8a9bb318194ac38d3900062a11a0b48d1a4e8d36e04432c2e287e485f2f30a38cc9d0230a81d8fde59724ea313fa@212.20.41.42:30303',
    address: '0xeac784b35b697740a3dc17ec59247749cc298c37',
    abi: [ [Object], [Object], [Object] ] } 
]
```

### mec.layers.start("bestnetwork")
This function starting sub-network blockchain at your computer and creates object for comfortable interaction with sub-network applications.
```JavaScript
mec.layers.start("signup")
// or async
mec.layer.start("signup").then(res => { console.log(res) });
// promise returns when network is ready 
```
* Inputs
**string** - network name
* Outputs
```
The blockchain data folder successfully found

{ node: 'enode://b61f72cb88eed0ea9c2214492186a473774a8a9bb318194ac38d3900062a11a0b48d1a4e8d36e04432c2e287e485f2f30a38cc9d0230a81d8fde59724ea313fa@212.20.41.42:30303',
  network: 'signup',
  port: 8545,
  server: 'http://localhost:8545' }
[ '0x4b7f5117ba1e1c6549c5b3d09fdb02b3db903885' ]
true
INFO: Successfully connected to enode://b61f72cb88eed0ea9c2214492186a473774a8a9bb318194ac38d3900062a11a0b48d1a4e8d36e04432c2e287e485f2f30a38cc9d0230a81d8fde59724ea313fa@212.20.41.42:30303
0xeac784b35b697740a3dc17ec59247749cc298c37 // your account in connected network
true // network status (Ready: true)
```

### mec.layers.search("unicorn")
This function searching network or _any combinations with containing your search request(soon)_
```JavaScript
mec.layers.search("signup").then(newNet => { console.log(newNet) }
```
* Inputs
**string** - name of network
* Outputs
```
{ name: 'signup',
  enode: 'enode://b61f72cb88eed0ea9c2214492186a473774a8a9bb318194ac38d3900062a11a0b48d1a4e8d36e04432c2e287e485f2f30a38cc9d0230a81d8fde59724ea313fa@212.20.41.42:30303',
  address: '0xeac784b35b697740a3dc17ec59247749cc298c37',
  abi: [3]
} 
```
### mec.layers.setIpcProvider()
```JavaScript
mec.layers.setIpcProvider("~/path/to/.ipc")
```
* Inputs
**String** - url to IPC of MEC/Geth/Parity/CPP-eth client
* Outputs

## Manage section: `mec.mng`

***

### mec.mng.AVAILABLE_NETWORKS
This is not a function, but a global object. Contains available networks interfaces that have been gotten during current nodejs / app session. 
`mec.layers.search()` writes to this object and `mec.layers.getInterface()`.
```JavaScript
mec.mng.AVAILABLE_NETWORKS()
```
* Inputs
* Outputs
```JSON
[ { "name": "signup",
    "enode": "enode://b61f72cb88eed0ea9c2214492186a473774a8a9bb318194ac38d3900062a11a0b48d1a4e8d36e04432c2e287e485f2f30a38cc9d0230a81d8fde59724ea313fa@212.20.41.42:30303",
    "address": "0xeac784b35b697740a3dc17ec59247749cc298c37",
    "abi": [ [], [], [] ] } 
]
```
### mec.mng.CP
An object that created as an abbreviation Creation Proccess. 
It have 2 elements
```JavaScript
mec.mng.CP
// {Getter: getter, password:password}
```
Where the `mec.mng.CP.Getter` have interface to work with MEC discovery contract. Full discription at [Getter API Reference](https://github.com/MEC-org/nodejs-MEC/wiki/Getter-API-Reference)
And the `mec.mng.CP.password` stores your current session password
* Inputs
* Outputs

### mec.mng.CUSTOM_NODES
This object stores name indexed full sub-network interfaces.
More info about how to work with 
```JavaScript
mec.mng.CUSTOM_NODES
// you will get all instances ['signup':{"chainClient":"", "service":""}, 'main':{"chainClient":"", "service":""}, etc.]
```
or you may call specific sub-network 
```JavaScript
mec.mng.CUSTOM_NODES["signup"]
{"chainClient":"", "service":""}
```
* Inputs
**String** - name of service you wish to work with
* Outputs
**JSON** if name indexed call
**Array of objects** if no index specified

Not really needed to go like `mec.mng.CUSTOM_NODE["name"]`, there is shorter ways:
`mec.app("name")` returns object same as `mec.mng.CUSTOM_NODE["name"].service`;
And `mec.node("name")` returns object same as `mec.mng.CUSTOM_NODE["name"].chainClient`
##### mec.node() and mec.app()
* Inputs 
**string** - name of network you're trying to work with
* Outputs
**JavaScirpt Object**
What exactly is app and node object read at [Working with multi-layer blockchain networks](https://github.com/MEC-org/nodejs-MEC/wiki/Working-with-multi-layer-blockchain-networks)

### mec.mng.chainId
Simply returns current network id
```JavaScript
mec.mng.chainId
// returns 1092015
```
* Inputs
* Outputs
**int** - 7 number digit

### mec.mng.discovery
Simply returns last used node discovery port more at [ETH Node discovery mechanism](https://github.com/ethereum/devp2p/blob/master/rlpx.md)
```JavaScript
mec.mng.discovery
// returns e.g. 30325
```
* Inputs
* Outputs
**int** - 5 number digit

### mec.mng.infura
Application setting connection to main Ethereum Network over Infura Api, so this object returns all available methods to Ethereum Network over HTTP, implemented with [Web3js](https://github.com/ethereum/wiki/wiki/JavaScript-API)
```JavaScript
mec.mng.infura
```
* Inputs
* Outputs
**Object** - web3js methods
```
mec.mng.infura._extend               mec.mng.infura._requestManager       mec.mng.infura.bzz
mec.mng.infura.currentProvider       mec.mng.infura.db                    mec.mng.infura.eth
mec.mng.infura.net                   mec.mng.infura.personal              mec.mng.infura.providers
mec.mng.infura.settings              mec.mng.infura.shh                   mec.mng.infura.version
```

### mec.mng.ipc
This method is a bit similar to `mec.mng.CUSTOM_NODES`, but it returns only [Chain client](https://github.com/MEC-org/nodejs-MEC/wiki/Chain-Client) interfaces.
```JavaScript
mec.mng.ipc
// mec.mng.ipc.available_network
// or mec.mng.ipc["available_network"]
```
* Inputs
**string** if want to get name indexed ipc object
* Outputs
```
// Available methods:
mec.mng.ipc.signup._extend               mec.mng.ipc.signup._requestManager       mec.mng.ipc.signup.admin
mec.mng.ipc.signup.currentProvider       mec.mng.ipc.signup.db                    mec.mng.ipc.signup.eth
mec.mng.ipc.signup.miner                 mec.mng.ipc.signup.net                   mec.mng.ipc.signup.personal
mec.mng.ipc.signup.providers             mec.mng.ipc.signup.settings              mec.mng.ipc.signup.shh
mec.mng.ipc.signup.version               

> mec.mng.ipc.signup.
```

### mec.mng.lastSession
This object contains information about last session. Needed for faster starting application
* Not available at 0.1.1
```JavaScript
mec.mng.lastSession
```
* Inputs
* Outputs
```
```
### mec.mng.ports
Simply returns last used port for MEC json-rpc server 
```JavaScript
mec.mng.ports
// 8764
```
* Inputs
* Outputs
**int** 4 numbers digit
```
```
### mec.mng.txpool
Returns pending transaction at your chain client.
Most of the time must be empty, some transactions in it means that they stuck.
```JavaScript
mec.mng.txpool
// {}
// or {"not empty"}
```
* Inputs
* Outputs
**Object** - better to be empty
```
```
## Newlayer section 
```JavaScript
mec.newLayer("name_for_your_chain")
// or async
mec.newLayer("name").then(res=>{ console.log(res) }
// res: true, returns status
```
* Inputs
* Outputs
```
INFO [03-04|23:48:43] Allocated cache and file handles database="/home/bogdan/Desktop/MEC_APP/.chainData/my/mec/chaindata" cache=16 handles=16
INFO [03-04|23:48:43] Successfully wrote genesis state         database=chaindata                                                        hash=5ce27c…c8984e
INFO [03-04|23:48:43] Allocated cache and file handles         database="/home/bogdan/Desktop/MEC_APP/.chainData/my/mec/lightchaindata" cache=16 handles=16
INFO [03-04|23:48:43] Successfully wrote genesis state         database=lightchaindata                                                        hash=5ce27c…c8984e

Successfully created new chain folder
INFO:Successfully imported accounts to my
{ node: undefined,  // that's OK, this elem. for remote nodes
  network: 'my',
  port: 8545,
  server: 'http://localhost:8545' }
[ '0x4b7f5117ba1e1c6549c5b3d09fdb02b3db903885' ] // available address for your new network, it was imported
true // status of network ready - true
```

After successfull start `mec.mng.ipc[my]` or `mec.mng.CUSTOM_NODE[my]` are available too.
* Later `mec.app("my")` and `mec.node("my")` will be available.

## Utils section `mec.utils`

***

### mec.utils.Storage
Checks if you have "Name" chain directory at current project/working directory
```JavaScript
mec.utils.Storage("chain_name").then(ok=>{ 
  console.log(ok) 
  // true if "chain_name" blockchain directory exists
})
.catch(err=>{
  console.log(err)
  // false if "chain_name" blockchain directory not exists.
})
``` 
* Inputs
**string** - name of network to check if you have blockchain data at computer
* Outputs
**bool**

### mec.utils.fromHex
Returns Ascii string without \u0000 symbols at the end of string if fixed size hex string was sended
```JavaScript
let bytes32Name = "0x426f6764616e0000000000000000000000000000000000000000000000000000"
let name = mec.utils.fromHex(bytes32Name)
// or async mec.utils.fromHex(bytes32Name, res => { console.log(res) })
// Response: "Bogdan"
// vs web3js
web3.toAscii(bytes32Name)
// Response: "Bogdan\u0000\u0000\u0000\u0000\u0000\u0000\u0000\u0000\"
```
*Input
**string** in hex format
* Outputs
**string** in Ascii format


### mec.utils.nameToEnode
Simple getter to receive node address from name or vice versa `mec.utils.nodeToName`
```JavaScript
mec.utils.nameToEnode("signup")
// 'enode://b61f72cb88eed0ea9c2214492186a473774a8a9bb318194ac38d3900062a11a0b48d1a4e8d36e04432c2e287e485f2f30a38cc9d0230a81d8fde59724ea313fa@212.20.41.42:30303'
```
* Inputs
**string** name of chain
* Outputs
**string** node url in MEC / Geth / Parity / Cpp-eth compatitable format

## Tx section `mec.tx.`

***

### mec.tx.init_tx
To use this tx API's you need to init them at first step, then trying to execute use.
```JavaScript
  let node = mec.mng.ipc["my"]
  mec.tx.init_tx(node)
```
* Inputs
**Object** which is equals to `mec.mng.ipc["my"]`, or `mec.mng.CUSTOM_NODE["my"]`
* Outputs

### mec.tx.use
```JavaScript
// simple smart contract that returns name
let node = mec.node("signup")
let app = mec.app("signup")

mec.tx.init_tx(node)

mec.tx.use(app,"name", '', 0, 1)
// or async
mec.tx.use(app,"name", '',0,1)
  .then(name=>{ console.log(name) })

// return 0x7369676e75700000000000000000000000000000000000000000000000000000 === signup
```
* Inputs

   **Object** ABI interface of smart contract with which the interaction will take place

   **String** method name of this smart contract

   **Object or String** inputs to smart contract method

   **bool** true if need to convert response from Ethereum numbers format to Human

   **bool** true if need to convert response from Hex to Ascii format
* Syntax
```JavaScript
mec.tx.use(object, string, object, bool, bool)
```


* Outputs
 Depends on method and smart contract you calling

#### This could be comfortable to work with several apps from MEC network
```JavaScript
  // node variables
  let tx_f = mec.tx.init_tx(mec.node('firstAppNode'));
  let tx_s = mec.tx.init_tx(mec.node('secondAppNode'));
  let tx_t = mec.tx.init_tx(mec.node('thirdAppNode'));

  // app interface variables
  let fa = mec.app('firstApp');
  let sa = mec.app('secondApp');
  let ta = mec.app('thirdApp');

  tx_f.use(fa,"name",'',0,1).then(name => { console.log(`I am ${name}`) });

  tx_s.use(sa,"balance",'',1,0)
    .then(sa_balance => { 
      let result = sa_balance + tx_t.use(ta,"balance",'',1,0)
      console.log(`and I have ${result} tokens at 2 smart-contracts`);
    }
//result
// I am Bob
// and I have 3 tokens at 2 smart-contracts
```
In this example shown how it's easy to interact with 3 absolutely separate sub-network blockchains.

## Accounts section `mec.accounts`

***

### mec.accounts.accounts
Its an object, returns all available accounts or account by index
```JavaScript
mec.accounts.accounts
// or by number
mec.accounts.accounts[0]
```
* Inputs
* Outputs

   **Object** if getting without number
   
   **String** if getting with specifying number


### mec.accounts.createAccount
```JavaScript
let node = mec.node("chainname")
mec.accounts.createAccount(node)
// by default setting password to 1234. It is bad, so in production will be creation of password
// or async
let my_acc;
mec.accounts.createAccount(node).then(address => { my_acc = address })
```
* Inputs

   **Object** which cointains IPC interface of chain client of network in which you want to perform the action

* Outputs

   **String** equals to newly created account

### mec.accounts.importAccount
Simply imports accounts from one chain to another chain
```JavaScript
mec.accounts.importAccount("chainname")
// success state: 
// INFO:Successfully imported accounts to chainname
```

* Inputs

  **String** name of chain **to which** you would like to import account

* Outputs


### mec.accounts.unlockAcc
Simply unlock account. This also happens when you execute `mec.layers.start("name")`.
```JavaScript
let node = mec.node("chainname")
let acc = mec.accounts.accounts[0]
let pass = "strongpass"

mec.accounts.unlockAcc(node, acc, pass)
// or async
mec.accounts.unlockAcc(node, acc, pass).then(res => { if(res) doNextAction() })
// returns true if successfully unlocked
```
* Inputs

  **Object** which cointains IPC interface of chain client of network in which you want to perform the action

  **String** eqauls to address you'd like to unlock

  **String** eqauls to password for accounts you're trying to unlock

* Outputs
  **bool** true or error