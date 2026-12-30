# Consistent Hashing

## What is it?

Consistent hashing is a way to distribute keys across multiple servers while minimizing how many keys need to move when servers are added or removed.

## Why not use modulo hashing?

A simple way to assign a key to a server is:

```python
server = hash(key) % num_servers
```

In practice, use a stable hash function shared by all servers; Python’s built-in string hash can vary between processes.

The issue is that changing the number of servers changes the mapping for a large proportion of keys. This is especially problematic for distributed caches, where it can cause a large number of cache misses.

## How consistent hashing works

1. Hash each server onto a circular hash space (a hash ring).
2. Hash each key onto the same ring.
3. Move clockwise from the key until reaching the first server. That server owns the key.
4. If we reach the end of the ring, wrap around to the beginning.

```mermaid
flowchart LR
    A["Server A (10)"] --> K1["Key X (30)"]
    K1 --> B["Server B (40)"]
    B --> K2["Key Y (55)"]
    K2 --> C["Server C (70)"]
    C --> K3["Key Z (90)"]
    K3 --> A
```

In this example, key X belongs to B, key Y belongs to C, and key Z wraps around to A.

If we add a new server D at position 60, only the keys between B and D (including key Y) move to D. Everything else stays where it was.

With N servers and an even hash distribution, adding one server moves roughly 1/(N+1) of the keys on average.

## Virtual Nodes

The problem with placing each server on the ring only once is that servers may own very different-sized portions of the ring.

Instead, hash each server multiple times using different virtual node IDs. Each virtual node maps back to the same physical server. This distributes the keys more evenly and allows larger servers to be assigned more virtual nodes.

With V total virtual nodes, finding the responsible server takes O(log V) using binary search over a sorted list of hash positions.

## Trade-offs

- Makes horizontal scaling easier by minimizing key movement.
- Virtual nodes improve distribution but require maintaining additional routing metadata.
- Does not solve individual hot keys, since all requests for the same key still map to the same server.
- The ring determines where keys belong, but migrating existing data is a separate responsibility.

## Example

In the [rate limiter design](../designs/foundational/rate-limiter/README.md), we could use consistent hashing to determine which Redis server stores a client's token bucket.

Redis Cluster provides an alternative through built-in hash-slot-based sharding; it does not use a consistent hashing ring.
