# Rate Limiting Notes

## 1. What rate limiting is

Rate limiting controls how many requests a client can make in a given time window.

It protects systems from:

- overload
- abuse
- bots
- accidental traffic spikes
- noisy neighbors
- runaway clients

```mermaid
flowchart LR
    C[Client request] --> R{Under limit?}
    R -- Yes --> A[Allow request]
    R -- No --> B[Reject or delay]
```

## 2. Why rate limiting matters

It helps with:

- reliability
- fairness
- cost control
- abuse prevention
- service stability during spikes

### Example

Without rate limiting, a buggy script could send 50,000 login requests per minute and overload the auth service.

With rate limiting, you can cap that client and protect the rest of the system.

## 3. What you can rate limit by

Common keys:

- user ID
- API key
- IP address
- session ID
- tenant ID
- endpoint
- device ID
- region
- combination of several dimensions

### Examples

- 100 requests per minute per user
- 1000 requests per minute per API key
- 10 password attempts per 10 minutes per IP and account pair
- 5 checkout submissions per minute per user

## 4. What actions you can take

When the limit is exceeded, you can:

- reject with HTTP 429
- queue or delay
- slow down responses
- require CAPTCHA or step up auth
- temporarily block
- degrade only expensive features

## 5. Main rate limiting algorithms

## Fixed window

Count requests in a fixed time bucket.

### Example

Limit: 100 requests per minute.

- from 10:00:00 to 10:00:59, allow 100
- at 10:01:00, counter resets

```mermaid
flowchart TD
    A[Request arrives] --> B[Find key for current minute bucket]
    B --> C[Increment counter]
    C --> D{Counter <= limit?}
    D -- Yes --> E[Allow]
    D -- No --> F[Reject]
```

### Pros

- simple
- cheap
- easy in Redis

### Cons

- bursty at window boundaries

### Boundary example

A client can send:

- 100 requests at 10:00:59
- then 100 more at 10:01:00

So effectively 200 requests in 2 seconds.

## Sliding log

Store timestamps of requests and count only those in the last rolling window.

### Example

At 10:05:30, consider requests from 10:04:30 to 10:05:30.

### Pros

- accurate
- handles boundaries better

### Cons

- more memory
- more expensive at high volume

### Example use

Login attempts or password reset requests, where accuracy matters more than raw efficiency.

## Sliding window counter

Approximate the sliding window using counters from current and previous buckets.

### Pros

- smoother than fixed window
- cheaper than sliding log

### Cons

- approximate rather than exact

## Token bucket

Tokens refill at a steady rate. Each request consumes a token.

If tokens are available, allow the request.
If not, reject or delay.

```mermaid
flowchart LR
    T[Bucket with tokens] --> U[Request arrives]
    U --> C{Token available?}
    C -- Yes --> D[Consume token and allow]
    C -- No --> E[Reject or wait]
```

### Example

Bucket size: 20
Refill rate: 5 tokens per second

This allows:

- short bursts up to 20
- long term average of 5 requests per second

### Pros

- great for burst tolerance
- common for APIs

### Cons

- slightly more logic than fixed window

## Leaky bucket

Requests enter a bucket and are processed at a fixed drain rate.

Useful when you want smoother output traffic.

### Example

An outbound integration can only handle 50 requests per second safely, so you smooth bursts before sending to that vendor.

### Pros

- smooth traffic
- protects downstream systems

### Cons

- can add latency or drop when queue is full

## 6. Fixed window example in Redis

Key:

`rl:user:42:minute:2026-03-29T10:25`

Flow:

1. increment key
2. set expire to 60 seconds if first increment
3. allow if count <= 100
4. otherwise reject

### Good for

- simple per minute API quotas
- low complexity internal systems

## 7. Sliding log example

Store timestamps in a sorted set.

For each request:

1. remove timestamps older than now minus window
2. count remaining entries
3. if count under limit, add current timestamp
4. else reject

### Example

Password reset endpoint:

