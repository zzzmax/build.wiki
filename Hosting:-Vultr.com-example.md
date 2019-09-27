## Requirements

In order to setup Goldmint blockchain node and gain GOLD/MNT you should have:
* **Host machine** with at least 2x2GHz processor, 4GB RAM and **static IP address**
* **CentOS 7** operating system with opened for incoming connections ports: **TCP 50555**
* At least **10 000.1** MNT

## Get an account on Vultr  and deploy a Cloud Servers
First step is register for an account with Vultr through link https://www.vultr.com/

Once you created your account and added a valid payment method you can begin setting up your VPS server:

* Choose a **Server Location** (choosing the location closest to Europe is fine)
* Under **Server Type**, select **Centos 7 x64** *(IMPORTANT!)*
* Select server size, we recommend choosing the **$20/mo VPS with 2CPU and 4096MB of memory**
* Skip down to section 7 and set a server **Hostname & Label** (could be anything you like)
* Click **Deploy Now**

![vultrguide](https://user-images.githubusercontent.com/39799994/56807753-5e3ca200-6838-11e9-9538-bcb9ba8ebfe8.gif)

## Accessing VPS from your personal computer
After downloading PuTTY from it’s official site https://www.putty.org/, open it. Now you will need to enter some information.
* Enter the **IP Address** – this is the IP address of your Vultr server. You can find this IP in your Vultr control panel.
* Port – the default port for **SSH** is **22**. Given that this has not been changed, it should already be correct and you don’t have to change it
* After entering this information, save it for future login and click “Open” to start the connection

(You will likely get a window saying “PuTTY Security Alert”. Because this is a server you have not connected to before, PuTTY will ask you to confirm this is the server, just click “Yes” because in reality it’s safe in 99% of all cases)

* PuTTY will now ask you for your username. By default, this is root. Write:
```sh
root  [Enter]
```

* You will now be asked for your password. The root password can be found on the “server information” page and is hidden with *******
* After inputting your password **(you will not see nothing when typing)** press Enter again. You are now successfully logged into your server

(in Centos console you paste using right click-enter. Ctrl-C and Ctrl-V doesn’t work. Selection automatically copies to clipboard also)

![puttygif](https://user-images.githubusercontent.com/39799994/56808513-5c73de00-683a-11e9-8641-f01235ca9ead.gif)