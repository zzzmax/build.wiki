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