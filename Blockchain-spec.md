The current version of the MINT blockchain, there are two entities:

• Crypto asset GOLD — emission and burning are centralized. The volume of the issue depends on the number of pawn shop pledges stored in the blockchain.

• Token MNT(P) — it is determined that there will be no more than 10,000,000 tokens.
The MINT blockchain has three main types of transactions:

>Crypto asset GOLD transactions from one address to another. The commission in GOLD is charged for the transaction. The amount of commissions is automatically calculated based on the number of MNT(P) tokens on the sender’s wallet according to the rules.

>MNT(P) token transactions from one address to another. A commission fee of 0.02 MNT(P) is charged for the transaction.

>Recording information of any type on the MINT blockchain can be paid for in MNT(P) tokens at a rate of 0.004 MNT(P) / byte.

Now we have a guaranteed blockchain data bandwidth of about 300 transactions per second. This is a very high data bandwidth and that’s enough for us. In the future we will be able to increase this figure.

All MNT(P) tokens received for data recording and as a commission for transactions, as well as GOLD crypto assets received as commissions go to the system wallet, and 75% of the total amount of these proceeds is distributed among the active master nodes that are ready to participate in consensus.

The distribution is in proportion to the MNT(P) tokens frozen at the address tied to the master node. MNT(P) tokens go to the same address.

We have launched the test MINT blockchain network in the summer of 2018. The blockchain kernel continued to be developed during the entire autumn and winter — master nodes and the development of additional infrastructure elements:
1. [Goldmint Lite Wallet](https://chrome.google.com/webstore/detail/goldmint-lite-wallet/fnabdmcgpkkjjegokfcnfbpneacddpfh) — extension for Chrome browser
2. [Web](https://app.goldmint.io/#/scanner) — scanner of transactions, blocks, nodes, wallets
3. Pool for MNT(P) tokens based on Ethereum ERC-20 standard
4. [KYC / AML procedure](https://app.goldmint.io/#/signin) for buyers of GOLD crypto assets
5. [Monitoring blockchain network system](http://95.179.170.41/graph/) (login “guest”, password “12345678”)
6. API for service integration — third-party wallets or data loaders (sent by request)

# Spec
## Base blockchain parameters 
| Spec  | Details |
| ------------- | ------------- |
| Asset Name GOLD | commodity |
| Asset Name MNT(P) | utility | 
| Amount Of Asset GOLD |unlimited |
| Amount Of Asset MNT(P) |10 000 000|
| Amount of tokens that will be frozen after node registration | 10000 utility tokens |
| Amount of fee for node registration | 0.1 utility tokens |
| Amount of fee for one byte of user data | 0.004 utility tokens |
| Max size of user data | 4096 bytes |
| Max transactions in block | 20001 (+1 for Distribution Fee transaction) |
| Blockchain state saving interval in blocks | 1000 in blocks |
| Minimum needed nodes for network tracking | 20 nodes |
| Node controller tracking interval | 3000 |
| Minimum needed connections for network broadcast send | 8 |

## Announce transaction pack parameters 
| Spec  | Details |
| ------------- | ------------- |
| Max transaction pack size for announcing                        .| 100 transactions |
| Periodic announce transaction pack interval | 1 second |
| max network hops for announced transactions | 6 hops |

## Synchronization algorithm parameters
| Spec  | Details |
| ------------- | ------------- |
| Synchronization Get Next Block Digests Timeout | 6 second |
| Synchronization Get Block Timeout | 10 second |
| Synchronization Get Pool Transactions Timeout | 10 second |
| Synchronization retries count | 3 retries |
| Periodic synchronization interval | 15 seconds |
| Count of blocks for periodic fast synchronization | 5 blocks |
| Minimum needed nodes for blockchain synchronization | 7 |
| Needed proportion of correct answers to make a decision | 67% = 2/3 |
| Max blockchain height difference for synchronization algorithm starting | 5 blocks |
| Block count for 'get-next-block-digests' request | 100 |

## Consensus algorithm parameters 
| Spec  | Details |
| ------------- | ------------- |
| Interval between blocks in seconds | 60 seconds |
| Timeout for start consensus event in seconds | 10 seconds |
| Minimum needed nodes for consensus algorithm | 15 nodes |
| Consensus close timeout | 50 seconds |
| Consensus master timeout | 20 seconds |


# Transactions & Fee
## _Transfer asset_ transaction
Sender sends GOLD or MNT tokens to the destination address.

GOLD transaction fee depends on MNT balance of the sender:
* Has at least **10 000 MNT** → **0.001%**, max **0.002** GOLD
* Has at least **1 000 MNT** but less than **10 000 MNT** → **0.001%**
* Has at least **10 MNT** but less than **1 000 MNT** → **0.01%**
* Has less than **10 MNT** → **0.1%**

> Note: Minimal fee is **0.00002 GOLD**

MNT transaction fee is fixed: **0.02 MNT**



## _User data_ transaction
Sender publishes some payload data.

Fee: **0.004 MNT**/byte



## _Register/unregister node_ transaction
With this type of transaction sender is able to register a new node on the blockchain (holding at least 10 000 MNT).

Accessible IPv4 address must be provided.



## _Register/unregister system wallet_ transaction
Allows to register system wallet (e.g. _Emission_ wallet).

Only _Supervisor_ wallet can send this type of transaction.



## _Distribution fee_ transaction
Actually it's a fee accumulation transaction.

A transaction of this type sends (during consensus round) overall block's fee to the _Owner_ system wallet.

# Wallet Tags

Wallet or address could have one or more system "tags".

### _Node_ and _GenesisNode_ wallet
Any node is registered on the blockchain with some wallet holding at least 10 000 MNT.

During registration these wallets get **Node** tag.

Nodes specified in genesis block have **GenesisNode** tag.



### Supervisor wallet
Wallet with this tag attaches tags to other wallets, e.g. **Emission** tag.



### Owner wallet
It's a fee accumulator.

Any fee from any created block is sent to this type of address.



### Emission wallet
Wallet with this tag is able to issue and burn tokens.