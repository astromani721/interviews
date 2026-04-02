# Caching Notes

## 1. What caching is

Caching stores data closer to where it is needed so future requests can be served faster without recomputing or refetching from the source of truth.

```mermaid
flowchart LR
    U[User] --> A[Application]
    A --> C{Cache hit?}
    C -- Yes --> R[Return cached data]
    C -- No --> D[Database or downstream service]
    D --> W[Write result to cache]
    W --> R
```

## 2. Why we use caching

Caching improves:

- latency
- throughput
- scalability
- cost efficiency
- resilience during spikes

Without caching, every repeated read may hit the database or a slow downstream service.

## 3. Core terms

### Cache hit
The requested data is found in cache.

### Cache miss
The data is not in cache, so the system fetches it from the source of truth.

### TTL
Time to live. How long an item remains in cache before expiring.

### Eviction
How the cache removes items when they expire or memory fills up.

### Hit rate
The percentage of requests served from cache.

## 4. Common layers of caching

### Client cache
Examples:
- browser cache
- mobile app local cache

### CDN cache
Examples:
- images
- CSS
- JavaScript bundles
- video
- some cacheable API responses

### Reverse proxy or edge cache
Examples:
- NGINX
- Varnish
- API gateway response cache

### Application cache
Examples:
- in process memory cache
- Redis
- Memcached

### Database internal cache
Examples:
- buffer pool
- page cache
- query cache in some systems

## 5. Most common caching patterns

## Cache aside

The application checks the cache first. On a miss, it reads from the database, stores the result in cache, then returns it.

```mermaid
sequenceDiagram
    participant App
    participant Cache
    participant DB

    App->>Cache: Get product:123
    alt Cache hit
        Cache-->>App: Product data
    else Cache miss
        Cache-->>App: Miss
        App->>DB: Read product:123
        DB-->>App: Product data
        App->>Cache: Set product:123
        Cache-->>App: OK
    end
```

### Example
A product detail page reads product title, description, and review summary.

- First request for `product:123` misses cache
- App reads from Postgres
- App stores result in Redis for 5 minutes
- Next thousand requests are served from Redis

### Pros
- simple
- widely used
- only caches what users actually request

### Cons
- first request is slower
- app owns cache logic
- stale data is possible

## Read through

The application reads from the cache layer, and the cache itself loads missing data from the database.

### Example
An internal platform exposes a cache library. The service says `cache.get("user:42")`. If the key is missing, the library fetches from MySQL and stores it automatically.

### Pros
- cleaner app code
- centralizes loading logic

### Cons
- more infrastructure complexity
- less common in many ordinary web stacks

## Write through

On write, data is written to the database and cache immediately.

### Example
A user updates their profile photo URL.

- App writes the new profile to the database
- App writes the same updated object to Redis
- The next read is fast and fresh

```mermaid
sequenceDiagram
    participant App
    participant Cache
    participant DB

    App->>DB: Update user:42
    DB-->>App: OK
    App->>Cache: Update user:42
    Cache-->>App: OK
```

### Pros
- cache stays warm
- reads after writes are fast

### Cons
- higher write path complexity
- failures can create DB and cache divergence

## Write back (write behind)

The application writes to cache first, and cache persists to the database asynchronously later.

### Example
A game leaderboard updates scores many times per second.

- score increments are written to Redis immediately
- a background worker flushes aggregates to durable storage later

### Pros
- very fast writes
- useful for bursty workloads

### Cons
- risk of data loss if cache fails before flush
- harder correctness guarantees
- much more complex operationally

## 6. Pattern comparison

| Pattern | Read path | Write path | Best for | Main risk |
|---|---|---|---|---|
| Cache aside | App checks cache first | App writes DB, then invalidates or updates cache | General read heavy apps | Stale data and miss storms |
| Read through | Cache loads on miss | Usually paired with write through | Centralized cache platforms | More infrastructure complexity |
| Write through | Fast reads after write | Write DB and cache together | Profile or catalog data | Write coordination complexity |
| Write back | Reads from cache | Write cache first, persist later | Very high write throughput, lower durability needs | Data loss or inconsistency |

## 7. What data is good to cache

Good candidates:
- frequently read data
- expensive queries
- expensive computations
- stable or semi stable objects
- hot keys
- rendered fragments

Examples:
- product catalog
- user profile summary
- restaurant menu
- top comments for a popular post
- exchange rate snapshot with a short TTL
- recommendation results for a few minutes

Poor candidates:
- highly volatile balances
- rapidly changing inventory without careful invalidation
- strongly consistent payment state
- security sensitive authorization state, unless designed carefully

## 8. Cache invalidation

This is the hardest part of caching. The source of truth changes, but old cached values may still exist.

### TTL based expiration
Let the entry expire naturally.

### Example
Cache `product:123` for 10 minutes.

Good:
- simple
- easy to operate

Risk:
- user may see stale product info for up to 10 minutes

### Explicit invalidation
Delete or update cache when data changes.

