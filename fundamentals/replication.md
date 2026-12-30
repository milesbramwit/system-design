# Replication

## What is it?

Replication involves maintaining copies of the same data on multiple servers. This improves availability, fault tolerance, and potentially read throughput.

Sharding distributes different pieces of data across servers; replication stores copies of the same data. The two are often used together.

## Leader-Follower Replication

A common approach is to have a primary (leader) that accepts writes and one or more replicas (followers) that receive the primary's updates.

```mermaid
flowchart LR
    A[Application] -->|Writes| P[(Primary)]
    P -->|Replicate writes| R1[(Replica 1)]
    P -->|Replicate writes| R2[(Replica 2)]
    A -.->|Reads| R1
    A -.->|Reads| R2
```

Reads can be distributed among replicas if the application can tolerate any replication lag.

## Synchronous vs. Asynchronous Replication

| | Synchronous | Asynchronous |
| --- | --- | --- |
| Write acknowledgment | Wait for the required replicas | Acknowledge without waiting for replicas |
| Write latency | Higher | Lower |
| Data loss during failover | Lower risk for acknowledged writes, depending on the durability and failover protocol | Recent acknowledged writes may be lost |
| Availability | Writes may block if required replicas are unreachable | Primary can continue writing while replicas are behind |

## Replication Lag

With asynchronous replication, a replica might not have received the latest write.

For example, a user updates their profile and immediately reads it from a replica. They might receive the old profile even though the update was successful.

If read-your-writes consistency is required, we can route those reads to the primary or ensure the replica has caught up before reading from it.

## Failover

If the primary becomes unavailable, a replica can be promoted to become the new primary.

The system needs to handle:

- Detecting the primary's failure.
- Selecting and promoting an appropriate replica.
- Redirecting traffic to the new primary.
- Preventing the old primary from continuing to accept writes (split brain).

Having replicas does not guarantee zero downtime or zero data loss.

## Example

In the [rate limiter design](../designs/foundational/rate-limiter/README.md), each Redis primary has a replica. If a primary fails, Redis Cluster can promote its replica.

Since replication is asynchronous, some recent token consumption may be lost during failover. This could temporarily allow a client to exceed their rate limit, which is acceptable for ordinary endpoints in our design.
