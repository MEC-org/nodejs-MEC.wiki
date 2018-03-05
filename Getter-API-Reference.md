This wiki discribes how to work with MEC discovery smart-contract, later there will be management and other smart-contracts.

Getter
***
### `mec.mng.CP.Getter`
First, you have to prepeare it, it can be done by
```JavaScript
mec.layers.init(password)
// after init Getter must be available
```

### mec.mng.CP.Getter.address
```JavaScript
mec.mng.CP.Getter.address
```
* Inputs
* Outputs
```
// string "0xce3420889e6e07a44b96cc34371b4a72bded8223"
// address of this smart-contarct
```
### mec.mng.CP.Getter.abi
```JavaScript
mec.mng.CP.Getter.abi
```
* Inputs
* Outputs
```
[ { constant: true, inputs: [ [Object], [Object] ], name: 'get_node', outputs: [ [Object], [Object], [Object] ], payable: false, stateMutability: 'view', type: 'function' }, { constant: true, inputs: [], name: 'owner', outputs: [ [Object] ], payable: false, stateMutability: 'view', type: 'function' }, { constant: true, inputs: [], name: 'get_all_nets', outputs: [ [Object] ], payable: false, stateMutability: 'view', type: 'function' }, { constant: true, inputs: [], name: 'nets_value', outputs: [ [Object] ], payable: false, stateMutability: 'view', type: 'function' }, { constant: false, inputs: [ [Object], [Object], [Object], [Object] ], name: 'set_node', outputs: [], payable: false, stateMutability: 'nonpayable', type: 'function' }, { constant: false, inputs: [ [Object] ], name: 'transferOwnership', outputs: [], payable: false, stateMutability: 'nonpayable', type: 'function' }, { anonymous: false, inputs: [ [Object], [Object] ], name: 'OwnershipTransferred', type: 'event' } ]
// returns an ABI object of Getter smart contract
```
### mec.mng.CP.Getter.allEvents
```JavaScript
let events = mec.mng.CP.Getter.allEvents([additional_filer_object])

events.watch((err,event)=>{
  if(!err)
    console.log(event)
})
```
Better discribed at [Ethereum Events](https://github.com/ethereum/wiki/wiki/JavaScript-API#contract-allevents)
also read about [filter](https://github.com/ethereum/wiki/wiki/JavaScript-API#web3ethfilter)


### mec.mng.CP.Getter.get_all_nets
```JavaScript
mec.mng.CP.Getter.get_all_nets()
// or async
mec.mng.CP.Getter.get_all_nets((err,nets) => { console.log(nets) })
```
* Inputs
*Outputs
**Array** with name of available nets
```
[ '0x7369676e75700000000000000000000000000000000000000000000000000000',
  '0x6d61696e00000000000000000000000000000000000000000000000000000000' ]
// string format bytes32 solidity
```
Using example
```JavaScript
const mec = require('mec')

// starting session
mec.layers.init("password")

let b32nets = mec.mng.CP.Getter.get_all_nets()
let Anet = mec.utils.fromHex(b32nets[0])
// Anet now have 'signup'

mec.layers.search(Anet)
  .then(itf => { 
    // itf now have network object, but you don't need to send it to .start(), because
    // .search() prepeared mec.mng.AVAILABLE_NETWORKS object and .start() take interface from it.
    mec.layers.start("signup")
  })
```
[Bytes32 solidity](http://solidity.readthedocs.io/en/develop/types.html#fixed-size-byte-arrays)

But if you want to start connection, easier to do
```JavaScript
mec.layers.getInterface().then(nets_interfaces_array => {
  mec.layers.start('chainname')
})
```


### mec.mng.CP.Getter.get_node
This method returns interface to sub-network starter smart-contract
```JavaScript
mec.mng.CP.Getter.get_node("name", 0)
// return 
```
* Inputs

  **String** name of network in which you are searching for node

  **Int** index of node in network

*Outputs
```
// in hex format
[0x656e6f64653a2f2f6236316637326362383865656430656139633232313434393231383661343733373734613861396262333138313934616333386433393030303632613131613062343864316134653864333665303434333263326532383765343835663266333061333863633964303233306138316438666465353937323465613331336661403231322e32302e34312e34323a3330333033',
  '0xeac784b35b697740a3dc17ec59247749cc298c37']
```
Where the `result[0]` is the enode url

And `result[1]` is the address of starter smart contract in network

For prepearing one network object easier to run 
```JavaScript
mec.layers.search("name")
```

### mec.mng.CP.Getter.owner
```JavaScript
mec.mng.CP.Getter.owner()
// returns Getter creator address = my address
```

### mec.mng.CP.Getter.set_node
This method needed for adding new networks and nodes for this network, but it will be removed in production version. So it's `onlyOwner` modified method, no need to use it. 

It the production version there will be smart-contract regulated  network creation and node adding processes.

### mec.mng.CP.Getter.transactionHash
Hash of transaction when the Getter contract was created.

