# Quick Summary and cheat sheet for PM2

PM2 is a nodejs process manager that works like upstart or systemd. But it's easier to use, has nice logging, and it can run in user space. it also provides sophisticated interprocess communication that allows your PM2 controlled daemons to communicate with each other.

Home page: [http://pm2.keymetrics.io/docs/usage/log-management/](http://pm2.keymetrics.io/docs/usage/log-management/)

### Installing pm2

If you used the labzero dev tools setup scripts, pm2 is already installed. But here's the best way to install it and set it to start at startup (assumes you have npm installed).

```
npm install pm2@latest -g
pm2 unstartup
pm2 startup ubuntu -u zero --hp /home/zero
```

### Starting production daemons

For combined logs:

```
pm2 start foo.js --merge-logs
```

Adding timestamps:

```
pm2 start foo.js --merge-logs --log-date-format="YYYY-MM-DD HH:mm:ss"
```

## Log Rotation

To set up log rotation, you can do something like this:

`sudo pm2 logrotate -u zero`

This will create a config file called:

`/etc/logrotate.d/pm2-zero`

Then edit the file to look like this:

```
/home/zero/.pm2/pm2.log /home/zero/.pm2/logs/*.log {
        su zero zero
        rotate -1
        size 10M
        maxage 400
        missingok
        notifempty
        nocompress
        copytruncate
        dateext
        create 0640 zero zero
        olddir /home/zero/.pm2/logs/old
        createolddir 0750 zero zero
}
```