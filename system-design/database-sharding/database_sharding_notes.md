# Database Sharding Notes

## 1. What sharding is

**Database sharding** means splitting one logical dataset across multiple databases, called **shards**, so no single database has to store or serve everything.

Instead of:

- one huge database with all users, orders, and messages

You have:

- shard 1 holds part of the data
- shard 2 holds another part
- shard 3 holds another part

```mermaid
flowchart LR
    A[Application] --> R[Routing logic]
    R --> S1[(Shard 1)]
    R --> S2[(Shard 2)]
    R --> S3[(Shard 3)]
```

The application still thinks in terms of one product or one system, but physically the data is spread out.

---

## 2. Why we shard

Sharding is usually introduced when one database instance becomes a bottleneck.

Typical reasons:

- dataset is too large for one machine
- write throughput is too high
- read throughput is too high even after replicas and caching
- one region or tenant dominates the workload
- operational risk becomes too concentrated in one database

### What sharding improves

- horizontal scalability
- higher aggregate write throughput
- higher aggregate storage capacity
- isolation across tenants or key ranges
- reduced blast radius, in some designs

### What sharding does **not** magically solve

- bad queries
- poor indexing
- bad schema design
- consistency complexity
- cross shard joins
- operational simplicity

Sharding is powerful, but it adds a lot of complexity.

---

## 3. A simple mental model

Think of sharding as splitting a giant library across multiple buildings.

- each building stores a subset of books
- you need a rule to know which building to go to
- some searches are easy if you know the book ID
- some searches are hard if you need to search all buildings

That routing rule is one of the most important parts of sharding.

---

## 4. Sharding vs partitioning vs replication

These get confused a lot.

### Sharding
Split data across **multiple database nodes**.

Example:
- users 1 to 10 million on shard A
- users 10 million to 20 million on shard B

### Partitioning
Split a table logically, often **inside one database system**.

Example:
- orders table partitioned by month

### Replication
Copy the same data to multiple nodes.

Example:
- one primary database and several read replicas

### Quick distinction

- **sharding** spreads different data across nodes
- **replication** copies the same data to multiple nodes
- **partitioning** organizes data into slices, sometimes within one DB, sometimes as part of sharding

```mermaid
flowchart TD
    A[Logical dataset] --> B[Replication]
    A --> C[Partitioning]
    A --> D[Sharding]
    B --> B1[Same data copied]
    C --> C1[Data sliced logically]
    D --> D1[Different data on different nodes]
```

---

## 5. Common sharding strategies

## 5.1 Range based sharding

Route data by value ranges.

Example:
- shard 1 stores user IDs 1 to 1,000,000
- shard 2 stores user IDs 1,000,001 to 2,000,000
- shard 3 stores user IDs 2,000,001 and above

```mermaid
flowchart LR
    U[User ID] --> C{Range?}
    C -->|1 to 1M| S1[(Shard 1)]
    C -->|1M+1 to 2M| S2[(Shard 2)]
    C -->|2M+1 and above| S3[(Shard 3)]
```

### Pros
- simple to understand
- range queries can be efficient
- locality can be useful

### Cons
- hotspots if recent or popular data lands in one range
- resharding ranges can be painful
- uneven shard growth is common

### Example
A billing system shards invoices by customer ID range. This works okay until a few enterprise customers in one range generate far more traffic than everyone else.

---

## 5.2 Hash based sharding

Compute a hash of the shard key, then map it to a shard.

Example:
- `hash(user_id) % 4`

```mermaid
flowchart LR
    A[User ID 12345] --> H[Hash]
    H --> M[mod 4]
    M --> S2[(Shard 2)]
```

### Pros
- distributes load more evenly
- reduces hotspot risk compared with naive ranges
- simple routing formula

### Cons
- range queries become hard
- moving from 4 shards to 5 shards can remap lots of data
- harder to reason about locality

### Example
A messaging app shards conversations by `conversation_id % N`. Reads and writes spread fairly well, but fetching all conversations created in a date range requires fan out.

---

## 5.3 Consistent hashing

Use a hash ring so adding or removing a shard remaps only part of the data rather than almost everything.

```mermaid
flowchart TD
    R[Hash ring]
    K1[key A] --> R
    K2[key B] --> R
    K3[key C] --> R
    R --> S1[(Shard A)]
    R --> S2[(Shard B)]
    R --> S3[(Shard C)]
```

### Pros
- smoother scaling
- less remapping when shard count changes
- common in distributed caches and some NoSQL systems

### Cons
- more complicated than simple modulo hashing
- still requires careful balancing, often with virtual nodes

### Example
A distributed cache cluster uses consistent hashing so when a new node is added, only a slice of keys move rather than the entire keyspace.

