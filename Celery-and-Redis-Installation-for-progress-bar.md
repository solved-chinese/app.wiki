1. Install and start Redis
``` shell script
sudo apt install redis
redis-server --daemonize yes
```

2. (needs sudo) create file `/etc/init.d/celeryd` with content copied from <https://raw.githubusercontent.com/celery/celery/master/extra/generic-init.d/celeryd>, also set permissions like this:
```
sudo chmod 755 /etc/init.d/celeryd
sudo chown root:root /etc/init.d/celeryd
```

3. (needs sudo) create file `/etc/default/celeryd` with this content:
```
CELERYD_NODES="worker1"
CELERY_BIN="/home/chenyx/.conda/envs/jiezi/bin/celery" # find out with command "which celery" with your conda env activated
CELERY_APP="jiezi"
CELERYD_CHDIR="/home/chenyx/jiezi" # change to the path of your project root folder
CELERYD_OPTS="--concurrency=1"
CELERYD_LOG_FILE="/var/log/celery/%n%I.log"
CELERYD_PID_FILE="/var/run/celery/%n.pid"
CELERYD_USER="chenyx" # change to your user running django server, while it is recommended to use a separate user, doing such creates tons of permission errors
CELERYD_GROUP="chenyx" # same as last line
CELERY_CREATE_DIRS=1
```

4. create the log file folders, and make them writable  
*if you encounter [Errno 13] Permission denied in progress bar, check this step, also check your media folder is writable to other users*
``` shell script
sudo mkdir /var/log/celery/
sudo mkdir /var/run/celery/
sudo chmod 777 /var/log/celery/
sudo chmod 777 /var/run/celery/
```

5. start celeryd
``` shell script
sudo /etc/init.d/celeryd start # may change start to stop/restart
```
