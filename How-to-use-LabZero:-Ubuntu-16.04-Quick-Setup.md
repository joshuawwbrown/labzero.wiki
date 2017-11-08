# What does this do?

# Root

Everything here is meant to be run as root. You have to be in the /root directory. It is assumed that you cloned the **labzero** repo into your root directory

# Using the Quick Setup

Clone the public LabZero repository and run the setup script.

```
git clone https://github.com/joshuawwbrown/labzero.git
bash labzero/setup.sh
```

# Adding dev stuff 

For full dev stack (node, npm, pm2, mongo):

```
bash labzero/fullDev.sh
```

For dev stack without Mongo:

```
bash labzero/basicDev.sh
```