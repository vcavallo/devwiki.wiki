taken from [gorails](https://gorails.com/guides/rotating-rails-production-logs-with-logrotate)

## Set up logrotate for Rails

### set up configuration

edit `/etc/logrotate.conf`  
create a config block that matches your log files in the proper location (below
works for some capistrano setups):

```
/home/deploy/APPNAME/shared/log/*.log {
  daily
  missingok
  rotate 7
  compress
  delaycompress
  notifempty
  copytruncate
}
```

explanation of above configs:

- **daily** – Rotate the log files each day. You can also use weekly or monthly here instead.
- **missingok** – If the log file doesn’t exist, ignore it
- **rotate** 7 – Only keep 7 days of logs around
- **compress** – GZip the log file on rotation
- **delaycompress** – Rotate the file one day, then compress it the next day so we can be sure that it won’t interfere with the Rails server
- **notifempty** – Don’t rotate the file if the logs are empty
- **copytruncate** – Copy the log file and then empties it. This makes sure that the log file Rails is writing to always exists so you won’t get problems because the file does not actually change. If you don’t use this, you would need to restart your Rails application each time.

### test it

run it twice to make sure the delayed compression happens:

`sudo /usr/sbin/logrotate -f /etc/logrotate.conf` x 2

look for `LOGNAME.log.2.gz` in the `/log` folder
