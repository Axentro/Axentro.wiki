This config guide covers the following:

* [What is config for](#what-is-config-for)
* [Usage](#usage)
* [Supported config](#supported-config)

## What is config for

Config can be used with all the binaries and provides a shortcut when using the command line. Consider this example:

```bash
> sushi tx create -m 100 -f 1 -w wallets/w1.json -n http://testnet.sushichain.io:3000 -a some-address --testnet --password=password
```

For every command you have to specify several command line options. Config can save these so you don't have to pass them everytime and instead if not passed they are retrieved from the config store. If any of the options are provided on the command line then they override any previously stored config options.

This provides a very easy to use and flexible configuration solution. The above command could be shortened using config to this:

```bash
> sushi tx create -m 100 -f 1 -a some-address
```

we think you will agree that is much easier to work with.

## Usage

There are 3 things you can do with config:

```
available sub actions
 - save                 | save the specified options as default for sushi, sushid and sushim
 - show                 | show current default configuration
 - clean                | clean the default configuration
```

### Save

Save stores the specified config to the location: `~/.sushi/config`. You just have to supply the config you would like to save:

```bash
> sushi config save -n http://testnet.sushichain.io:3000 --testnet
```

### Show

You can view the list of stored config using the show command:

```bash
> sushi config show
```
```
show current configuration at /Users/kings/.sushi/config
{"connect_node" => "http://testnet.sushichain.io:3000", "wallet_path" => "/Users/kings/dev/projects/SushiChain/wallets/w1.json", "is_testnet" => true, "is_private" => false, "bind_host" => "0.0.0.0", "bind_port" => 3000_i64, "threads" => 1_i64, "encrypted" => false, "wallet_password" => "woop"}
```

### Clean

If you want to remove the configuration this will delete the config file.

```bash
> sushi config clean
```

## Supported config

The following config can be saved:

| Option name     | Flag          | binary |
| --------------- | ------------- | ------ |
| Connecting node | -n            | all    |
| Wallet path     | -w            | all    |
| Wallet password | --password=   | all    |
| Is testnet      | --testnet     | all.   |
| Is private      | --private     | sushid |
| Bind host       | -h            | sushid |
| Bind port       | -p            | sushid |
| Public url      | -u            | sushid |
| Database path   | -d            | sushid |
| Threads         | --threads=    | sushim |
| Encrypted       | -e            | sushi  |

