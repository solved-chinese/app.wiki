Install Redis (for celery progress bar)
https://pythad.github.io/articles/2016-12/how-to-run-celery-as-a-daemon-in-production
``` shell script
sudo apt-get install redis
sudo groupadd celery
sudo useradd -g celery celery
```
`sudo vi /etc/init.d/celeryd` create this file with the content copied from https://raw.githubusercontent.com/celery/celery/master/extra/generic-init.d/celeryd
`sudo vi /etc/default/celeryd`
```
CELERYD_NODES="jiezi_celery_node"
CELERY_BIN="/home/chenyx/miniconda3/envs/jiezi/bin/celery"
CELERY_APP="jiezi"
CELERYD_CHDIR="/media/share/jiezi/"
CELERYD_OPTS="--concurrency=1"
CELERYD_LOG_FILE="/var/log/celery/%n%I.log"
CELERYD_PID_FILE="/var/run/celery/%n.pid"
CELERYD_USER="celery"
CELERYD_GROUP="celery"
CELERY_CREATE_DIRS=1
sudo chown celery:celery /var/log/celery
sudo chown celery:celery /var/run/celery
sudo /etc/init.d/celeryd start
```