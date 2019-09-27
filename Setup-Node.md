Ensure you have 10000.1 MNTP tokens in Ethereum blockchain, then your next steps are:



## Setup Server

Requirements:
- Host machine with at least 2x2GHz processor, 4GB RAM, static IP address, available 24/7
- CentOS 7 as operating system with opened for incoming connections ports: TCP 50555

[Vultr.com](https://www.vultr.com/) example [here](https://github.com/Goldmint/sumus/wiki/Hosting:-Vultr.com-example).

#### Windows and SSH
In case you are Windows user, you'll need [PuTTY app](https://www.putty.org/) in order to connect to Linux server.

After downloading PuTTY you will need to enter some information:
* Enter the **IP Address** – this is the IP address of your Vultr server. You can find this IP in your Vultr control panel.
* Port – the default port for **SSH** is **22**. Given that this has not been changed, it should already be correct and you don’t have to change it
* After entering this information, save it for future login and click “Open” to start the connection

(You will likely get a window saying “PuTTY Security Alert”. Because this is a server you have not connected to before, PuTTY will ask you to confirm this is the server, just click “Yes”)

*In CentOS console, Ctrl+C and Ctrl+V don’t work. You can paste using right click-enter. And selection of the text automatically copies it to clipboard*

* PuTTY will now ask you for your username. By default, this is root.
* You will now be asked for your password. The root password can be found on the “server information” page and is hidden with *******
* After inputting your password **(you will not see nothing when typing)** press Enter again. You are now successfully logged into your server



## Install Node

Obtain the latest build with help of these commands in your system shell:
```sh
yum install -y https://rpm.goldmint.io/packages/goldmint-1.0-latest.noarch.rpm
yum install -y cmint
firewall-cmd --permanent --add-port=50555/tcp
firewall-cmd --reload
systemctl start cmint
/opt/cmint/shell
```
Now you're in the blockchain shell - a client to control your node.



## Generate Node Wallet

Next commands are running from the **blockchain shell**.

In order to create a wallet for your node please run next:
```
create node wallet mywallet
```

Export keys from your new wallet:

```
get node wallet keys mywallet
```
You'll see command output containing private and public keys.
**Save them somewhere, you will need them later**.



## Instal Lite Wallet

With Goldmint Lite Wallet browser extension you're able to send and receive tokens in Mint blockchain.

For [Chrome](https://chrome.google.com/webstore/detail/goldmint-lite-wallet/fnabdmcgpkkjjegokfcnfbpneacddpfh/)

For [Firefox](https://addons.mozilla.org/ru/firefox/addon/goldmint-lite-wallet/)



## Import Node Wallet

Open Lite Wallet extension.
By default you have auto-generated "Account 1".

Now import your node wallet by private key you saved before.

<img src="https://storage.googleapis.com/goldmint-static/static/images/nodesetup/glw001.png" width="30%"/>
<img src="https://storage.googleapis.com/goldmint-static/static/images/nodesetup/glw002.png" width="30%"/>
<img src="https://storage.googleapis.com/goldmint-static/static/images/nodesetup/glw003.png" width="30%"/>



## Receive MNT

Login and pass KYC in the [personal cabinet](https://app.goldmint.io). After that, you should open [Ethereum Pool](https://app.goldmint.io/#/ethereum-pool) tab and hold your MNTP tokens there.

Open [Launch Master Node](https://app.goldmint.io/#/master-node) page, **select an account related to your node wallet address** in Lite Wallet extension and swap your MNTP (ERC20) to MNT (MINT) tokens.

You'll receive MNT tokens on the address within an hour.



## Register your node

Now return back to the **blockchain shell** on your server and register your node with next command. 

Replace `YOUR_SERVER_IP_HERE` with the actual IP address of your server (for Vultr.com: take it from "Server Information" page).

```
register node transaction address YOUR_SERVER_IP_HERE node wallet mywallet
```

Wait for a new block on blockchain and check registration:
```
get blockchain nodes
```

Explore blockchain with `help` command.



## Receive reward

Our services distribute collected fee everyday at 00:00 UTC right to the nodes' wallets in proportion of stake.

Once you've received your reward, you're free to send it from node's wallet anywhere.

Note: Your server should be available 24/7 to take a part in consensus rounds and receive reward.
Note: **commodity** is GOLD token, **utility** is MNT