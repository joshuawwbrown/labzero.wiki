# What does this do?

* Prompts you to set your time zone
* Updates, upgrades, and dist-upgrades your linux distro using APT
* Sets up unattended-upgrades for security packages
* Installs the ntp daemon
* Installs fail2ban
* Installs and configures UFW
* Installs Nginx
* Installs core dev tools (git, perl, c, etc)
* Creates and sets up the "zero" user

# Be Root

Everything here is meant to be run as root. You have to be in the /root directory. It is assumed that you cloned the **labzero** repo into your root directory. This setup is meant to run on a spankin' new virtual machine. If being root freaks you out, you can switch to sudo-ing when you are done running this.

# Using the Quick Setup

Clone the public LabZero repository and run the setup script.

```
git clone https://github.com/joshuawwbrown/labzero.git
bash labzero/setup.sh
```

# Adding APP support services 

For full dev stack (node, npm, pm2, mongo):

```
bash labzero/fullDev.sh
```

For dev stack without Mongo:

```
bash labzero/basicDev.sh
```