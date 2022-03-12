# Installing Redis on a Raspberry Pi for caching

If you want to configure caching to speed up web apps you may want to run on your Raspberry Pi. Or, it could be that some web apps, even require caching for their stable operation.

Whatever the case may be, caching could be a life saver, when installed and configured properly.

In this article, I will show how I install Redis on my Raspberry Pis.
First of all, we need to download the latest stable release of Redis. 

Prepare to download Redis source and build it on your Raspberry Pi. It may sound spooky complicated, but it&#039;s just as simple as running 3 Linux bash commands.

First, go to your user&#039;s home directory

`cd ~`

To download Redis, the following link doesn&#039;t take a version as a parameter. Therefore, just copy and paste the command.

`wget http://download.redis.io/redis-stable.tar.gz`

Unarchive the package you&#039;ve just downloaded.

`tar xzf redis*`

Go inside the Redis folder

`cd redis*`

Now let&#039;s build Redis from sources on your Raspberry Pi with following commands.
```
sudo make
make test
sudo make install PREFIX=/usr
```


At this point, you&#039;ve compiled Redis
Now, let&#039;s install it to a folder accessible to all users
Create a directory

`sudo mkdir /etc/redis`

Install Compiled Redis there

`sudo cp redis.conf /etc/redis/`

It is time to clean-up

`cd ..`

Delete archive and folder with this command.

`sudo rm -Rf redis*`

Create a user without Home directory and without the possibility to login into your system. As you are going to run Redis as this user.

`sudo adduser --system --group --disabled-login redis --no-create-home --shell /bin/nologin --quiet`


Check the shadow file to see if Redis user were created.

`cat /etc/passwd | grep redis`

Edit the Redis configuration file to setup caching.

`sudo nano /etc/redis/redis.conf`

Use nano&#039;s CTRL+W function to search for the following entries.
some are already set. But, there are still few values to set. For example, 
* **daemonize yes** to run Redis as a Deamon. 
* **stop-writes-on-bgsave-error no**, Redis stops on failure and requires a manual restart. Using this setting Redis will not stop on failure.
* **maxmemory 70M**, RAM is limited on a RaspberryPi, so 70 Mb is enough for most of my needs. If you need more memory, adjust this setting later.

```
bind 127.0.0.1
port 6379
daemonize yes
stop-writes-on-bgsave-error no
rdbcompression yes
maxmemory 50M
maxmemory-policy allkeys-lru
```

At this point, you can create a script to run your Redis server.

Create a directory, this script will be executed from.

`sudo mkdir -p /var/run/redis`

Make Redis user the owner of this directory.

`sudo chown -R redis /var/run/redis`

Create the script.

`sudo nano /etc/init.d/redis-server`

Paste the following.

```
#! /bin/sh
### BEGIN INIT INFO
# Provides: redis-server
# Required-Start: $syslog $remote_fs
# Required-Stop: $syslog $remote_fs
# Should-Start: $local_fs
# Should-Stop: $local_fs
# Default-Start: 2 3 4 5
# Default-Stop: 0 1 6
# Short-Description: redis-server - Persistent key-value db
# Description: redis-server - Persistent key-value db
### END INIT INFO

PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin
DAEMON=/usr/bin/redis-server
DAEMON_ARGS=/etc/redis/redis.conf
NAME=redis-server
DESC=redis-server

RUNDIR=/var/run/redis
PIDFILE=$RUNDIR/redis-server.pid

test -x $DAEMON || exit 0

if [ -r /etc/default/$NAME ]
then
. /etc/default/$NAME
fi

. /lib/lsb/init-functions

set -e

case &quot;$1&quot; in
  start)
echo -n &quot;Starting $DESC: &quot;
mkdir -p $RUNDIR
touch $PIDFILE
chown redis:redis $RUNDIR $PIDFILE
chmod 755 $RUNDIR

if [ -n &quot;$ULIMIT&quot; ]
then
ulimit -n $ULIMIT
fi

if start-stop-daemon --start --quiet --umask 007 --pidfile $PIDFILE --chuid redis:redis --exec $DAEMON -- $DAEMON_ARGS
then
echo &quot;$NAME.&quot;
else
echo &quot;failed&quot;
fi
;;
  stop)
echo -n &quot;Stopping $DESC: &quot;
if start-stop-daemon --stop --retry forever/TERM/1 --quiet --oknodo --pidfile $PIDFILE --exec $DAEMON
then
echo &quot;$NAME.&quot;
else
echo &quot;failed&quot;
fi
rm -f $PIDFILE
sleep 1
;;

  restart|force-reload)
${0} stop
${0} start
;;

  status)
status_of_proc -p ${PIDFILE} ${DAEMON} ${NAME}
;;

  *)
echo &quot;Usage: /etc/init.d/$NAME {start|stop|restart|force-reload|status}&quot; &gt;&amp;2
exit 1
;;
esac

exit 0
```

Make this script executable.

`sudo chmod +x /etc/init.d/redis-server`

Add this script to be run as a command

`sudo update-rc.d redis-server defaults`

If everything set correctly, the Redis server could now be manipulated through this command

`sudo service redis-server restart`

Now you may see the results of your actions
Check the 

`redis-server -v`

Make sure it listening on **127.0.0.1**

`netstat -antp`

Make sure the Redis process is running as the **redis** user.

`ps aux | grep redis`


You may now enjoy your Redis caching server installation on your Raspberry Pi.

(Originally found [here](https://habilisbest.com/install-redis-on-your-raspberrypi): Reproduced in the wiki in case the original site goes down.)