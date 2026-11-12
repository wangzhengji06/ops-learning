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
