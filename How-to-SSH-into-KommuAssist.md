Table of Contents
=================

   * [Laptop Client](#laptop-client)
      * [Putty SSH Client for Windows](#putty-ssh-client)
      * [OpenSSH Client on MacOS](#openssh-client-on-macos)
   * [Mobile SSH Clients](#mobile-ssh-clients)
      * [Termius Client](#termius-client)

# Laptop Client
## Putty SSH Client


Putty is a simple beginner friendly way to connect to a KommuAssist via SSH.
1. Download and install [Putty.](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
2. Get the IP address of your KommuAssist from the app settings. (Please make sure your KommuAssist and your computer connect to the same network)
3. Make sure the toggle `Enable SSH` is enabled on the app settings.
4. Open Putty, and enter the hostname as `kommu@<ip_address>` where <ip_address> is your device IP.
5. Load the private key file in `Connection > SSH > Auth > Private key for authentication`:

![Putty Private Key](https://user-images.githubusercontent.com/3046315/86837824-54c1e300-c054-11ea-9b61-fdbfefa8e834.png)

6. Finally, click `Open` on the bottom of the program, and if all works correctly, an SSH connection will be created. You will see a prompt with "kommu@<dongle_id>:/data/openpilot$"

## OpenSSH Client on MacOS
MacOS already comes with a SSH client and has everything you need to SSH into KommuAssist. No additional software download or installation required.

1. Open Terminal. You can find Terminal by opening Spotlight in the top-right corner and typing "Terminal".
2. Type in the following command to create the .ssh directory if it isn’t already created. 

```mkdir -p ~/.ssh/```

3. We can use the following command to open a new blank file for us to paste our key into:

```vim ~/.ssh/openpilot_rsa```

4. After pasting it, press ESC on your keyboard, then type :wq! to save. Then run:

```chmod 600 ~/.ssh/openpilot_rsa```

![img](https://cdn-images-1.medium.com/max/1600/1*0HXvLD0GYUH0CCRjhRu1yQ.gif)

5. Make sure your KommuAssist and your computer connect to the same WiFi or network.
6. Get the IP address of your KommuAssist from the app settings.
7. To ssh, just:

```ssh kommu@<IP_ADDRESS_OF_KOMMUVISION> -i ~/.ssh/openpilot_rsa```


# Mobile SSH Clients

* Android 
  * Termius - https://play.google.com/store/apps/details?id=com.server.auditor.ssh.client

* iOS
  * Termius - https://apps.apple.com/us/app/termius-ssh-shell-console-terminal/id549039908

## Termius Client
1. Download and install Termius from Playstore or Appstore.
2. Get the IP address of your KommuAssist from the app settings. (Please make sure your KommuAssist and your computer connect to the same network)
3. Make sure the toggle `Enable SSH` is enabled on the app settings.
4. Open Termius, the only thing you need to fill up is 
  * IP or Hostname: <ip address>
  * Username: kommu
  * Key: import your own private key
 