# Sub-network Blockchain JS API

In this section I will try to explain how to interact with dapps from any level of sub-networks through the JS API

***

First we need to init workspace
```JavaScript
const mec = require('mec')

mec.layers.init("password")

mec.layers.getInterface().then(done => {
  mec.layers.start("signup").then(done2 => {
    console.log(mec.signup)
  });
})
```

### Find rules for method you like to execute
```JavaScript
// make sure you have running nodes
mec.mng.CUSTOM_NODES
// outputs will be like [signup:{}, my:{}]

// prepeare blockchain application object
let sign = new mec.app("signup")

// look at interface to know how to work with any of methods
sign.howTo("login")
/*
{
  constant: true,
  inputs: [],
  name: 'login',
  outputs: 
   [ { name: '', type: 'bytes32' },
     { name: '', type: 'bool' },
     { name: '', type: 'address' } ],
  payable: false,
  stateMutability: 'view',
  type: 'function' 
}
*/

// and then execute method
sign.app.login()
// [ '0x', false, '0x' ]
```

### How to read `howTo`
We executed `sign.howTo("login")`
```
{
  "constant": true,      // true means that this method doesn't change blockchain state, else change state
  "inputs": [],          // array is empty, so this method doesn't need inputs
  "name": 'login',       // name how you should execute this method e.g. sign.app.login()
  "outputs":             // there're array of outputs, it have 3 elements
   [ { "name": '', "type": 'bytes32' },     // type is bytes32 = hex, use mec.utils.fromHex(response) to get human readable string
     { "name": '', "type": 'bool' },        // bool element. if(outputs[1])
     { "name": '', "type": 'address' } ],   // blockchain address type
  "payable": false,       // false shows that you must not send value to this method
  "stateMutability": 'view',  // view that means that you only read from blockchain
  "type": 'function'      // type of this method
}
```
Or you can use `tx.` methods if you don't want to work with output data deeply
```JavaScript

let tx = new mec.tx(sign)

tx.use('login', '')
// [Bogdan, true, 0xca35b7d915458ef540ade6068dfe2f44e8fa733c]
// in later versions response will be an object e.g.
// {"name": "Bogdan", "loginStatus": true, "logedAs": "0xca35b7d915458ef540ade6068dfe2f44e8fa733c"}
```