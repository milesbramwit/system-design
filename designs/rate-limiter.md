# Design a Rate Limiter

## Functional Requirements

- Identify clients by user ID, IP address, or API key.
- Limit requests based on configurable rules.
- Return the appropriate response headers and error codes.

## Scale

- 100 million daily active users.
- 1 million requests per second at peak.

## Non-Functional Requirements

- **Availability > consistency:** I'd rather the rate limiter remain available than always enforce the latest rules.
- **Low latency:** Rate-limit checks should add less than 10 ms of latency.
- **Atomicity:** Concurrent requests should not be able to consume the same token.

## Core Entities

- **Request**
- **Client:** User ID, IP address, API key ID.
- **Rule:** Rate limit (e.g., 100 requests per second), burst capacity, applicable endpoint or client type.

## System Interface

```typescript
isRequestAllowed(clientId: string, ruleId: string): {
    passes: boolean;
    remaining: number;
    resetTime: number;
}
```

The function checks whether a request is allowed and updates the client's quota if it is.

## High-Level Design

```mermaid
flowchart LR
    C[Client] <-->|API requests and responses, including HTTP 429| G

    subgraph Gateway[API Gateway Tier]
        G[Gateway Instances]
        R[Rate Limiter]
        L[In-Memory Rules]
        G <--> R
        R -->|Resolve rule| L
    end

    subgraph Control[Configuration Control Plane]
        E[(etcd or ZooKeeper)]
    end
    E -.->|Watch rule changes| L

    G <-->|Allowed traffic| S1[Microservice 1]
    G <-->|Allowed traffic| S2[Microservice 2]
    G <-->|Allowed traffic| S3[Microservice 3]

    subgraph Redis[Redis Cluster]
        P[(Primary Shards)]
        F[(Replica per Primary)]
        P -.->|Asynchronous replication| F
    end
    R <-->|Atomic token bucket check| P
```

### Where should the rate limiter live?

I would place the rate limiter on the API gateway. This allows us to reject requests before they reach our microservices without introducing another service or network hop.

The downside is that the gateway may have less context about the user (e.g., whether the user is premium). We would need to make this information available through verified authentication claims or other trusted metadata.

For authenticated requests, we can identify clients by their user ID or API key. For unauthenticated requests, we can use their IP address.

### Rate-Limiting Algorithms

Each Python example represents the state of a single client under a single rule. Timestamps are in seconds and arrive in chronological order.

#### 1. Fixed Window Counter

Each client gets a fixed number of requests per window. When the window ends, the counter resets.

The main issue is the boundary problem. If the limit is 100 requests per second, a user could make 100 requests at the end of one window and another 100 at the start of the next. A user can also exhaust their entire quota early in a window and have to wait for the next one.

```python
class FixedWindowCounter:
    def __init__(self, limit: int, window_seconds: float):
        self.limit = limit
        self.window_seconds = window_seconds
        self.window = None
        self.count = 0

    def allow(self, now: float) -> bool:
        current_window = int(now // self.window_seconds)

        if current_window != self.window:
            self.window = current_window
            self.count = 0

        if self.count >= self.limit:
            return False

        self.count += 1
        return True
```

- Time: O(1) per request
- Space: O(1) per client-rule pair

#### 2. Sliding Window Log

Keep track of every accepted request within the last X seconds. On each request, remove expired timestamps and check how many remain.

We could use a min-heap, but since timestamps arrive in order, a deque is more efficient. This eliminates the boundary problem but requires substantially more memory.

```python
from collections import deque


class SlidingWindowLog:
    def __init__(self, limit: int, window_seconds: float):
        self.limit = limit
        self.window_seconds = window_seconds
        self.requests = deque()

    def allow(self, now: float) -> bool:
        cutoff = now - self.window_seconds

        while self.requests and self.requests[0] <= cutoff:
            self.requests.popleft()

        if len(self.requests) >= self.limit:
            return False

        self.requests.append(now)
        return True
```

- Time: O(1) amortized per request
- Space: O(limit) per client-rule pair

#### 3. Sliding Window Counter

