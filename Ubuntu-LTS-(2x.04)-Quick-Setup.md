## Notes on 20.04

This script set was tested with Ubuntu 20.04 on Apr &, 2021

## What does this do?

* Prompts you to set your time zone
* Updates, upgrades, and dist-upgrades your linux distro using APT
* Sets up unattended-upgrades for security packages
* Installs the ntp daemon
* Installs fail2ban
* Installs and configures UFW for http/https/ssh
* Installs Nginx
* Adds 
* Installs core dev tools (git, perl, c, etc)
* Creates and sets up the "zero" user
* Installs NodeJs LTS Version
* Installs pm2, gulp, nodemon
* Creates a zero user, makes a cert for it
* Copies authorized_keys from root to zero

## Be Root

Everything here is meant to be run as root. You should be in the /root directory. This setup is meant to run on a spankin' new virtual machine. If being root freaks you out, you can switch to sudo-ing when you are done running this.

## Using the Quick Setup

 - Clone the **labzero** repo into your root directory
 - Run the setup script
 - Configure the time zone (when asked)
 - Enjoy a drink while it does the work

#### Ubuntu 20.04:

```
git clone https://github.com/joshuawwbrown/labzero.git
bash labzero/setup.sh
```

#### Ubuntu 22.04:

```
git clone https://github.com/joshuawwbrown/labzero.git
bash labzero/setup22.sh
```

#### Ubuntu 24.04:

```
git clone https://github.com/joshuawwbrown/labzero.git
bash labzero/setup24.sh
```

## Adding MongoDB

After the install install, you can install mongoDB 4.2 locally if you want:

```
bash labzero/installMongo.sh
```
