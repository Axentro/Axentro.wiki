This page shows how to build SushiCoin to create executable binaries.

## Support OS
- ❌ Windows
- ✔️ MacOS
- ✔️ Linux
- ❌ Android
- ❌ iOS

Anyway, we have a plan to develop a web service where you can create wallets, get some data and start mining. If you are on the Windows operating system Crystal only supports MacOS and Linux at the moment (but will support Windows in the future). In the meantime you can use our Docker image - [sushi docker instructions are here](https://github.com/SushiCoinHQ/SushiDocker/blob/master/README.md)

## Install the Crystal language environment
Please check [here](https://crystal-lang.org/docs/installation/) to install the Crystal language.

## How to build SushiCoin?

**Just 2 steps!**

1. Clone the SushiCoin repository
```bash
> git clone https://github.com/tbrand/SushiCoin.git
> cd SushiCoin
```

2. Build!
```bash
> shards build
```

## What are these binaries?

Now you will see 3 binaries in the `./bin` directory
- `./bin/sushi` Blockchain client
- `./bin/sushid` Blockchain node. (It also has a mining pool feature)
- `./bin/sushim` Miner process.

##### sushi - Blockchain client

This is a command line program that gives you the ability to interact with the blockchain and create and verify wallets, send coins and view the blockchain and transactions.

##### sushid - Blockchain node

This is a command line program that starts a blockchain node which communicates with the target network e.g. the testnet. Your sushi blockchain client can interact with a local node.

##### sushim - Miner

This is a command line program that allows you to mine sushi coins and receive a mining reward into your wallet. The miner can interact with a local blockchain node.
