## SushiCoin QuickStart

This quickstart covers the following things:

* Building and running the code
* Overview of binaries
* Creating a wallet
* Running a local private node on the testnet
* Mining on the testnet
* Sending coins

### Building and running the code

Only MacOs and Linux are supported at the moment because those are the platforms that Crystal currently runs on. If you are on Windows there will be a docker container coming soon.

##### Install Crystal 

on MacOS

```
> brew install crystal-lang
```

on other supported platforms see [https://crystal-lang.org/docs/installation/](https://crystal-lang.org/docs/installation/)

##### Clone the repository

```
> git clone https://github.com/tbrand/SushiCoin.git
> cd SushiCoin
> shards build 
```
### Overview of binaries

This will create 3 binaries in the ```./bin``` directory

* sushi - Blockchain client
* sushid - Blockchain node
* sushim - a miner

##### sushi - Blockchain client

This is a command line program that gives you the ability to interact with the blockchain and create and verify wallets, send coins and view the blockchain and transactions.

##### sushid - Blockchain node

This is a command line program that starts a blockchain node which communicates with the target network e.g. the testnet. Your sushi blockchain client can interact with a local node.

##### sushim - a miner

This is a command line program that allows you to mine sushi coins and receive a mining reward into your wallet. The miner can interact with a local blockchain node.

### Creating a wallet

Lets create our first wallet on the testnet.

```
> cd SushiCoin/bin
> ./sushi create -w testnet-wallet-1.json --testnet
```

The `-w` flag is used to specify the file location of the new wallet you want to create. In this instance it's going to be created in the bin directory for convenience - but you can specify any location to generate it.

The `--testnet` flag is used to indicate that we want to create this wallet for use on the testnet. If we left this off - our wallet would be created for the mainnet.

So now we have a wallet we can do a couple of things with it:

* verify it's a valid wallet
* check the amount of coins we have in the wallet

##### Verify the wallet

```
> ./sushi verify -w testnet-wallet-1.json
```

and we should see

```
testnet-wallet-1.json is perfect!
Network (T0): testnet
```

##### Check the balance

```
> ./sushi amount -w testnet-wallet-1.json -n http://54.199.249.171:3000
```

Here we are checking the balance against the testnet - but in the next section we will start up a private local node and use that.

There are 2 ways to check the balance. 

```
 ./sushi amount -w testnet-wallet-1.json -n http://54.199.249.171:3000 
```

This is checking the actual amount of coins that have been confirmed (successfully processed on the testnet)

```
./sushi amount -u -w testnet-wallet-1.json -n http://54.199.249.171:3000
```

The `-u` flag indicates we want to see the unconfirmed amount of coins (coins that have been mined locally for example but have not yet been processed on the testnet)

### Running a local private node on the testnet

Now we are going to start up a local node that we can use for mining and that will connect to the testnet

```
> ./sushid -w testnet-wallet-1.json --testnet -n http://54.199.249.171:3000 --private
```

The `-n` flag is to specify the connecting node e.g. the public testnet address. The `--private` flag means we start a private local node - e.g. not available to others on the internet.

When the local node starts it syncs with the connecting node (testnet) and brings down the latest blockchain.

### Mining on the testnet

Now it's time to do some mining.

```
> ./sushim -w testnet-wallet-1.json --testnet -n http://127.0.0.1:3000 --threads 2
```

This is going to startup a miner that connects to our local node with 2 threads. We supply the wallet we want our rewards to go to with the `-w` flag. The `-n` flag is how we specify our connecting node - which is our locally running node.

Leave the miner running for about 10-15 minutes and then lets have a look in our wallet.

```
> ./sushi amount -u -w testnet-wallet-1.json -n http://127.0.0.1:3000
```

If we look at the unconfirmed coins you will see you will have something like 10000.00. (`-u` is to see unconfirmed amounts)

Depending on when you look if you look at the confirmed coins - you might see it still says 0.0 - but after mining for a while the transactions will be processed and the blocks added to the testnet and then you will see the balance start to increase on the confirmed amounts.

```
> ./sushi amount -w testnet-wallet-1.json -n http://127.0.0.1:3000
```

(notice we didn't use the `-u` here because we want to see the confirmed amounts)

### Sending coins

Ok so now we have some coins - what can we do with them. Well we could send them to someone else!

create a second wallet:

```
> ./sushi create -w testnet-wallet-2.json --testnet
> cat testnet-wallet-2.json
```

the `cat` command will show you the contents of the wallet including the address field. copy and paste the address field so you can use it to send coins to.

You will need to keep your local node running and ideally the miner.

```
> ./sushi send -m 2 -a VDA3NmZkZmQ5MTQyNjgwZGQ4ZDYzYjA1MjA4NjAxYjg1OWVlMWYyMmJkNTcxMWQ2 -w testnet-wallet-1.json -n http://127.0.0.1:3000 
```

* The `-m` flag is the amount of coins to send - here we said 2 coins.
* The `-a` flag is the address we want to send to (the address from our second wallet we created above)

Now when you check the first wallet's unconfirmed amount you will see it is 2 coins + plus a fee less than it was before. Everytime you send some coins the sender gets charged a small fee.

Have a look at the unconfirmed coins for wallet1:

```
> ./sushi amount -u -w testnet-wallet-1.json -n http://127.0.0.1:3000
```

Now have a look at the unconfirmed coins for wallet2:

```
> ./sushi amount -u -w testnet-wallet-2.json -n http://127.0.0.1:3000
```

You will see wallet2 now has 2 coins in it. After a while these balances will be updated on the testnet and you can check them again without the `-u` to see they have been confirmed.

We can see the fees here:

```
> ./sushi fees
```

Currently its 0.1 of a coin per send transaction