### Example
Price update flow:
1. update product price in DB
2. delete `product:123` from Redis
3. next read repopulates cache

Good:
- fresher reads

Risk:
- more moving parts
- race conditions if done carelessly

### Versioned keys
Store keys like `product:123:v8`.

### Example
When a product changes, app starts reading `product:123:v9`.

Good:
- avoids serving the old key by mistake

Risk:
- old versions consume memory until they expire

## 9. Common write strategies

## Write DB, then invalidate cache

Very common default.

```mermaid
flowchart LR
    A[Application] --> B[Write to DB]
    B --> C[Delete cache key]
    C --> D[Next read repopulates cache]
```

### Example
A seller changes the product title.

- write new title to DB
- delete `product:123`
- next product page read misses cache and reloads fresh data

### Strengths
- simple
- avoids long stale periods

### Weaknesses
- next read is slower
- careful ordering matters

## Write DB, then update cache

### Example
A user changes their display name.

- write new name to DB
- update Redis `user:42`

### Strengths
- next read is fast
- cache stays warm

### Weaknesses
- failure handling is trickier

## 10. Eviction policies

### LRU
Least recently used

### LFU
Least frequently used

### FIFO
First in, first out

### TTL based expiration
Expire when time runs out

### Example
If your workload has a small stable set of hot products, LFU may outperform LRU because repeatedly popular items stay resident longer.

## 11. Distributed cache issues

## Hot keys

A single key gets huge traffic and overloads one shard.

### Example
`product:iphone-new-release` gets millions of requests.

Mitigations:
- local in process cache
- key replication
- request throttling
- splitting one giant object into smaller chunks

## Cache stampede

Many requests miss the same key at once and all hit the DB.

### Example
`homepage:feed` expires at 12:00, then 10,000 requests arrive at 12:00:01.

Mitigations:
- request coalescing
- per key lock
- single flight
- stale while revalidate
- background refresh

```mermaid
flowchart TD
    A[Many requests for homepage:feed] --> B{Cache hit?}
    B -- No --> C[Without protection, all requests hit DB]
    B -- No with single flight --> D[One request rebuilds cache]
    D --> E[Others wait or get stale value]
```

## Cache penetration

Requests for nonexistent keys keep hitting the DB.

### Example
Attackers or buggy clients request `product:999999999` over and over.

Mitigations:
- cache null results briefly
- validate IDs
- Bloom filters

## Cache avalanche

Many keys expire at the same time and overload the backend.

### Example
A nightly job writes 500,000 keys with TTL exactly 1 hour. One hour later they all expire together.

Mitigations:
- randomize TTLs with jitter
- stagger refreshes
- prewarm hot keys

## 12. Redis examples

Redis is commonly used for:

### Shared application cache
Store hot objects like `product:123`.

### Session store
Store `session:abc123`.

### Rate limiting
Example key:
- `ratelimit:user:42:minute:2026-03-29T10:15`

### Leaderboards
Sorted sets for game scores or trending content.

### Ephemeral counters
Example:
- page views for the last hour
- retry counts
- dedupe windows

## 13. End to end examples

## Example A: Ecommerce product page

Data needed:
- title
- photos
- review summary
- current price
- inventory badge

Approach:
- CDN caches photos
- Redis caches product details and review summary
- price gets a short TTL or explicit invalidation
- inventory might not be cached, or gets a very short TTL

```mermaid
flowchart LR
    U[User] --> CDN[CDN]
    CDN --> APP[App]
    APP --> REDIS[Redis]
    REDIS -->|Miss| DB[(Postgres)]
    DB --> REDIS
    REDIS --> APP
```

## Example B: Social feed

Feed generation is expensive.

Approach:
- precompute top part of feed
- cache `feed:user:42`
- use short TTL, maybe 30 to 60 seconds
- use stale while revalidate so users still get a response during regeneration

## Example C: Rate limiting

Use Redis for a per user counter.

- increment `rl:user:42:minute:2026-03-29T10:16`
- reject if count exceeds limit
- key expires automatically after the time window

## 14. When not to cache

Avoid naive caching when correctness matters more than speed.

Examples:
- account balance before a transfer
- payment authorization state
- one time security tokens
- exact inventory in a flash sale, unless you have carefully designed semantics

## 15. Interview framework

When asked about caching, answer these questions:

1. What exactly am I caching?
2. Where is the cache located?
3. What consistency or freshness is acceptable?
4. What is the TTL or invalidation strategy?
5. What happens on a miss?
6. How do I handle stampedes and hot keys?
7. What metrics will I watch?

## 16. Good metrics

- hit rate
- miss rate
- p50 and p95 latency
- backend QPS reduction
- eviction rate
- memory usage
- hot key concentration
- stale read rate, if measurable

## 17. Strong interview answer

> I would cache hot read heavy data to reduce latency and protect the database. My default pattern is cache aside with a TTL, and for mutable entities I would combine that with explicit invalidation on writes. I would also plan for cache stampedes, hot keys, and stale data, because the main tradeoff in caching is faster reads versus freshness and operational complexity.
