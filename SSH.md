Table of Contents
=================

   * [Laptop Client](#laptop-client)
      * [Putty SSH Client](#putty-ssh-client)
   * [Mobile SSH Clients](#mobile-ssh-clients)
   * [Troubleshoot SSH Issues](#troubleshoot-ssh-issues)
      * [When SSH is automatically enabled/disabled](#when-ssh-is-automatically-enableddisabled)
      * [Invalid Format when trying to connect](#invalid-format-when-trying-to-connect)
      * [No route to host](#no-route-to-host)
      * [Permission denied (publickey,keyboard-interactive)](#permission-denied-publickeykeyboard-interactive)

# Laptop Client
## Putty SSH Client

Putty is a simple beginner friendly way to connect to a comma device via SSH.
1. Download and install [Putty.](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
2. Get the IP address of your KommuVision in settings under `Settings > WiFi > Open WiFi Settings > More Options > Three Dots in Top Left > Advanced` (Please make sure your KommuVision and your computer connect to the same WiFi)
3. Make sure `Settings > Network > Enable SSH` is enabled. It should be green.
7. Open Putty, and enter the hostname as `root@<ip_address>` where <ip_address> is your device IP and leave the port to `8022`

![Putty Main Page](https://user-images.githubusercontent.com/3046315/87094708-3561bc00-c1f4-11ea-96c9-0029bda9664e.png)

8. Load the private key file in `Connection > SSH > Auth > Private key for authentication`:

![Putty Private Key](https://user-images.githubusercontent.com/3046315/86837824-54c1e300-c054-11ea-9b61-fdbfefa8e834.png)

9. Finally, click `Open` on the bottom of the program, and if all works correctly, an SSH connection will be created. You will see a prompt with "root@localhost:/data/openpilot$"

# Mobile SSH Clients

* Android
  * ConnectBot - https://f-droid.org/en/packages/org.connectbot/
  * Termius - https://play.google.com/store/apps/details?id=com.server.auditor.ssh.client
    - Supports Putty .ppk key.
  * JuiceSSH - https://play.google.com/store/apps/details?id=com.sonelli.juicessh

* iOS
  * Termius - https://apps.apple.com/us/app/termius-ssh-shell-console-terminal/id549039908

# Troubleshoot SSH Issues

## When SSH is automatically enabled/disabled
**WiFi**\
SSH is automatically enabled with a clean comma 2 factory reset. It is disabled once you start installing dashcam or custom software. You then will need to enable SSH through the phone's UI settings if you want to SSH after install. SSH'ing into the phone before installing software (and typing `tmux a`) is helpful in understanding what is going on if you are having trouble performing your install.\
\
**LTE**\
You can always SSH via the LTE connection. Follow the guide here: [https://ssh.comma.ai](https://ssh.comma.ai)

## Invalid Format when trying to connect
Something is wrong with your private key.  Again, Putty and OpenSSH private keys are in different formats, make sure you are using the correct one.

## No route to host
The IP address to your device is wrong in some way.  Are both your computer and device on the same network, is the IP address typed correctly?

## Permission denied (publickey,keyboard-interactive)
This is a generic authentication error and could mean many things.  Did you enable SSH on the device?  If you entered a GitHub Username, did you use a private key that matches one in your GitHub account? Did you correctly download and save the private key file?  Does the private key have the correct permissions?

With the 0.8.3 update, the SSH requirements have changed. If you have previously SSH'd into your device, you may need to delete the old key from from the '/user/.ssh' folder. Remove the key from 'known_hosts' as well as the key file, especially if you have used workbench in the past.

## `port 22: Connection refused`

Older devices and OSes only listened on port 8022 in the past. Use port 8022 instead. 