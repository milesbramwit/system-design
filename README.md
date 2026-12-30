# System Design

Personal notes on system design interviews and distributed systems. These solutions are based on [HelloInterview system design material](https://www.hellointerview.com/learn/system-design/in-a-hurry/introduction), with notes largely written from the videos for my personal review.

## Designs

- [Rate limiter](designs/rate-limiter.md) — token bucket, atomic Redis updates, and sharding.

## Fundamentals

- [Token bucket](fundamentals/token-bucket.md) — limits sustained traffic while allowing bursts.
- [Atomic updates](fundamentals/atomic-updates.md) — keeps concurrent quota checks from consuming the same state.
- [Data sharding](fundamentals/data-sharding.md) — distributes bucket state and request load across storage nodes.
