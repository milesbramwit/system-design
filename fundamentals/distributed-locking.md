# Distributed Locking

## What is it?

A distributed lock coordinates access to a shared resource across multiple application instances. Only the owner of the lock should be allowed to perform the protected operation.

A normal in-memory mutex only works within a process. If we have multiple servers, they need to coordinate through a shared system.

## Redis Locks

One way to implement a distributed lock is to use Redis:

```redis
SET resource:123:lock owner-456 NX EX 30
```

- `NX`: Set the key only if it does not already exist.
- `EX`: Set the key's expiration in seconds.
- `owner-456`: A unique identifier for this acquisition of the lock.

Because this is an atomic operation, two servers cannot acquire the same key at the same time on the same Redis primary.

```mermaid
sequenceDiagram
    participant A as Server A
    participant B as Server B
    participant R as Redis
    A->>R: SET lock owner-A NX EX 30
    R-->>A: OK
    B->>R: SET lock owner-B NX EX 30
    R-->>B: Not acquired
    Note over A: Perform protected operation
    A->>R: Release lock if still owner-A
```

## Releasing the Lock

We should not simply delete the key. Our lock could have expired, and another server may have acquired it in the meantime.

Use a Lua script to verify ownership and delete the lock atomically:

```lua
if redis.call("GET", KEYS[1]) == ARGV[1] then
    return redis.call("DEL", KEYS[1])
end
return 0
```

## Failure Scenarios

- If a server crashes, the TTL eventually releases its lock.
- If an operation takes longer than the TTL, another server may acquire the lock while the original server is still working.
- Asynchronous Redis replication can lose a lock during failover.

For operations that require strict correctness, we need an additional safeguard. For example, the database can enforce a conditional update, or the underlying resource can reject writes with outdated fencing tokens (monotonically increasing lock generation numbers).

## Alternatives

- **Database row locks:** Lock a row for the duration of a database transaction.
- **Optimistic locking:** Use a version number or conditional update to detect conflicts rather than holding a lock.
- **Consensus-based coordination:** Use systems such as etcd or ZooKeeper for coordination when stronger guarantees are required.

## Example

In the [Ticketmaster design](../designs/ticketmaster.md), a Redis lock with a 10-minute TTL can reduce competing reservation attempts. PostgreSQL still enforces valid reservation ownership and prevents double booking if that lock expires or disappears.
