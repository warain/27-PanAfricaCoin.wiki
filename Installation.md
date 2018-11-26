## Step 1

* Create a server
* `sudo install Nodejs`
* `sudo install npm`
* `sudo npm install -g truffle` - Decentralize application, testing, deployment and client app
* https://truffleframework.com/ganache - local end memory block chaing
* https://metamask.io/ - Add google chrome extension and enable it - connect to local ethereum contract
* Syntax highlighting. sublime text (Ethereum) or [Atom](https://atom.io/packages/etheratom) 

## Step 2
* Open Ganache
*`truffle console`
*`DappToken.deployed().then(function(i) { token=i; })` //promises for smart contract development
* `token.address`
*0xd08f128d6dc2e0djufhrt13766fa0794bb2a7258a  //fake address
* `token.totalSupply().then(function(s) {totalSupply = s; })` and `totalSupply`

  *  `totalSupply`
  *  `{ [String: '1000000'] s: 1, e: 6, c: [ 1000000 ] }`
* `.exit`
