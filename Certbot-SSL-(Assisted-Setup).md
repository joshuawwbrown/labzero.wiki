# What is this?

This is **not** a general guide to using CertBot! This is a guide to my streamlined certbot setup, which is meant for Ubuntu 16.04.x. To use this, you need to clone the labzero repo into /root as explained in [Ubuntu-16.04-Quick-Setup](Ubuntu-16.04-Quick-Setup)

### Root

Everything here is meant to be run as root. You have to be in the /root directory. It is assumed that you cloned the **labzero** repo into your root directory

### Set your domain name

Set your domain name for the **certbot** setup. You need to do this in the `/root` directory. This specifies the name for the **labzero** script to use: 

```
echo "yourDomain.com" > domain.txt
```

### Htdocs Directory

If you already have a **zero** app cloned, then it should have an htdocs directory, and you don't need to do this step. If you don't have an app cloned yet, make a placeholder (skip this if you cloned your app into /home/zero already). This script will make an 'htdocs' directory under /home/zero/app. 

```
bash labzero/htdocsTemp.sh
```

### Install and run CertBot:

This script will install **CertBot**, create a temporary **NginX** default config (saving the old one), and install a high quality _dhparam_ file for SSL. Then it will restart **NginX**.

```
bash labzero/certbot.sh
```

### Check your domain and nginx

- Point a browser to your domain
- Make sure you use your full domain name, not localhost or your IP
- Make sure the domain resolves and you see the name of your domain

### Run CertBot

Run certbot to grab your new SSL cert:

```
certbot certonly --webroot -w /home/zero/app/htdocs -d $(cat domain.txt)
```
### Update your nginx config

Install an SSL friendly **Nginx** config that uses your new certs.

```
bash labzero/sslConfig.sh
```

### Check out your SSL setup:

You can use this tool to try it out:

[SSL Labs](https://www.ssllabs.com/ssltest/)


### Automate cert renewals with cron

Once you have it tested and working, set a Cron Job to auto renew your cert and restart Nginx every Friday night. First, copy my timeStamp script from labzero so your cron tasks will have timestamps:

```
cp /root/labzero/timeStamp.sh /root
```

Then add the update and restart to your **root** cronttab:

```
# Renew certbot certs and restart nginx every friday eveneing
0 20 * * 5 certbot renew -n 2>&1 | /root/timeStamp.sh >> /root/certbot.log
0 21 * * 5 /etc/init.d/nginx restart 2>&1 | /root/timeStamp.sh >> /root/certbot.log
```