---

## 5.4 Directory based sharding

Use a lookup table that maps each tenant or entity to a shard.

Example:
- tenant A -> shard 7
- tenant B -> shard 2
- tenant C -> shard 9

```mermaid
flowchart LR
    T[Tenant ID] --> L[Shard map or lookup service]
    L --> S7[(Shard 7)]
```

### Pros
- flexible
- easy to move one tenant to a new shard
- good for tenant isolation

### Cons
- requires routing metadata
- lookup map becomes critical infrastructure
- more moving parts

### Example
A B2B SaaS app maps each customer account to a shard through a metadata service. Large enterprise customers can be moved individually when they outgrow a shard.

---

## 6. Picking a shard key

The **shard key** is the attribute used to decide where data goes.

A good shard key usually has these properties:

- high cardinality
- even distribution
- stable over time
- frequently present in access patterns
- aligns with common queries

### Good candidates
- `tenant_id`
- `user_id`
- `account_id`
- `conversation_id`

### Risky candidates
- `country` if most users are in one country
- `signup_month` if recent months dominate traffic
- `status` because it has low cardinality

### Example
If you shard orders by `status`, almost every new order may go into the same status bucket like `PENDING`, creating a hotspot. That is a bad shard key.

---

## 7. Common patterns and examples

## 7.1 Tenant based sharding

Each customer or workspace goes to one shard.

### Example
A project management SaaS stores:
- all projects for tenant A on shard 3
- all projects for tenant B on shard 8

### Why teams like it
- tenant data stays together
- queries scoped by tenant are efficient
- easier tenant migration
- better noisy neighbor containment

### Tradeoff
A giant tenant may outgrow its shard and need special handling.

---

## 7.2 User based sharding

Each user and their related entities go to a shard based on `user_id`.

### Example
A social app stores user profile, settings, and activity on the same shard keyed by `user_id`.

### Good for
- user centric reads and writes
- profile pages
- settings
- personal timelines

### Hard part
Cross user relationships, like followers or shared content, may require cross shard access.

---

## 7.3 Entity based sharding

Choose the natural owner of the data.

### Example
A chat platform shards messages by `conversation_id`.

Benefits:
- reading one conversation is efficient
- writing new messages is localized

Problem:
- global search across all conversations is hard

---

## 7.4 Geographic sharding

Store data by region.

### Example
- EU users in EU shard cluster
- US users in US shard cluster
- APAC users in APAC shard cluster

Benefits:
- latency improvement
- compliance support
- operational isolation

Tradeoff:
- users traveling globally may see higher latency
- global queries get harder

---

## 8. Read path and write path

## Read path

```mermaid
sequenceDiagram
    participant App
    participant Router
    participant Shard

    App->>Router: Read user 123
    Router->>Shard: Route to correct shard
    Shard-->>Router: User data
    Router-->>App: User data
```

## Write path

```mermaid
sequenceDiagram
    participant App
    participant Router
    participant Shard

    App->>Router: Insert order for tenant 42
    Router->>Shard: Write to shard for tenant 42
    Shard-->>Router: Commit OK
    Router-->>App: Success
```

The routing logic might live:

- in the application
- in a data access layer
- in a proxy or router service
- in the database middleware

---

## 9. Query patterns that work well

Sharding works best when the request knows the shard key.

### Good query
```sql
SELECT * FROM orders WHERE tenant_id = 42 AND order_id = 987;
```

Because `tenant_id` tells you the shard.

### Less good query
```sql
SELECT * FROM orders WHERE created_at >= '2026-03-01';
```

This may require checking many shards.

### Bad query at scale
```sql
SELECT COUNT(*) FROM orders;
```

Now you may need to query all shards and aggregate results.

---

## 10. Cross shard problems

This is where sharding gets painful.

## 10.1 Cross shard joins

### Example
Users are sharded by `user_id`, but purchases are sharded by `merchant_id`.
Now a query needs to join user and purchase data across shards.

This is much harder than a normal join on one database.

Common responses:
- avoid cross shard joins in OLTP paths
- denormalize data
- precompute views
- use analytics systems for global reporting

---

## 10.2 Distributed transactions

If one business action touches multiple shards, you may need distributed coordination.

### Example
A transfer moves credits from user A on shard 1 to user B on shard 5.

This may require:
- two phase commit, rarely loved in practice
- saga pattern
- compensating transactions
- eventual consistency

### Interview rule
Try to design so most transactions stay within one shard.

---

## 10.3 Fan out queries

A query goes to many or all shards.

### Example
Search all posts containing a hashtag across every shard.

Potential issues:
- high latency
- expensive aggregation
- poor worst case performance

