# What is this?

This is **not** a general guide to using CertBot! This is a guide to my streamlined certbot setup, which is meant for Ubuntu 16.04.x. To use this, you need to clone the labzero repo into /root as explained in [How to use LabZero](https://github.com/joshuawwbrown/labzero/wiki/How-to-use-LabZero:-Ubuntu-16.04-Quick-Setup)

### Root

Everything here is meant to be run as root. You have to be in the /root directory. It is assumed that you cloned the **labzero** repo into your root directory

### Set your domain name

Set your domain name for certbot. This is just what the labzero script package uses, 

```
echo "yourDomain.com" > domain.txt
```

### Htdocs Directory

If you don't have an app cloned yet, make a placeholder (skip this if you cloned your app into /home/zero already)

```
bash labzero/htdocsTemp.sh
```

### Install CertBot:

```
bash labzero/certbot.sh
```
### Check your domain and nginx

Make sure your domain resolves and you see 'zero'

### Run CertBot

Run certbot to grab your new SSL cert:

```
certbot certonly --webroot -w /home/zero/app/htdocs -d $(domain.txt)
```
### Update your nginx config

Install a new SSL friendly Nginx config:

```
bash labzero/sslConfig.sh
```
### Automate renewals with cron

Once you are done, automate your SSL Cert renewal by adding this to your crontab with **crontab -e**:

```
0 3 * * 7 certbot renew -n --post-hook "service nginx restart" 2>&1 >> /root/certbot.log
```