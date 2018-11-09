This guide covers the following things:

* [What is SCARS](#what-is-scars)
* [Registering a domain](#registering-a-domain)
* [Using the domain](#using-the-domain)
* [Buying and selling domains](#buying-and-selling-domains)

## What is SCARS?

SCARS stands for `SushiChain Address Resolution System` and it is a built in service that allows you to choose a human readable name that maps to your wallet address.

So instead of long and hard to remember address string that looks like this:

```
VDAxNmM1OGVkNmYyNzI2NzcyYjYzODRmMzJmMDkzODhjMTczNWI0NDFjZGM5ZTIz
```

You can have a nice easy to remember name of your choice - something like this:

```
pacman.sc
```

In SCARS the name is called a domain and you can map as many as you like to an address. When choosing a name you just have to follow these simple rules:

1. The name must be alphanumeric (numbers and letters only)
2. The minimum length is 1 and the maximum length is 20
3. It must end in `.sc`

Obviously if the name is already taken you won't be able to register it. Registering names is free but as it's a transaction there is still a fee (currently 0.001 SUSHI)

You can choose to sell a domain or buy one from the list of domains up for sale. You can cancel a sell order if nobody has bought it yet.

## Registering a domain

Since registering a domain is free you can easily do this from the `sushi` command line client. Lets see an example:

* First create a wallet (if you already have one you can skip this step) on the testnet

```bash
> ./sushi wallet create -w fullmetal-testnet.json --testnet
```

* Let's check the fees so we know the amount we need to specify

```
> ./sushi transaction fees -n http://testnet.sushichain.io:3000

  + ------------------------------ - ------------------------------ +
  |                         action |                            fee |
  | ------------------------------ | ------------------------------ |
  |                           send |                         0.0001 |
  |                      scars_buy |                          0.001 |
  |                     scars_sell |                         0.0001 |
  |                   scars_cancel |                         0.0001 |
  |                   create_token |                            0.1 |
  + ------------------------------ - ------------------------------ +
```

As you can see the fee for buying a domain is `0.001` so with a new wallet we will need to do a bit of mining to generate some coins we can use. So lets fire up a miner against the testnet:

```bash
> ./sushim -w fullmetal-testnet.json --testnet -n http://testnet.sushichain.io:3000 --process=2
```

Keep checking your wallet and when you have some unconfirmed amounts in your wallet then you are ready to keep going (it could take about 30 mins):

```bash
> ./sushi wallet amount -w fullmetal-testnet.json -n http://testnet.sushichain.io:3000
```

* Now lets create a domain for the wallet (the fee is 0.001) - and just set the price to 0

```bash
> ./sushi scars buy -w fullmetal-testnet.json -n http://testnet.sushichain.io:3000 -f 0.001 --price=0 --domain=fullmetal.sc 
```

If it was successful you will get a success message that includes a transaction id - once this transaction is processed and confirmed the domain will be available. So we can check the transaction id to see if it's been processed:

```bash
> ./sushi transaction transaction -n http://testnet.sushichain.io:3000 -t dd49e07900bf0187c97acce175422231f2983f0b5b8f6a7cd6aaf885c4728d76
```

after a while the transaction will be processed and you will see a result saying the transaction was found. However this just means that the transaction was processed - the domain is not yet available for use - we have to wait until the block with our transaction in it has been minted - which could take a while - so the next thing to check is the number of confirmations:

```bash
> ./sushi transaction confirmation -n http://testnet.sushichain.io:3000 -t dd49e07900bf0187c97acce175422231f2983f0b5b8f6a7cd6aaf885c4728d76

show the number of confirmations
transaction id: dd49e07900bf0187c97acce175422231f2983f0b5b8f6a7cd6aaf885c4728d76
--------------
confirmations: 1
```

Once it reports that the transaction has at least 1 confirmation we can check the domain can be resolved and if all is good we can start using it:

```bash
> ./sushi scars resolve -n http://testnet.sushichain.io:3000 --domain=fullmetal.sc

show information of domain fullmetal.sc
resolved : true
address  : VDA4NTAxMzI1NmExZmY0ZTVkMGRjMGU4MGE0MWZlZThmYjNlZGYwYTAzMjYzYTI4
status   : acquired
price    : 0
```

## Using the domain

So now you have a domain - you can do a few things:

* receive coins/token to the domain
* query the wallet amounts via the domain
* sell the domain for profit

Let's try to receive some coins to our wallet via the domain

### Sending coins to the domain

You will need another wallet to be able to send coins to your wallet with the domain. If you don't have another one - go back to the start of this guide and follow the instructions to create and populate a wallet with some coins.

So firstly lets see how many unconfirmed coins our wallet with the domain has:

```
> ./sushi wallet amount --domain=fullmetal.sc -n http://testnet.sushichain.io:3000

 showing amount of each token for VDA4NTAxMzI1NmExZmY0ZTVkMGRjMGU4MGE0MWZlZThmYjNlZGYwYTAzMjYzYTI4.
 confirmed: false

  + -------------------- - -------------------- +
  |                token |               amount |
  | -------------------- | -------------------- |
  |                SUSHI |          59.29161346 |
  + -------------------- - -------------------- +
```

and now lets send some coins to the wallet with the domain:

```bash
./sushi transaction create -w testing1-testnet.json -n http://testnet.sushichain.io:3000 -m 2 -f 1 --domain=fullmetal.sc
```

So now once the transaction has been processed we should see the amount o coins in `fullmetal.sc` increase by 2.

```
> ./sushi wallet amount --domain=fullmetal.sc -n http://testnet.sushichain.io:3000

 showing amount of each token for VDA4NTAxMzI1NmExZmY0ZTVkMGRjMGU4MGE0MWZlZThmYjNlZGYwYTAzMjYzYTI4.

  + -------------------- - -------------------- +
  |                token |               amount |
  | -------------------- | -------------------- |
  |                SUSHI |          61.29161346 |
  + -------------------- - -------------------- +
```

## Buying and selling domains

In the previous part of this guide we saw how to buy a domain (for a price of 0) from the platform. But we can also buy from someone who has put their domain up for sale. 

To see what is up for sale:

```
> ./sushi scars sales -n http://testnet.sushichain.io:3000

SCARS domains for sale!

 Domain     | Address        | Price
 awesome.sc | VDAxNmM1OGV... | 5
```

Buying a domain is exactly the same as in the first part of this guide except you must specify the price correctly:

```bash
> ./sushi scars buy -w fullmetal-testnet.json -n http://testnet.sushichain.io:3000 -f 0.001 --price=5 --domain=awesome.sc
```

Follow the same procedure of checking the transaction and confirmations.

Selling a domain is also easy:

```bash
> ./sushi scars sell -w fullmetal-testnet.json -n http://testnet.sushichain.io:3000 -f 0.0001 --price=8 --domain=fullmetal.sc
```

and if you change your mind before someone else buys it you can cancel the sell:

```bash
> /sushi scars cancel -w fullmetal-testnet.json -n http://testnet.sushichain.io:3000 -f 0.0001 --domain=awesome.sc
```

Remember to pay the correct fees when doing all these transactions.



