Redis is in the family of databases called **key-value stores**.

## Basics

Create, read, test, and delete the value:

```
SET server:name "tux1"

GET server:name

EXISTS server:name

DEL server:name
```

Increment and decrement the value:

```
INCR counter
INCRBY counter 100

DECR counter
DECRBY counter 100
```

All the Redis operations implemented by single commands are atomic.

A key can be set to expire with `EXPIRE` command, `TTL` command tests how long a key will exist:

```
SET resource:lock "Demo"
EXPIRE resource:lock 120

TTL resource:lock
```

The `-2` for the `TTL` of the key means that the key does not exist (anymore). A `-1` for the `TTL` of the key means that it will never expire.

Expiration will be reset when `SET` again. Atomically:

```
SET resource:lock "Demo" EX 120
```

It is also possible to cancel the time to live of a key removing the expire and making the key permanent again:

```
PERSIST resource:lock
TTL resource:lock
```