- limit 3 requests per 15 minutes per user
- accuracy matters more than cheap storage

## 8. Token bucket example

Plan:

- refill 10 tokens per second
- bucket capacity 100

This means:

- normal average 10 requests per second
- sudden burst up to 100 is fine

### Example use cases

- public API
- chat message send action
- AI inference calls where small bursts are okay but sustained overload is not

## 9. Leaky bucket example

A webhook delivery service gets bursty retry traffic.

You queue incoming deliveries and drain them at 200 per second toward the downstream vendor.

This prevents burst floods against the vendor.

## 10. Local vs distributed rate limiting

## Local rate limiting

Each app instance tracks its own counters.

### Pros

- very fast
- easy to implement
- no network call to shared store

### Cons

- inconsistent across instances
- easier to bypass by hitting many servers

### Example

If you have 5 app servers and each allows 100 requests per minute locally, the client may effectively get 500 per minute if traffic is spread evenly.

## Distributed rate limiting

All instances share counters in Redis or another central store.

### Pros

- globally consistent across instances
- works better for horizontally scaled systems

### Cons

- extra network hop
- shared store can become bottleneck

```mermaid
flowchart LR
    A[App Server 1] --> R[Redis limiter store]
    B[App Server 2] --> R
    C[App Server 3] --> R
    R --> D[Decision: allow or reject]
```

## 11. Where to apply rate limits

You can limit traffic at multiple layers.

### Edge or CDN

Good for:

- DDoS style floods
- bot traffic
- IP based rules

### API gateway or ingress

Good for:

- API key quotas
- per endpoint rules
- tenant quotas

### Application layer

Good for:

- business action limits
- per user behavior
- combined dimensions like user plus endpoint plus SKU

### Downstream service protection

Good for:

- database protection
- third party API protection
- email or SMS provider protection

## 12. Soft vs hard limits

## Hard limit

Immediately reject when over the threshold.

### Example

429 Too Many Requests after 60 login attempts per minute per IP.

## Soft limit

Allow some excess or degrade gradually.

### Example

After 80 percent of quota, start slowing responses or showing warnings.

## 13. Burst handling

Rate limiting is not just about average traffic. Burst behavior matters.

### Example

A mobile app may reconnect after network loss and send 15 queued actions at once.

A token bucket handles this better than a strict fixed per second rule.

## 14. Hierarchical limits

Use more than one limit at once.

### Example

- 10 requests per second per user
- 1000 requests per minute per tenant
- 50,000 requests per minute globally for a premium endpoint

This protects both fairness and system capacity.

## 15. Endpoint specific limits

Different endpoints need different limits.

### Example

`GET /products`
- can allow very high rate

`POST /checkout`
- much lower limit

`POST /login`
- very low per IP and account pair

`POST /password-reset`
- very low per user and per IP

## 16. Business examples

## Example A: login protection

Rule:

- 5 failed login attempts per 15 minutes per account plus IP

Why:

- helps prevent credential stuffing
- avoids locking one user because of many unrelated IPs alone

Possible action:

- return generic auth failure
- add CAPTCHA after threshold
- temporarily block

## Example B: password reset

Rule:

- 3 password reset emails per hour per user
- 20 per hour per IP

Why:

- prevents spam and abuse
- avoids burning email provider quota

## Example C: checkout submissions

Rule:

- 5 checkout attempts per minute per user

Why:

- protects payment backend
- helps prevent accidental double submission

## Example D: search endpoint

Rule:

- 30 searches per second per API key
- allow bursts up to 100

Algorithm:

- token bucket

Why:

- search is costly but bursts are okay

## Example E: AI inference endpoint

Rule:

- 2 image generations per minute for free tier users
- 20 per minute for paid tier users
- global safety limit to protect GPU pool

Why:

- fairness across tiers
- cost control
- backend protection

## Example F: messaging system

Rule:

- 10 messages per second per user
- 200 per second per room

Why:

- prevents spam
- protects fan out system

## Example G: third party vendor API

