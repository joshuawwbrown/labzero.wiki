# A Checklist of App Setup steps

* Provision a server (a digital ocean droplet, for example)
* Run the **labzero** setup script on the new server
* Point a domain at the server
* Create a github repository, clone it to the server, rename it **app**
* Add an **htdocs** directory under **app** with an index.html
* Install a certbot SSL cert, update the nginx config
* Add a crontab to auto-renew and restart nginx