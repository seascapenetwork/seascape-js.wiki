# seascape-js is an easy tool to work with Blockchain Games and Crypto Tokens on Seascape Platform

# Contents
1. Versions
2. Installation
3. Module structure
4. Contribution

# 1. Versions
This SDK has a several iterations. At first version (current) [Cocos Creator](https://www.cocos.com/en/creator) game engine. Latter
it will be more cross-platform to be used in any frontend Javascript engines, library or directly in the webiste.

The current version follows the ES5 version, which means no support for async, and await commands, as Cocos Creator doesn't support them.

# 2. Installation
Download the package from npm registry in your project using _Node.js_ and _npm_:

`npm i install`

Now, you can run the sample on browser by running the following example:

`node index.js`

or the following command to run the samples in the command line (not in browser):

`cmd /C "set REMOTE_HTTP=https://rinkeby.infura.io/v3/<key> && node index.js"`

The files _index.js_, _index.html_ are an example of APY of first game.

# 3. Module Structure
First thing to do is to load the module into your project:

`let seascape = require('seascape');`

`seascape `- a global module to access all Seascape Platform data within the SDK.

Next thing to do is to connect wallet using one of the following commands:

`seascape.wallet.connect(networkId).then(blockchainHandler).catch(error);`
`seascape.wallet.connect().then(blockchainHandler).catch(error);`

The first one accepts the explicitly a network id from the client.
The second type is waiting for global `currentNetWorkId `variable. For example in the browser it will be `window.currentNetWorkId`.

The `blockchainHandler `is the callback function passed by the script. It should accept two arguments:
* walletAddress
* stateCode

The wallet address is connected wallet address. While the state code is one of the followings:
1. seascape.wallet.CONNECTED - means that wallet was connected. 
2. seascape.wallet.NETWORK_CHANGED_BACK - means, network was changed after connection.
3. seascape.wallet.connect.WALLET_NOT_CONNECTED - means, wallet was not connect. (For example user denied the message)
4. seascape.wallet.connect.EXPECTING_VALID_ADDRESS - means, that user changed the account in the wallet.
5. seascape.wallet.connect.EXPECTING_WALLET_CONNECTION - means, that user disconnected sdk from his wallet.
6. seaccape.wallet.connect.EXPECTING_VALID_NETWORK - means, that user changed the network in his wallet.

Upon succsessful connect to the wallet address, the wallet address will be available at `seascape.walletAddress`.
Upon successful connect to the wallet address, the blockchain related configuration will be available at `seascape.conf`.

***Note! If the method returns the state seascape.wallet.CONNECTED, then that means that game also setted up the smartcontracts itself by calling implicitly `seascape.contracts.setup()`***

`seascape.contract.setup()` - sets up the Crowns, Seasape NFT and Seascape NFT Factory contracts.

The default contracts are available as seascape.crowns, seascape.nft and seascape.nftFactory objects.

`seascape.contract.setupGameContract(address, abi, isProfitCircus).then(gameContract).catch(error)` - sets up the contract with the following given `address` and Abi (application binary interface). If the abi is a file, the SDK will check whether it starts with http or not. If starts with http, the SDK will try to download the JSON from the internet. If the string is not starting with "http", the SDK will try to parse it to the Json.

Upon receiving the contract, the next thing we should do is to load the game session:

`gameContract.setSession([updateInterval, profitCircusLp]).then(callback).catch(error)` - The first argument is how often we update the Session. While second argument optionally passed if the game contract is profit circus. 

**NOTE! Unlike rest of the games, the first game doesn't follow the smartcontract structure. As Profit Circus game calls session in different format, while requiring the Liquidity Pool token as the argument.**

If you want to set the certain session, then call:

`gameContract.setFixedSession(sessionId, [updateInterval]).then(callback).catch(error)`

The callback is the handler function that receives from the contract the session data.

***The contract should follow the Game contract (which will be defined later).***

In order to call the session methods, call `gameContract.methods.methodName().send()` or `gameContract.methods.methodName().call()`

## Signature call
Some methods of the smartcontract, requires the parameter decided by the centralized server side. In order to proof that the parameter is from the server, user has to pass the signature returned by the server. The SDK has an easy option, to fetch the signature, and then call the smartcontract function with passing the signature:

`seascape.contract.sendWithSignature(contract, {"methodName": parameters, signatureUrl).then(callback).catch(error)`

The first parameter is the contract interface loaded by the `seascape.contract.setup()` or `seascape.contract.setupGameContract()`.
The second argument is the method parameters that should be invoked in the smartcontract:
name: is the method name, while argument is the array of parameters to pass to server.
The third argument is the signature to fetch from the server.

## Backend interaction

`seascape.backend.get(url).then(callback).catch(error)` -> The GET query to the backend. The callback is the handler that will accept one parameter: (a json object)