Vendor contract says:

- max 50 requests per second

Your service applies:

- internal leaky bucket of 45 per second
- queue retries behind it

Why:

- stay under vendor threshold with safety margin

## 17. Multi region considerations

If you run in multiple regions, rate limiting becomes harder.

Options:

- per region local limits
- globally shared store
- eventual consistency with approximate limits
- split quota by region

### Example

Global paid API quota: 10,000 per minute.

You can:

- keep one global Redis or durable counter service
- or split into 5000 in US and 5000 in EU
- or accept approximate drift during failover

Tradeoff is consistency versus latency and complexity.

## 18. Common failure modes

## Shared limiter store outage

If Redis is down, what happens?

Policies:

- fail open for low risk endpoints
- fail closed for sensitive endpoints
- use local fallback cache with short TTL

### Example

- product search may fail open
- login or SMS send may fail closed or degrade carefully

## Hot keys

One tenant or API key gets huge traffic and overloads one Redis shard.

Fixes:

- shard by consistent hashing
- isolate premium tenants
- add local pre checks
- combine with edge level controls

## Clock issues

Time based algorithms depend on clock assumptions.

Use one authoritative time source or keep logic in one system when possible.

## 19. Counters and atomicity

Rate limiting must be atomic.

If two requests arrive at the same time, both should not pass incorrectly.

### Common solutions

- Redis atomic increment
- Redis Lua script
- database atomic update, less common for high rate
- dedicated limiter service

## 20. Rate limiting and idempotency

These are different.

- rate limiting controls how often a request is allowed
- idempotency prevents duplicate side effects from repeated retries

### Example

A checkout endpoint may need both:

- rate limit to stop abuse
- idempotency key to avoid charging twice

## 21. User experience considerations

When rejecting, return useful info if appropriate.

Common headers:

- remaining quota
- reset time
- retry after

### Example response

- HTTP 429
- message: "Rate limit exceeded, retry in 20 seconds"

## 22. Monitoring metrics

Watch:

- allowed requests
- rejected requests
- 429 rate
- limiter latency
- Redis CPU and memory
- hot key distribution
- per endpoint reject rate
- false positive complaints from real users

## 23. Choosing the right algorithm

## Use fixed window when

- simplicity matters most
- rough limits are okay
- burst edge effects are acceptable

## Use sliding log when

- accuracy matters a lot
- request volume is moderate
- security sensitive actions need precise control

## Use token bucket when

- you want steady average rate with burst tolerance
- API traffic is bursty

## Use leaky bucket when

- you want smooth output traffic
- protecting a downstream system is the main goal

## 24. Design examples by product type

## Public REST API

Suggested:

- edge IP limits
- API gateway token bucket per API key
- per endpoint quotas
- per plan tier quotas

## Ecommerce

Suggested:

- login protection rules
- search burst tolerance
- strict checkout limits
- coupon apply limits to stop abuse

## SaaS admin platform

Suggested:

- per tenant limits
- premium tier override
- expensive report generation quotas

## Messaging app

Suggested:

- per sender message rate
- per room flood control
- media upload bandwidth quotas

## 25. Interview framework

When asked about rate limiting, answer these:

1. What are we limiting, exactly?
2. By what key or dimension?
3. At which layer?
4. Which algorithm fits the traffic pattern?
5. Do we need burst tolerance?
6. Do we need global consistency?
7. What happens when over limit?
8. What happens if the limiter store fails?

## 26. Good interview answer

> I would rate limit based on the business action and traffic pattern, not just per IP by default. For general APIs I often prefer a token bucket because it allows bursts while enforcing a steady average rate. For security sensitive endpoints like login or password reset, I may use tighter per account and per IP rules with more accurate windows. In a horizontally scaled system I would usually keep counters in Redis or a dedicated limiter service, use atomic operations, and return HTTP 429 with retry guidance when limits are exceeded.

## 27. One line memory trick

Rate limiting is about fairness and protection, not just blocking traffic.
