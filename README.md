# System Design

Personal notes on system design interviews and distributed systems. These solutions are based on [HelloInterview system design material](https://www.hellointerview.com/learn/system-design/in-a-hurry/introduction), with notes largely written from the videos for my personal review.

## Designs

- [Rate limiter](designs/rate-limiter.md) — token bucket, atomic Redis updates, and sharding.

## Fundamentals

- [Consistent hashing](fundamentals/consistent-hashing.md) — distributes keys across servers while minimizing redistribution when nodes are added or removed.
- [Caching](fundamentals/caching.md) — reduces latency and database load by storing frequently accessed data in a faster storage layer.
- [Replication](fundamentals/replication.md) — improves availability and fault tolerance by maintaining copies of data across multiple servers.