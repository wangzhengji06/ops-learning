## Definition of Nosql

Nosql means not only sql. It can store not only relational data. Like MongoDB can store json. Redis can store key-value pair.

## Theory of CAP

Consistency, Availablity and Partiion tolerance cannot be achieved at the same time. Normally P must be satisifed in distributed system, so normally people choose between consistency and availability.

## Redis Introduction

Purely based on memory. To make sure that the data is not lost, it has RDB solution to make the data persistent.
Redis is singled-process. Only one main thread is handling the request at one time. Other threads are used for other purposes. Due to its fast handling speed, the main bottleneck is in the http request part. So there is a realization called pipeline that will stack the requests and handle them in batch.

The scenarios are as follows

1. Serve as cache layer for relational sql database to improve performance
2. Become the session share layer.
3. Use as a lock for distributed system (it is single thread)
4. Rate limit

## Typical Cache layer problem

1. Thunder Hurd Problem: a lot of data is out of data in the cahce at the same time
2. Cache Penetration: miss the cache and go into database
3. Cache Breakdown: Some data is not longer in the cache
4. Cache Crash: Redis service is down

## Command

```bash
keys *
config get / set  # used for hot fix
save # used for blocking save
bgsave # used for unblocking save
```

## AOF

append mode compared to a full backup. If you directly add appenonly yes in the config, it will create accident, because AOG has higher prioritiy compared to savedb.
You have to use `config set appendonly yes` to make it work.

AOF is a much better choice than RDB because, it records everything. This is much better than RDB because RDB only saves when it reaches some standard.

```config
appendfsync everysec # sync very time if you are working on some super important business
```

### AOF Write

WHen there are too many tash inside AOF file, the parent process will fork a child process, and it will create a new more compact AOF file.

```
auto-aof-rewrite-min-size 64mb  # when the file is over 64mb it will start the cleaning.
```


## The data inside redis

### String
Main data type is string.

You can use `set hongbao 200 ex 30` to set a hongbao with value == 200, and in 30s it will expire. 


### List
Redis supports list of string. It was ordered based on insertion order. It supprts Lpush and Rpush. 

We can retrieven the elements use lrange or rpop / lpop.

### Set
sinter -> intersection sdiff -> diff sunion -> union[I
You can use sadd to add something to a set

### Sorted set
the key maintains some order.
Use zadd to add elements to sorted set.

We can use `zrange` and `zrevrange` to get different ordering, and `withScores` to also show the keys.


### hash set
HSET has key value. You can use `HGET` to get the value.


## Redis as Message Queue

### Consumer vs Producre

Many consumers listen to one channel, and the producer would put the product in the channel, the cosumer needs to fight for it.

### Publisher vs Subsriber

Publisher publish on certian channel, the subscriber will subscribe to that channel


## Replicas
* One mater mutiple slaves
* One slave can only have one master
* Data flow from master to slave
* master can read and write
* slave can only read

Use `replica of xxxx 6479` to become the slave node. Use `replica of no one` to cancel the slave status.

It is suggested that the replicas and master has the same password, because from user's perspective, he is accessing the same service.

The replicas identify the master by masterid. When masterid changes, it will resend full resync request. However, mater service id changes everytime the service is restarted....

When the slave node servce restarted, usually it only results in partial resync. 

One thing to be notice. ACtually the master will write to a memory space, you can think of it as a circled list. When slave is disconnected, the master will write to both rdb file for a while and also always to that circled list. But when it oveflows, it will do overwrite the history data. The slave will have no choice but to do a full sync.

Antother tip is, usually we spread different redis services among different servers. One principle is to avoid putting master nodes on one server.


## Redis-Sentinel

It solves the probelm that when the master dies, the slave cannot be automatically be promoted to master. Usually redis needs odd numbers of sentinels to prevent the problem of Split-brain (majority vote). The Sentinel would keep checking whether redis master is alive, and if not, the sentinel will tell other sentinels. 

When we are only working with several servers, the most likely choice is to deploy redis-sentinel at the same server as the slave.

The reids sentinel config that need to be changed: 1. pid file location 2. log file location

The main config for the redis-sentinel is this line `sentinel monitor mymaster 10.0.0.101 6379 2` here it momitors the cluster mymaster at ip 10.0.0.101 

Hoes does client know which one is the master? The programmer will write program that connect to sentinel to ask who is the main node. It will iterate over a list of sentinels.

WHat Sentinel still failes to solve is, there is still only one node, which is the master node, that is handling the writing. What should we do?

## Redis-Cluster
Use mutiple master-slave pairs. And there is sentinel machanism such that when master goes down slave would be promoted.

The essence is that you use some hash algorithm to assign write to different part, and read also to different part. 


The command I use 

```bash
sed -i.bak -E \
  -e 's/^[[:space:]]*#?[[:space:]]*masterauth[[:space:]].*/masterauth 123456/' \
  -e 's/^[[:space:]]*#?[[:space:]]*cluster-enabled[[:space:]].*/cluster-enabled yes/' \
  -e 's/^[[:space:]]*#?[[:space:]]*cluster-config-file[[:space:]].*/cluster-config-file nodes-6379.conf/' \
  -e 's/^[[:space:]]*#?[[:space:]]*cluster-require-full-coverage[[:space:]].*/cluster-require-full-coverage no/' \
  /apps/redis/etc/redis.conf
```


Then
```bash
#redis-cli -a 123456 --cluster create 10.0.0.101:6379  
10.0.0.102:6379   10.0.0.103:6379   10.0.0.104:6379   10.0.0.105:6379  
10.0.0.106:6379 --cluster-replicas 1
```

By use the option `-c` we can connect to whatever we want

In the cluster mode, the slaves cannot do anything. It cannot read or write! The master node will both read and write. 

How do we add master-slave pair to existing cluster?
We first add the master node, move the slot to it, then add the slave node by telling its master node id.

When you delete a master-slave pair from cluster, you have to return for all the other nodes...

## Reidis Management
Redis can trasnplant data to another server, and it can also do rebalance.

LRU vs LFU: LFU abandon least visit data, LRU is time based, depends on the timepoint where the data was visited for the last time.

