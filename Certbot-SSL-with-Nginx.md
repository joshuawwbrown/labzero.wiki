## ROOT

Everything here is meant to be run as root. You have to be in the /root directory. It is assumed that you cloned the **labzero** repo into your root directory.

### Set your domain name

Set your domain name for certbot. This is just what the labzero script package uses, 

```
echo "yourDomain.com" > domain.txt
```

### Htdocs Directory

If you don't have an app cloned yet, make a placeholder (skip this if you cloned your app into /home/zero already)

```
mkdir /home/zero/app
mkdir /home/zero/app/htdocs
echo 'zero' > app/htdocs/index.html
chown -R zero.zero /home/zero/app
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
bash labzero/installSsl.sh
```
### Automate renewals with cron

Once you are done, automate your SSL Cert renewal by adding this to your crontab with **crontab -e**:

```
0 3 * * 7 certbot renew -n --post-hook "service nginx restart" 2>&1 >> /root/certbot.log
```