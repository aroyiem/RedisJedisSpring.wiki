How to install redis on mac?

Grab the latest stable version of redis from 
https://redis.io/download

Below package gets downloaded
redis-3.2.6.tar.gz

Move this package to a desired folder.

Untar the zipped file.

>tar xvzf redis-stable.tar.gz
>make test
>make

After the compilation redis /src directory is filled with different executable files.

redis-server is the Redis Server itself.
redis-sentinel is the Redis Sentinel executable (monitoring and failover).
redis-cli is the command line interface utility to talk with Redis.
redis-benchmark is used to check Redis performances.
redis-check-aof and redis-check-dump are useful in the rare event of corrupted data files.


Starting Redis
----------------------
The simplest way to start the Redis server is just executing the redis-server binary without any argument.
>redis-server


Check if Redis is working
--------------------------------
>redis-cli
127.0.0.1:6379> ping
PONG

127.0.0.1:6379> set key value
OK
127.0.0.1:6379> get key
"value"


Installing Redis more properly
------------------------------------
Copy below directory to this path.

>sudo cp src/redis-server /usr/local/bin/
>sudo cp src/redis-cli /usr/local/bin/

Or just using 
>sudo make install

Create a directory where to store your Redis config files and your data:

>sudo mkdir /etc/redis
>sudo mkdir /var/redis

Copy the init script that you'll find in the Redis distribution under the utils directory into /etc/init.d. We suggest calling it with the name of the port where you are running this instance of Redis. For example:

>sudo cp utils/redis_init_script /etc/init.d/redis_6379

Edit the init script.

>sudo vi /etc/init.d/redis_6379

Make sure to modify REDISPORT accordingly to the port you are using. Both the pid file path and the configuration file name depend on the port number.


Copy the template configuration file you'll find in the root directory of the Redis distribution into /etc/redis/ using the port number as name, for instance:

>sudo cp redis.conf /etc/redis/6379.conf

Create a directory inside /var/redis that will work as data and working directory for this Redis instance:

>sudo mkdir /var/redis/6379

Edit the configuration file, making sure to perform the following changes:

1. Set daemonize to yes (by default it is set to no).
2. Set the pidfile to /var/run/redis_6379.pid (modify the port if needed).
3. Change the port accordingly. In our example it is not needed as the default port is already 6379.
4. Set your preferred loglevel.
5. Set the logfile to /var/log/redis_6379.log
6. Set the dir to /var/redis/6379 (very important step!)


Run the below command.

>sudo wget -O /etc/init.d/redis-server https://gist.github.com/lsbardel/257298/raw/d48b84d89289df39eaddc53f1e9a918f776b3074/redis-server-for-init.d-startup --no-check-certificate

>chmod 755 /etc/init.d/redis-server

N.B.
This step is required only for linux/unix system.
In DEBIAN, when we want to add new start up item, we create new script file in /etc/init.d and using update-rc.d to add it. But in Mac OSX, there is not /etc/init.d and update-rc.d anymore.

>update-rc.d redis-server defaults

You are done! Now you can try running your instance with:

>sudo /etc/init.d/redis_6379 start

How to chek redis is running or not?

>redis-cli
Could not connect to Redis at 127.0.0.1:6379: Connection refused