This page shows how to build SushiChain to create executable binaries.

## Support OS
- ❌ Windows
- ✔️ MacOS
- ✔️ Linux
- ❌ Android
- ❌ iOS

Anyway, we have a plan to develop a web service where you can create wallets, get some data and start mining. If you are on the Windows operating system, it's bad news that Crystal only supports MacOS and Linux at the moment (but will support Windows in the future). In the meantime you can use our Docker image - [sushi docker instructions are here](https://github.com/SushiChain/SushiDocker/blob/master/README.md)

## Install the Crystal language environment
Please check [here](https://crystal-lang.org/docs/installation/) to install the Crystal language.

## How to build SushiChain?

**Just 2 steps!**

1. Clone the SushiChain repository
```bash
> git clone https://github.com/SushiChain/SushiChain.git
> cd SushiChain
```

2. Build!
```bash
> shards build
```

## What are these binaries?

Now you can see 3 binaries in the `./bin` directory
- `./bin/sushi` SushiChain command line client.
- `./bin/sushid` SushiChain node. (It also has a mining pool feature)
- `./bin/sushim` SushiChain miner.

##### sushi - SushiChain command line client

This is a command line executable that gives you the ability to interact with the SushiChain node.
For example, create and verify wallets, send coins and view the blockchain and transactions.

##### sushid - SushiCoin's node

This is a command line executable that starts a SushiCoin's node.
Your SushiCoin's client (`sushi`) can interact with the local node.
Note that `sushid` is not a deamon, it's a process.

##### sushim - SushiChain miner

This is a command line executable that allows you to mine SHARI (the default token of SushiChain).
