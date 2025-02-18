# Log Rotation

I prefer the builtin Ubuntu log utility. You can init it from pm2 if you have pm2 installed globally. To set up automatic log rotation, you can do something like this:

`sudo pm2 logrotate -u zero`

This will create a config file called:

`/etc/logrotate.d/pm2-zero`

Then replace the contents of that file with this:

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

Explanation:

```
  su zero zero  (run as the zero user and group. replace with your user name)
  rotate -1  (don't rename old files 1, 2, 3, etc)
  size 10M  (rotate files when they hit 10M)
  maxage 400  (delete files when they are 400 days old)
  missingok  (fail silently if the log is missing)
  notifempty  (Do not rotate the log if it is empty)
  nocompress  (Do not use compression)
  copytruncate  (Truncate the original log file to zero size in place after creating a copy)
  dateext  (append a date stamp to the log files)
  create 0640 zero zero  (creation permissions for archived logfiles)
  olddir /home/zero/.pm2/logs/old  (directory for previous log files)
  createolddir 0750 zero zero  (auto create the 
```

To test your config file without actually rotating any logs, you can do this:

`logrotate /etc/logrotate.d/pm2-zero --debug`

And you can manually trigger logrotate like:

`logrotate /etc/logrotate.d/pm2-zero`

Here are the full docs for logrotate:

[logrotate Man Page](https://manpages.ubuntu.com/manpages/noble/man8/logrotate.8.html)

