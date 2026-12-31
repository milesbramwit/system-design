# System Design

Personal notes on system design interviews and distributed systems. These solutions are based on [HelloInterview system design material](https://www.hellointerview.com/learn/system-design/in-a-hurry/introduction), with notes largely written from the videos for my personal review.

## Designs

- [Rate limiter](designs/rate-limiter.md) — token bucket, atomic Redis updates, and sharding.
- [Ticketmaster](designs/ticketmaster.md) — ticket reservations, search indexing, and handling traffic spikes.

## Fundamentals

- [Consistent hashing](fundamentals/consistent-hashing.md) — distributes keys across servers while minimizing redistribution when nodes are added or removed.
- [Caching](fundamentals/caching.md) — reduces latency and database load by storing frequently accessed data in a faster storage layer.
- [Replication](fundamentals/replication.md) — improves availability and fault tolerance by maintaining copies of data across multiple servers.
- [Change data capture](fundamentals/change-data-capture.md) — captures database changes and propagates them to downstream systems.
- [Distributed locking](fundamentals/distributed-locking.md) — coordinates access to shared resources across multiple servers.
- [Inverted indexes](fundamentals/inverted-indexes.md) — map terms to documents for efficient full-text search.
- [Real-time communication](fundamentals/real-time-communication.md) — compares polling, long polling, SSE, and WebSockets.
