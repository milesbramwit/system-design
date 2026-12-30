# Token Bucket

A token bucket limits sustained request volume while allowing short bursts. The bucket holds up to a configured capacity, and tokens refill at a fixed rate. Each accepted request consumes one token; a request is rejected when none are available.

Instead of updating every bucket on a timer, calculate the refill when a request arrives: add `elapsed time × refill rate`, capped at capacity. This keeps per-client state small. A token bucket does not enforce a strict limit over every rolling time window because clients can spend stored tokens and newly refilled tokens close together.

In the [rate limiter design](../designs/rate-limiter.md), each client and rule has its own bucket.
