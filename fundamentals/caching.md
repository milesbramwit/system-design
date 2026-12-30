# Caching

## What is it?

Caching involves storing frequently accessed data in a faster storage layer so that requests do not always need to access the original data source.

For example, we can store frequently requested user profiles in Redis instead of querying a database for every request.

## Cache-Aside

The application is responsible for reading from and writing to the cache.

1. Check the cache for the requested key.
2. If the key exists (cache hit), return the cached value.
3. Otherwise (cache miss), read from the database, populate the cache, and return the result.

```mermaid
sequenceDiagram
    participant A as Application
    participant C as Cache
    participant D as Database
    A->>C: Get key
    alt Cache hit
        C-->>A: Cached value
    else Cache miss
        C-->>A: Not found
        A->>D: Read key
        D-->>A: Value
        A->>C: Set key with TTL
    end
```

## Other Caching Strategies

| Strategy | How it works |
| --- | --- |
| Read-through | The cache retrieves missing data from the database rather than having the application handle misses. |
| Write-through | Writes go through the cache to the underlying store before being acknowledged. |
| Write-back | Writes are acknowledged by the cache and persisted to the underlying store asynchronously. This reduces write latency but risks losing unflushed writes. |

## Expiration and Eviction

- **TTL:** Remove a key after a specified amount of time, regardless of whether the cache is full.
- **LRU:** Evict the least recently used key when space is needed.
- **LFU:** Evict the least frequently used key when space is needed.

## Cache Invalidation

When data changes in the database, the cached copy may become stale. A common approach with cache-aside is to update the database and invalidate the corresponding cache key.

This does not guarantee strong consistency, since concurrent reads can repopulate the cache with stale data. TTLs help bound how long stale entries typically remain.

## Cache Stampede

If a popular key expires, many requests may simultaneously miss the cache and query the database.

We can mitigate this by allowing only one request to refresh the key (request coalescing). Adding randomness to TTLs also prevents large groups of keys from expiring at the same time.

## Example

In the [rate limiter design](../designs/foundational/rate-limiter/README.md), each API gateway holds a local cache of rate-limiting rules, avoiding an external configuration lookup on every request.

Redis also stores the token buckets. Unlike a typical cache-aside setup, Redis is the active source of truth for bucket state, not just a cached copy of a database record.
