# Data Sharding

Sharding divides a dataset across multiple storage nodes so storage and request load can grow beyond one node's capacity. A partition key determines where each record lives. For rate limiting, a key based on client and rule can keep each bucket's updates on one shard.

Sharding increases aggregate throughput, but it adds operational complexity and can create uneven load when some keys are much busier than others. Operations involving data on multiple shards also require extra coordination. A shared shard map or a storage system's built-in partitioning can manage key placement.

The [rate limiter design](../designs/rate-limiter.md) uses Redis Cluster to distribute bucket keys across primary shards.
