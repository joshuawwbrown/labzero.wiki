If you don't have an app cloned yet, make a placeholder:

```
mkdir /home/zero/app
mkdir /home/zero/app/htdocs
echo 'zero' > app/htdocs/index.html
chown -R zero.zero /home/zero/app
```

Next, get your environment ready:

```
bash labzero/certbot.sh
```

Make sure your domain resolves and you see 'zero'

Next, set your domain name for certbot:

echo "yourDomain.com" > domain.txt

```
certbot certonly --webroot -w /home/zero/app/htdocs -d $(domain.txt)
```

And install a new SSL friendly Nginx config:

```
bash labzero/installSsl.sh
```
