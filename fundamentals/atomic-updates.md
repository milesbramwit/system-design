# Atomic Updates

An operation is atomic when other operations cannot observe or interleave with its partial steps. A rate-limit check must read the current bucket, calculate refills, decide whether to allow the request, and save the new state as one indivisible operation.

If two gateways read the same remaining token separately, both may allow a request and overwrite the state. Running the check and update together in a Redis Lua script avoids that race on the primary handling the key. Atomicity does not by itself guarantee that recent state survives a failover; asynchronous replication can lose recent writes.

See the race condition and Lua script in the [rate limiter design](../designs/rate-limiter.md).
