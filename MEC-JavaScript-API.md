JavaScript API allow to build DAPPs, integrated with MEC. Its easy to use and powerfull in the business.


### mec.init
This function prepearing object ` mec.mng.CP.Getter ` which is required to Get All available sub-networks or search specific one. 
NOTE: if you are going to create your own chain with mec, you don't have to do ` mec.init() `
```JavaScript
mec.init()
// no callback
```

### mec.eth not ready yet
```JavaScript
// let params = { chianId:int, dataFolder: string}
// mec.eth(params)
mec.eth({chainId: 1092015, dataFolder: `.chainData/${name_of_chain_u_trying_to_connect}`})
```