A common pattern is to offload this to:
- Elasticsearch or OpenSearch
- a data warehouse
- precomputed indexes

---

## 11. Resharding

**Resharding** means moving data when the current shard layout no longer works.

This is one of the hardest operational parts of sharding.

### Why resharding happens
- one shard is much larger than others
- one shard is too hot
- you need more total capacity
- a large tenant needs dedicated placement

### Example
Shard 4 contains one giant customer and is using 80 percent of total write throughput. You split that tenant out to a dedicated shard.

### Common approaches
- split by key range
- move selected tenants
- use dual write during migration
- copy data first, then cut over reads
- maintain forwarding rules temporarily

```mermaid
flowchart LR
    A[Old shard] --> B[Backfill data to new shard]
    B --> C[Dual write period]
    C --> D[Cut over reads]
    D --> E[Remove old path]
```

### Risks
- data inconsistency
- long migrations
- operational toil
- temporary performance impact

---

## 12. Hot shards and hotspots

A **hot shard** gets much more traffic than the others.

### Example 1
Recent orders all go to the latest time range shard.

### Example 2
A celebrity tenant or giant enterprise account dominates one tenant shard.

### Example 3
A popular livestream chat conversation causes one `conversation_id` shard to spike.

### Mitigations
- better shard key selection
- split large tenants
- use sub sharding inside hot entities
- cache aggressively
- queue writes
- introduce dedicated infrastructure for outliers

---

## 13. Sharding and replicas together

Sharding and replication are often combined.

```mermaid
flowchart TD
    A[App] --> S1P[(Shard 1 primary)]
    A --> S2P[(Shard 2 primary)]
    S1P --> S1R[(Shard 1 replica)]
    S2P --> S2R[(Shard 2 replica)]
```

This gives:
- sharding for horizontal data distribution
- replication for availability and read scale

### Example
Each tenant shard has:
- one primary for writes
- two replicas for reads

---

## 14. Caching with sharding

Caching is often essential because sharding alone does not remove all pressure.

### Example
A product catalog service shards by `product_id`, but the most popular products are still read constantly.

Use:
- Redis cache
- CDN for static assets
- local in process cache for hot keys

Sharding solves distribution of storage and writes. Caching helps with read amplification and hotspots.

---

## 15. SQL examples

## Example A: tenant sharded orders

Application routing logic:

```python
shard = shard_map[tenant_id]
conn = connections[shard]
conn.execute("SELECT * FROM orders WHERE tenant_id = ? AND order_id = ?", [tenant_id, order_id])
```

This is good because the query is naturally scoped to one tenant.

## Example B: bad global query

```sql
SELECT COUNT(*) FROM orders WHERE status = 'PENDING';
```

This may require querying every shard.

## Example C: better pattern for reporting

Instead of querying all OLTP shards, publish events into:
- Kafka
- data warehouse
- analytics DB

Then run global reporting there.

---

## 16. NoSQL examples

## Example A: DynamoDB style partitioning conceptually

Choose a partition key like `tenant_id` or `user_id`.
Bad key choice can create hot partitions.

### Example
If all writes use the same partition key `global-feed`, one partition gets crushed.

## Example B: Cassandra style thinking

Partition by `conversation_id`, cluster by timestamp.

This works well for:
- reading one chat thread
- appending new messages

But not for:
- searching all messages across the platform

---

## 17. When to shard and when not to shard

## Good reasons to shard
- single DB capacity ceiling
- extreme write throughput
- very large multi tenant scale
- clear tenant or entity boundaries
- need to isolate heavy customers

## Try these first before sharding
- add indexes
- improve queries
- add caching
- use read replicas
- archive cold data
- partition tables
- separate OLTP from analytics

### Interview rule
Sharding is usually **not** the first scaling step. It is a later step when simpler approaches are no longer enough.

---

## 18. Common interview mistakes

### Mistake 1
Jumping to sharding too early.

### Mistake 2
Not naming the shard key.

### Mistake 3
Ignoring cross shard joins and transactions.

### Mistake 4
Assuming rebalancing is easy.

### Mistake 5
Forgetting hotspots.

### Mistake 6
Not separating OLTP queries from global analytics queries.

---

## 19. Good interview answer

> I would shard only after simpler optimizations like indexing, caching, read replicas, and partitioning are no longer enough. The most important design choice is the shard key, because it determines data distribution, routing, and whether common queries stay single shard. I would try to align the shard key with the dominant access pattern, such as tenant ID or user ID, and I would avoid designs that require frequent cross shard joins or distributed transactions. I would also plan for hot shards, resharding, and global reporting through a separate analytics pipeline.

---

## 20. One line memory trick

**Sharding improves horizontal scale, but turns simple database problems into distributed systems problems.**
