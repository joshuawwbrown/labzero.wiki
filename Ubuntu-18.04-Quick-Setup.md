## Note on 16.04 / 18.04

This script set was written for 16.04. It has been tested and also works on 18.04.

## What does this do?

* Prompts you to set your time zone
* Updates, upgrades, and dist-upgrades your linux distro using APT
* Sets up unattended-upgrades for security packages
* Installs the ntp daemon
* Installs fail2ban
* Installs and configures UFW
* Installs Nginx
* Installs core dev tools (git, perl, c, etc)
* Creates and sets up the "zero" user

## Be Root

Everything here is meant to be run as root. You should be in the /root directory. This setup is meant to run on a spankin' new virtual machine. If being root freaks you out, you can switch to sudo-ing when you are done running this.

## Using the Quick Setup

 - Clone the **labzero** repo into your root directory
 - Run the setup script
 - Configure the time zone (when asked)
 - Enjoy a drink while it does the work

Like this:

```
git clone https://github.com/joshuawwbrown/labzero.git
bash labzero/setup.sh
```

## Adding APP support services

After the install install, you can install a development stack. The **labzero** repo offers two versions:

(1) full dev stack (node, npm, pm2, mongo):

```
bash labzero/fullDev.sh
```

(2) Minimal dev stack without Mongo:

```
bash labzero/basicDev.sh
```