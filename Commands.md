## Commands
help commands
```sh
help 0
```
#### Shell settings 

1. ``` shell version ```                                               - show current system version
2. ``` shell set block event disable|enable ```  - disable or enable shell event message about creating new block
3. ``` shell set show transaction digest disable|enable ```            - disable or enable shell show transaction digest
4. ``` shell settings ```                                              - show info about about event settings

```sh
help 1
```
#### Settings for node wallet
1. ```create node wallet <wallet_name> [password <password>]```  - create node wallet
2. ```get node wallet keys <wallet_name> [password <password>]``` - get node wallet keys
3. ```register node address <node_address> wallet <wallet_name>``` - register node transaction
4. ```unregister node wallet <wallet_name>``` - unregister node
5. ```transfer asset [gold|mnt] from <src_wallet> to <dst_wallet> amount <amount> [password <password>]``` - transfer asset
6. ```get node wallet transaction <wallet> count <count>``` - get node wallet transaction
7. ```get node wallet list``` - get node wallet list

```sh
help 2
```
#### Settings for local wallet
1. ```create local wallet <wallet_name> [password <password>]``` - create local wallet
2. ```create local wallet from keys <wallet_name> public key <public_key> private key <private_key> [password <password>]``` - create local wallet from public and private keys
3. ```get local wallet keys <wallet_name> [password <password>]``` - get local wallet keys
4. ```no local wallet <wallet_name> [password <password>]``` - delete local wallet keys
5. ```no password local wallet <wallet_name> password <password>``` - delete password for local wallet
6. ```change password local wallet <wallet_name> [old password <password>] [new password <password>]``` - change local wallet password
7. ```get local wallet state <wallet_name>``` - get local wallet state
8. ```get local wallet transaction <wallet> count <count>``` - get local wallet transaction
9. ```get local wallet list``` - get local wallet list

```sh
help 3
```
#### Blockchain operations
1. ```get wallet state key <public_address>``` - get wallet state by key
2. ```get wallet transaction key <public_address> count <count>``` - get wallet transaction by key
3. ```get blockchain state``` - get blockchain state
4. ```get blockchain info``` - get blockchain info
5. ```get blockchain nodes``` - get blockchain nodes
6. ```get blockchain current block id``` - get blockchain current block id
7. ```get block by digest <Digest>``` - get block by digest
8. ```get block by id <N>``` - get block by id
9. ```sync blockchain [regular fast]``` - sync blockchain
10. ```sync blockchain manual <node_list>``` - sync blockchain
11. ```sync blockchain``` - sync blockchain

```sh
help 4
```
#### Binary transaction
1. ```register node transaction address <node_address> local|node wallet <wallet_name> [password <password>]``` - register node transaction
2. ```unregister node transaction local|node wallet <wallet_name> [password <password>]``` - unregister node transaction
3. ```transfer asset transaction [gold|mnt] from local|node <wallet_names> to <public_address> amount <amount> [password <password>] [memo <data>]``` - transfer assets transaction
4. ```user data transaction local|node wallet <wallet_name> [password <password>] <data>``` - user data transaction