Maintain a count for the current and previous windows. Estimate how many requests fall within the sliding window based on how far we are through the current window.

```text
estimated_count = current_count + previous_count * (1 - elapsed_fraction)
```

For example, if we're 25% through the current window, the previous window had 80 requests, and the current window has 20, the estimated count is 80.

```python
class SlidingWindowCounter:
    def __init__(self, limit: int, window_seconds: float):
        self.limit = limit
        self.window_seconds = window_seconds
        self.window = None
        self.previous_count = 0
        self.current_count = 0

    def allow(self, now: float) -> bool:
        current_window = int(now // self.window_seconds)

        if self.window is None or current_window != self.window:
            if self.window is not None and current_window == self.window + 1:
                self.previous_count = self.current_count
            else:
                self.previous_count = 0

            self.current_count = 0
            self.window = current_window

        elapsed_fraction = (now % self.window_seconds) / self.window_seconds
        estimated_count = (
            self.current_count
            + self.previous_count * (1 - elapsed_fraction)
        )

        if estimated_count + 1 > self.limit:
            return False

        self.current_count += 1
        return True
```

- Time: O(1) per request
- Space: O(1) per client-rule pair

This uses less memory than the sliding window log, but the count is an estimate.

#### 4. Token Bucket (Selected Approach)

Each client has a bucket with a maximum capacity and a refill rate. Every request consumes one token. If the bucket is empty, reject the request.

Rather than having a background process refill every bucket, we calculate how many tokens should have been added since the last request.

```python
class TokenBucket:
    def __init__(self, capacity: int, refill_rate: float, now: float):
        self.capacity = capacity
        self.refill_rate = refill_rate  # Tokens per second
        self.tokens = float(capacity)
        self.last_refill = now

    def allow(self, now: float) -> bool:
        elapsed = now - self.last_refill
        self.tokens = min(
            self.capacity,
            self.tokens + elapsed * self.refill_rate,
        )
        self.last_refill = now

        if self.tokens < 1:
            return False

        self.tokens -= 1
        return True
```

- Time: O(1) per request
- Space: O(1) per client-rule pair

I would use the token bucket because it is memory-efficient and allows short bursts while limiting sustained traffic. Note that this does not guarantee a strict rolling limit: a client can spend its accumulated tokens and newly refilled tokens within the same second.

### Where do we store the token bucket?

Use Redis as a shared in-memory store. If each gateway maintained its own buckets, clients could exceed their limits by sending requests to different gateways.

Each client-rule pair has a Redis hash containing the token count and last refill time.

```redis
HMGET rl:{user:123}:rule-1 tokens last_refill_ms
```

**Request flow:**

1. A request comes into the API gateway.
2. The gateway identifies the client and relevant rule.
3. Redis reads the token count and last refill time using `HMGET`.
4. We calculate the refilled token count and determine whether the request passes.
5. Redis updates the bucket and returns the result.
6. The gateway forwards the request or immediately returns an error.

Set a TTL on inactive buckets so they do not remain in memory indefinitely. Once a bucket would have fully refilled, its state can safely expire.

### Race Conditions

Reading and writing Redis separately introduces a race condition. Two gateways could read the same remaining token and both allow their requests.

```mermaid
sequenceDiagram
    participant A as Gateway A
    participant B as Gateway B
    participant R as Redis
    A->>R: HMGET bucket
    R-->>A: 1 token
    B->>R: HMGET bucket
    R-->>B: 1 token
    A->>R: HSET tokens 0
    B->>R: HSET tokens 0
    Note over A,B: Both requests passed using the same token
```

We can use a **Lua script** to perform the read, calculation, and write atomically inside Redis. No other operation can run between them on the same primary. This also reduces the number of network round trips to one.

