# What is this?

This is **not** a general guide to using CertBot! This is a guide to my manual certbot setup, which is meant for Ubuntu 16.04.x. To use this, you need to clone the labzero repo into /root as explained in [Ubuntu-16.04-Quick-Setup](Ubuntu-16.04-Quick-Setup)

### Root

Everything here is meant to be run as root. You have to be in the /root directory. It is assumed that you cloned the **labzero** repo into your root directory

### Htdocs Directory

You need to have NGINX or Apache running and you need to know the path to your HTDOCS directory.

### Domain

Your domain needs to be pointed at your server. Make sure you can see your index page of your domain in the browser.

### Install certbot

The basic setup script **now includes certbot install**, but in case you ran an older version, you can re-install it like this:

```
sudo snap install core
sudo snap refresh core
sudo apt remove certbot
sudo snap install --classic certbot
sudo ln -s /snap/bin/certbot /usr/bin/certbot

cp /root/labzero/dhparam.pem /etc/ssl/dhparam.pem
```
### Get a cert

To get your cert, you need to invoke certbot with your domain name and the path to your htdocs (change this path and the domain name before running this command):

```
certbot certonly --webroot -w /home/zero/app/htdocs -d $(YOURDOMAIN.txt)
```

### Set up your nginx or apache config:

Here's a sample nginx config. Make sure you change "MYDOMAIN.com" to your actual domain name.

[Nginx SSL Config](https://github.com/joshuawwbrown/labzero/blob/master/nginxDefaultSsl)

Test and restart your nginx config:

```
nginx -t
service nginx restart
```
### Automate cert renewals with cron

Once you have it tested and working, set a Cron Job to auto renew your cert and restart Nginx every Friday night. First, copy my timeStamp script from labzero so your cron tasks will have timestamps:

```
cp /root/labzero/timeStamp.sh /root
```

Then add the update and restart to your **root** cronttab:

```
# Renew certbot certs and restart nginx every friday evening
0 20 * * 5 certbot renew -n 2>&1 | /root/timeStamp.sh >> /root/certbot.log
0 21 * * 5 /etc/init.d/nginx restart 2>&1 | /root/timeStamp.sh >> /root/certbot.log
```