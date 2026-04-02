# DynamoDB Hot Partition Example: Celebrity `user_id`

## Problem

If your DynamoDB partition key is:

```text
PK = USER#<user_id>
```

and one `user_id` becomes extremely popular, that key can become a **hot partition key**.

This happens because many reads and writes target the same logical partition key value.

Examples:
- millions of profile reads for one celebrity
- huge bursts of follows and unfollows
- repeated updates to one follower counter
- heavy reads of recent posts for the same celebrity

---

## Naive schema that creates a hot key

```text
PK = USER#celeb123
SK = PROFILE
SK = COUNTER#followers
SK = FOLLOWER#fan1
SK = FOLLOWER#fan2
SK = FOLLOWER#fan3
SK = POST#2026-03-29T12:00:00Z
SK = POST#2026-03-29T11:59:00Z
```

### Why it is a problem

Everything for the celebrity is concentrated under the same partition key.

```mermaid
flowchart TD
    A[Celebrity traffic] --> B[PK = USER#celeb123]
    B --> C1[PROFILE]
    B --> C2[COUNTER followers]
    B --> C3[FOLLOWER fan1]
    B --> C4[FOLLOWER fan2]
    B --> C5[POST p1]
    B --> C6[POST p2]
```

This means:
- one celebrity can overload one partition key
- reads and writes can get throttled
- retries can make the problem worse
- table-wide spare capacity may still exist, but one key is the bottleneck

---

## Example 1: follower writes

### Bad write model

Every follow writes to the same logical partition key:

```json
{
  "PK": "USER#celeb123",
  "SK": "FOLLOWER#fan987",
  "followedAt": "2026-03-29T12:00:00Z"
}
```

If a huge burst of users follows the celebrity, all writes pile onto the same key.

### Better model: write sharding

Add a shard suffix:

```json
{
  "PK": "USER#celeb123#FOL#07",
  "SK": "FOLLOWER#fan987",
  "followedAt": "2026-03-29T12:00:00Z"
}
```

Shard can be chosen by:
- random number
- hash of `follower_id % N`

```mermaid
flowchart TD
    A[Follow events] --> B1[USER#celeb123#FOL#00]
    A --> B2[USER#celeb123#FOL#01]
    A --> B3[USER#celeb123#FOL#02]
    A --> B4[USER#celeb123#FOL#03]
    A --> B5[USER#celeb123#FOL#...]
```

### Tradeoff

Writes are distributed better, but reads now need to fan out across shards and merge the results.

---

## Example 2: follower counter

### Bad counter model

```json
{
  "PK": "USER#celeb123",
  "SK": "COUNTER#followers",
  "count": 83000000
}
```

This creates a hot item and hot partition key.

### Better model: sharded counters

```json
{ "PK": "USER#celeb123#CNT#00", "SK": "META", "count": 4120000 }
{ "PK": "USER#celeb123#CNT#01", "SK": "META", "count": 3975000 }
{ "PK": "USER#celeb123#CNT#02", "SK": "META", "count": 4258000 }
```

Each follow increments one shard.

To read the total:
- query all counter shards
- sum them
- optionally cache the total

```mermaid
flowchart LR
    A[Follow event] --> B{Choose counter shard}
    B --> C1[CNT#00]
    B --> C2[CNT#01]
    B --> C3[CNT#02]
    B --> C4[CNT#...]
    C1 --> D[Read path sums all shards]
    C2 --> D
    C3 --> D
    C4 --> D
```

### Tradeoff

You reduce write pressure, but reads become more expensive unless you cache the aggregate.

---

## Example 3: profile reads

### Bad model

Every profile request hits the same item:

```text
GetItem PK=USER#celeb123, SK=PROFILE
```

A celebrity can make this profile item extremely hot.

### Better model

Keep the canonical record in DynamoDB, but cache read-heavy access.

```mermaid
flowchart LR
    U[User] --> C{Cache hit?}
    C -- Yes --> R[Return profile]
    C -- No --> D[DynamoDB PROFILE item]
    D --> P[Populate cache]
    P --> R
```

### Practical approach
- DynamoDB holds the source of truth
- Redis or edge cache serves hot reads
- use eventual consistency if acceptable
- cache profile summary aggressively

---

## Example 4: celebrity posts or timeline

### Bad model

```text
PK = USER#celeb123
SK = POST#2026-03-29T12:00:00Z
SK = POST#2026-03-29T11:59:00Z
SK = POST#2026-03-29T11:58:00Z
```

This is simple, but a celebrity can make one user key too hot.

### Better model: bucketed or sharded posts

Option A, shard by suffix:

```text
PK = USER#celeb123#POSTS#00
PK = USER#celeb123#POSTS#01
PK = USER#celeb123#POSTS#02
SK = POST#2026-03-29T12:00:00Z
```

Option B, bucket by time:

```text
PK = USER#celeb123#POSTS#2026-03
SK = POST#2026-03-29T12:00:00Z
```

### Tradeoff
- better write distribution
- lower heat on one key
- more complex reads
- fetching newest N posts may require fan-out

---

## Before and after summary

## Before

```text
PK = USER#celeb123
SK = PROFILE
SK = COUNTER#followers
SK = FOLLOWER#fan1
SK = FOLLOWER#fan2
SK = POST#p1
SK = POST#p2
```

### Problem
Everything maps to one hot logical key.

## After

Split access patterns.

### Canonical profile
```text
PK = USER#celeb123
SK = PROFILE
```

### Cached profile read model
Served from Redis or edge cache

### Followers
```text
PK = USER#celeb123#FOL#00
PK = USER#celeb123#FOL#01
PK = USER#celeb123#FOL#02
SK = FOLLOWER#fan987
```

### Counters
```text
PK = USER#celeb123#CNT#00
PK = USER#celeb123#CNT#01
SK = META
```

### Posts
```text
PK = USER#celeb123#POSTS#00
PK = USER#celeb123#POSTS#01
SK = POST#timestamp
```

```mermaid
flowchart TD
    A[Celebrity entity] --> B1[Canonical profile]
    A --> B2[Cached profile read model]
    A --> B3[Follower shards]
    A --> B4[Counter shards]
    A --> B5[Post shards]
```

---

## Design rules of thumb

Ask this before choosing a DynamoDB partition key:

> Could one value become viral, celebrity hot, or flash-sale hot?

If yes, consider:
- write sharding
- sharded counters
- caching hot reads
- splitting access patterns into separate models
- avoiding one single partition key for every operation

---

## Interview answer

> If `user_id` is the DynamoDB partition key and one user becomes celebrity hot, that logical key can become a hot partition key. The long-term fix is usually not just adding capacity, because one key remains the bottleneck. Instead, I would shard the high-volume access patterns such as followers, counters, or posts across multiple partition key values, and I would cache very hot reads like the profile page.

---

## One-line takeaway

**Do not let one viral entity map to exactly one physical hot key for every read and write path.**
