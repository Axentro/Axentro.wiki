This page shows how to build SushiCoin to create executable binaries.

## Support OS
- ❌ Windows
- ✔️ MacOS
- ✔️ Linux
- ❌ Android
- ❌ iOS

Anyway, we have a plan to develop a web service where you can create wallets, get some data and start mining.

## Who don't have a Crystal language environment
Please check [here](https://crystal-lang.org/docs/installation/) to install Crystal language.

## How to build SushiCoin?

**Just 2 steps!**

1. Cloning this repository
```bash
> git clone https://github.com/tbrand/SushiCoin.git
> cd SushiCoin
```

2. Build!
```bash
> shards build
```

## What's these binaries?

Now you can see 3 binaries at `./bin` direcory
- `./bin/sushi` Blockchain client. (Confirming remaining amount, sending coins and so on.)
- `./bin/sushid` SushiCoin's node. (It also has a mining pool feature)
- `./bin/sushim` Miner process.