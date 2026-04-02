# Caching Interview Cheat Sheet

## What caching is

Caching stores data closer to where it is needed so repeated reads are faster and the source of truth gets less traffic.

## Why use it

- lower latency
- lower database load
- better scalability
- better spike handling
- lower cost

## Core terms

- **cache hit**: data found in cache
- **cache miss**: data not found, fetch from source
- **TTL**: expiration time
- **eviction**: removing items from cache
- **hit rate**: percent of requests served from cache

## Common cache layers

- client cache
- CDN
- reverse proxy or edge cache
- Redis or Memcached
- in process memory cache
- database internal cache

## Default interview answer

Use **cache aside** unless there is a reason not to.

### Cache aside flow

```mermaid
flowchart LR
    A[App] --> B{Cache hit?}
    B -- Yes --> C[Return value]
    B -- No --> D[Read DB]
    D --> E[Write cache]
    E --> C
```

### Good for
- product catalog
- profile summary
- read heavy APIs
- expensive queries

## Pattern comparison

| Pattern | How it works | Example | Main tradeoff |
|---|---|---|---|
| Cache aside | App reads cache first, loads DB on miss | Product page | Simple, but first miss is slow |
| Read through | Cache loads missing data | Platform cache library | Cleaner app code, more infra |
| Write through | Write DB and cache on update | User profile update | Fast reads after writes, more write complexity |
| Write back | Write cache first, persist later | Leaderboard counters | Fast writes, weaker durability |

## Invalidation strategies

### TTL
Simple and common. Accepts some staleness.

### Explicit invalidation
Delete or update cache key on write.

### Versioned keys
Useful when you want safer rollouts or immutable cache entries.

## Good data to cache

- hot read heavy objects
- expensive query results
- stable or semi stable data
- precomputed views
- rendered fragments

## Data to be careful with

- payment state
- account balances
- exact inventory
- authorization state
- extremely volatile data

## Failure modes

### Cache stampede
Many requests miss together and hammer the backend.

Fixes:
- single flight
- per key lock
- stale while revalidate
- background refresh

### Hot key
One key gets huge traffic.

Fixes:
- local cache
- replication
- rate limiting
- split large objects

### Cache penetration
Requests for missing objects keep hitting DB.

Fixes:
- cache nulls briefly
- validation
- Bloom filter

### Cache avalanche
Many keys expire at once.

Fixes:
- TTL jitter
- stagger expiry
- prewarm hot keys

## Examples

### Ecommerce
- CDN for images
- Redis for product metadata
- short TTL or explicit invalidation for price
- very short TTL or no cache for inventory

### Social feed
- cache feed fragments
- short TTL
- background refresh

### Rate limiting
- Redis counter with key expiration

## What to say in an interview

> I would cache hot read heavy data using cache aside with a TTL, and use explicit invalidation for data that changes often enough that staleness matters. I would also plan for stampedes, hot keys, and stale reads, because caching improves latency and scale but adds consistency and invalidation complexity.

## One line memory trick

**Caching trades freshness for speed, scale, and cost savings.**