```lua
-- KEYS[1]: bucket key
-- ARGV[1]: capacity (whole tokens, >= 1)
-- ARGV[2]: refill rate (tokens per second, > 0)

local key = KEYS[1]
local capacity = tonumber(ARGV[1])
local rate = tonumber(ARGV[2])

if not capacity or not rate or capacity < 1 or rate <= 0 then
    return redis.error_reply("invalid bucket configuration")
end

local time = redis.call("TIME")
local now = tonumber(time[1]) * 1000
    + math.floor(tonumber(time[2]) / 1000)

local state = redis.call("HMGET", key, "tokens", "last_refill_ms")
local tokens = tonumber(state[1]) or capacity
local last_refill = tonumber(state[2]) or now

-- Avoid double-refilling if the server clock moves backwards.
local effective_now = math.max(now, last_refill)
local elapsed = (effective_now - last_refill) / 1000
tokens = math.min(capacity, tokens + elapsed * rate)

local allowed = 0
local retry_after = 0

if tokens >= 1 then
    tokens = tokens - 1
    allowed = 1
else
    retry_after = math.ceil(
        (effective_now - now) / 1000 + (1 - tokens) / rate
    )
end

-- Expire idle state after a full refill interval.
local ttl_ms = math.max(1, math.ceil(
    (effective_now - now) + capacity / rate * 1000
))

redis.call("HSET", key,
    "tokens", tostring(tokens),
    "last_refill_ms", effective_now)
redis.call("PEXPIRE", key, ttl_ms)

local reset_time = math.ceil(
    effective_now / 1000 + (capacity - tokens) / rate
)

return {allowed, math.floor(tokens), reset_time, retry_after}
```

The script returns whether the request passed, the number of whole tokens remaining, the estimated full-refill timestamp, and how long the client should wait before retrying.

### Return Values

We fail fast rather than queueing requests. When a client exceeds its rate limit, return HTTP `429 Too Many Requests`.

| Header | Description |
| --- | --- |
| `X-RateLimit-Limit` | Maximum quota (bucket capacity for our design). |
| `X-RateLimit-Remaining` | Number of tokens currently available for requests. |
| `X-RateLimit-Reset` | Unix timestamp when the bucket is expected to be full again, assuming no additional requests. |
| `Retry-After` | Estimated number of seconds a rejected client should wait before retrying, rounded up. |

## Deep Dives

### Scalability

Assume a Redis primary can handle 100,000 simple operations per second. Each rate-limit check requires a read and a write.

```text
100,000 / 2 = 50,000 checks per second per shard
1,000,000 / 50,000 = 20 primary shards
```

We need roughly 20 Redis primary shards under these assumptions, plus additional capacity for headroom. This is a rough estimate; we'd benchmark the actual Lua script to determine throughput.

We could shard based on client ID using consistent hashing. Alternatively, we can use **Redis Cluster**, which provides built-in sharding through hash slots. I would use Redis Cluster rather than implementing sharding ourselves.

### High Availability

What happens if Redis is unavailable?

- **Fail open:** Continue allowing requests. Prioritizes availability, but users may temporarily exceed their rate limits.
- **Fail closed:** Reject requests until Redis is available. Protects the system, but legitimate users may be blocked.

I would generally fail open for ordinary APIs, but fail closed for sensitive endpoints like authentication.

We can also configure a replica for each Redis primary across availability zones. If a primary fails, Redis Cluster can promote a replica. Since replication is asynchronous, some recent token updates may be lost during failover. Rate-limit checks still run on the primary because they require both a read and a write.

### Low Latency

Use connection pooling between the API gateway and Redis rather than creating a new TCP connection for each request. Keep gateways and Redis in the same region and use a single Lua script to minimize network round trips.

### Dynamic Rules

We could store the rules in a database or Redis, but we don't want to fetch them over the network for every request.

I would use **etcd (or ZooKeeper)** to store the rules and cache them in memory on each API gateway. The gateways watch for changes and update their local rules as they receive them.

```mermaid
flowchart LR
    A[Rule Update] --> E[(etcd)]
    E -->|Watch updates| G1[Gateway 1: Cached Rules]
    E -->|Watch updates| G2[Gateway 2: Cached Rules]
    E -->|Watch updates| G3[Gateway 3: Cached Rules]
```

If etcd becomes unavailable, the gateways can continue using their last known rules. Rule updates may take a short time to propagate to all gateways, which is acceptable given our availability requirement.
