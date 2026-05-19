### [Netplay Server](https://github.com/warren-bank/fork-node-EmulatorJS-Netplay)

Node.js Netplay server for [EmulatorJS](https://github.com/EmulatorJS/EmulatorJS)

#### Fork

This server is forked from:

* repo: [EmulatorJS-Netplay](https://github.com/EmulatorJS/EmulatorJS-Netplay)
* branch: [main](https://github.com/EmulatorJS/EmulatorJS-Netplay/tree/main)
* [commit](https://github.com/EmulatorJS/EmulatorJS-Netplay/commits/main/): [9e8a6e6eef47fc5bcea3b4b596ad233e4f8f35e9](https://github.com/EmulatorJS/EmulatorJS-Netplay/tree/9e8a6e6eef47fc5bcea3b4b596ad233e4f8f35e9)
* date: Sep 19, 2025
* license: [Apache 2.0](https://github.com/EmulatorJS/EmulatorJS-Netplay/blob/9e8a6e6eef47fc5bcea3b4b596ad233e4f8f35e9/LICENSE)

Notes about the upstream repo:

* [rust](https://github.com/EmulatorJS/EmulatorJS-Netplay/tree/rust) is now the default branch
* [releases](https://github.com/EmulatorJS/EmulatorJS-Netplay/releases) for v0.4.0+ include native binaries built with the [_Rust_ compiler](https://rust-lang.org/tools/install/)
  - doesn't run on Win7

#### Requirements

* Node.js [v18](https://github.com/expressjs/express/blob/v5.2.1/package.json#L83) or higher

#### Installation

```bash
npm install --global "@warren-bank/netplay"
```

#### Starting the Server

```bash
# default port: 3000
netplay

# custom port: 4000 (w/ command-line argument)
netplay 4000

# custom port: 4000 (w/ environment variable in bash)
PORT=4000 netplay

# custom port: 4000 (w/ environment variable in Windows cmd)
set "PORT=4000" && netplay

# custom port: 4000 (w/ environment variable in Windows PowerShell)
$env:PORT=4000; netplay
```

#### Usage with EmulatorJS

```javascript
window.EJS_netplayServer = 'http://192.168.0.100:3000';
window.EJS_gameID = 123456;
```

References:

* [Netplay server documentation](https://emulatorjs.org/docs4devs/netplay/)
* [issue EmulatorJS/EmulatorJS-Netplay#1](https://github.com/EmulatorJS/EmulatorJS-Netplay/issues/1)
  - [PR EmulatorJS/EmulatorJS#1053](https://github.com/EmulatorJS/EmulatorJS/pull/1053)

#### Single Page App

[EmulatorJS: Arcade Console emulator](https://warren-bank.github.io/single-page-apps/arcade-console-emulator/index.html)
