# Database Replication Notes

## 1. What database replication is

Database replication means keeping copies of data on multiple nodes so the system can improve:

- availability
- read scale
- disaster recovery
- maintenance flexibility
- geographic resilience

At a high level, one node accepts or originates writes, then changes are copied to other nodes.

```mermaid
flowchart LR
    A[Primary or leader] --> B[Replica 1]
    A --> C[Replica 2]
    A --> D[Replica 3]
```

## 2. Why replication exists

Replication is one of the first tools you reach for when:

- one database server is a single point of failure
- read traffic is much larger than write traffic
- you need standby nodes for failover
- you need copies in multiple zones or regions
- you want backups, DR, or maintenance with lower downtime

## 3. The core mental model

Replication is usually about one or more of these goals:

### High availability
If the primary fails, a replica can be promoted.

### Read scaling
Serve some reads from replicas.

### Disaster recovery
Keep copies in other zones or regions.

### Maintenance
Upgrade or patch by failing over to a replica.

### Data locality
Place replicas closer to users or services in other regions.

## 4. Common replication topologies

## Single primary with replicas

Most common model in SQL systems.

```mermaid
flowchart TD
    P[Primary] --> R1[Read replica 1]
    P --> R2[Read replica 2]
    P --> R3[Standby replica]
```

### Good for
- read heavy applications
- easier write consistency
- simpler failover model

### Tradeoff
- primary can still bottleneck writes
- replicas may lag

## Cascading replication

A replica can stream to another replica.

```mermaid
flowchart TD
    P[Primary] --> R1[Replica]
    R1 --> R2[Cascading replica]
    R1 --> R3[Cascading replica]
```

### Good for
- reducing load on the primary
- regional fanout
- complex topologies

### Tradeoff
- more lag depth
- more operational complexity

## Multi primary or active active

Multiple nodes can accept writes.

```mermaid
flowchart LR
    A[Primary A] <--> B[Primary B]
```

### Good for
- special cases needing regional write locality
- systems built around conflict resolution or quorum

### Tradeoff
- much harder conflict handling
- much harder correctness model
- not a default answer for typical SQL systems

## 5. Synchronous, asynchronous, and semi synchronous replication

## Asynchronous replication

Primary commits locally, then sends changes to replicas later.

```mermaid
sequenceDiagram
    participant App
    participant Primary
    participant Replica

    App->>Primary: Write
    Primary-->>App: Commit success
    Primary->>Replica: Replicate change later
```

### Pros
- low write latency
- common default
- simple and fast

### Cons
- replication lag
- recent committed writes can be lost on failover
- stale replica reads are possible

### Example
Classic MySQL source and replica setups are asynchronous by default.

## Synchronous replication

Primary waits for one or more replicas to acknowledge before commit is considered successful.

```mermaid
sequenceDiagram
    participant App
    participant Primary
    participant Replica

    App->>Primary: Write
    Primary->>Replica: Send change
    Replica-->>Primary: Ack persisted
    Primary-->>App: Commit success
```

### Pros
- stronger durability
- less chance of acknowledged write loss on failover
- fresher replicas

### Cons
- higher write latency
- lower availability if replica acknowledgements are required
- cross-region sync can be painful

### Example
A financial system may require sync commit to a local standby in the same region.

## Semi synchronous replication

Primary waits for a limited acknowledgement condition, stronger than async but usually less strict than full sync.

### Good for
- improving durability without full synchronous cost

### Tradeoff
- details vary by engine
- still not the same as full synchronous commit

## 6. Physical vs logical replication

## Physical replication

Replicates low level storage or log records.

Examples:
- PostgreSQL streaming replication using WAL
- failover standbys
- full physical clones

### Good for
- full copies of a database
- failover standbys
- simpler physical clones

### Tradeoff
- less selective
- less flexible for reshaping data

## Logical replication

Replicates row changes or higher-level data changes.

Examples:
- PostgreSQL logical replication by table
- MySQL row based binlog consumers
- CDC pipelines into Kafka or another store

### Good for
- selective replication
- migrations
- feeding other systems
- building read models or search indexes

### Tradeoff
- more moving parts
- schema evolution and conflict handling matter more

## 7. Replication lag

Replication lag is one of the most important interview topics.

It means a replica is behind the primary.

### Why lag happens
- heavy write rate
- slow network
- slow replica disk or CPU
- large transactions
- long-running replica queries
- topology depth
- cross-region distance

### What lag causes
- stale reads
- read-your-write violations
- incorrect dashboards
- delayed failover readiness
- confusing user experience

### Example
User updates their shipping address.
The write succeeds on the primary.
A page refresh routed to a lagging replica still shows the old address for a few seconds.

## 8. How to handle replica lag

### Option 1: read from primary after writes
Useful for:
- profile update flow
- checkout flow
- account settings

### Option 2: sticky session or read-your-write routing
After a write, keep that user on primary or a known-fresh path briefly.

### Option 3: only use replicas for eventually consistent reads
Examples:
- dashboards
- analytics
- feed browsing
- product catalog pages

### Option 4: monitor lag and stop routing to unhealthy replicas
Do not send reads to replicas that are too far behind.

### Option 5: reduce topology depth
Each extra hop can increase lag risk.

## 9. Failover and promotion

If the primary fails, a replica may be promoted.

```mermaid
flowchart TD
    A[Primary fails] --> B[Detect failure]
    B --> C[Choose best replica]
    C --> D[Promote replica]
    D --> E[Redirect writes to new primary]
```

### Key interview questions
- How is failure detected
- Who decides promotion
- What happens to in-flight writes
- How do clients find the new primary
- How do you prevent split brain

## 10. Split brain

Split brain happens when multiple nodes think they are primary and both accept writes.

That is dangerous because:
- data diverges
- correctness breaks
- reconciliation becomes painful

### Prevention
- quorum-based leader election
- fencing
- only one authoritative primary
- strong orchestration and automation

## 11. SQL replication details

## MySQL

Common pattern:
- one primary handles writes
- replicas replay changes from the binary log

Typical use cases:
- read replicas for web traffic
- standby for failover
- replication tree across regions

### Example
A large ecommerce app:
- checkout writes go to primary
- product browsing can read from replicas
- admin tasks and reporting read from replicas
- critical account reads stay on primary after writes

### Interview gotchas
- async replicas can lag
- long replica queries can worsen lag
- failover automation matters
- replica reads can violate read-your-write consistency

## PostgreSQL

Common patterns:
- streaming replication for physical standby
- logical replication for selected tables or migrations
- read-only replicas for analytics or lower-priority reads

### Example
A SaaS platform:
- primary serves OLTP writes
- replica serves support search and reporting
- delayed replica supports DR
- logical replication feeds a search index or another Postgres cluster

### Interview gotchas
- primary and standby roles are clear
- logical replication is more flexible but more complex
- replica lag matters for user-facing reads

## SQL Server and Oracle style mental model

Even if not asked directly, the generic interview ideas are the same:
- primary plus standby
- read scale replicas
- sync for stronger HA
- async for DR and read scale
- failover orchestration
- lag and consistency tradeoffs

## 12. NoSQL replication details

## MongoDB replica sets

MongoDB commonly uses a replica set with:
- one primary
- one or more secondaries
- election when primary fails

```mermaid
flowchart LR
    P[MongoDB Primary] --> S1[Secondary]
    P --> S2[Secondary]
    P --> S3[Secondary]
```

### Example
A consumer app stores user profiles and sessions in MongoDB.
- writes go to primary
- secondaries provide redundancy
- some reads can go to secondaries depending on read preference and staleness tolerance

### Interview gotchas
- understand election
- understand primary vs secondary
- secondary reads can be stale
- write concern and read concern affect guarantees

## Cassandra

Cassandra uses replication factor and places copies of data across nodes, usually across racks and data centers with NetworkTopologyStrategy.

### Mental model
There is no single primary in the classic MySQL sense.
Instead, replicas are coordinated using consistency levels and partition ownership.

```mermaid
flowchart TD
    C[Client write] --> N1[Replica node 1]
    C --> N2[Replica node 2]
    C --> N3[Replica node 3]
```

### Example
A global product catalog or messaging metadata store:
- RF = 3 in a region
- writes can use QUORUM
- reads can use QUORUM
- the system tolerates node failure while keeping availability

### Interview gotchas
- talk about replication factor
- talk about consistency levels like ONE, QUORUM, ALL
- talk about multi-DC placement
- there is no simple primary plus read replica story

## DynamoDB global tables mental model

DynamoDB is managed and abstracted, but for interview purposes:
- replication can be multi-region
- conflict resolution rules matter
- latency and consistency are product-specific

Do not over-generalize DynamoDB as if it were MySQL replicas.

## Redis

Redis replication is often used for:
- caching tier availability
- standby replica
- read scaling in limited cases

But Redis replication is not a substitute for fully durable OLTP database replication unless the design explicitly accepts those tradeoffs.

## 13. SQL vs NoSQL replication interview framing

## SQL style replication
Usually:
- primary plus replicas
- simpler write path
- stronger transaction story
- replicas mainly for HA and read scaling

## NoSQL style replication
Often:
- replication factor
- multiple replica copies
- quorum semantics
- tunable consistency
- more flexible multi-node write models

### Easy rule
If the interviewer says MySQL or Postgres, think:
- primary
- replica
- lag
- failover
- read routing

If the interviewer says MongoDB or Cassandra, think:
- replica set or RF
- election or quorum
- read/write concerns
- consistency tuning

## 14. Detailed examples

## Example A: ecommerce product catalog

Need:
- high read scale
- okay with a little staleness for browsing
- write correctness for price changes

Design:
- MySQL primary for writes
- two read replicas for browsing
- primary reads for admin updates or just-after-write flows
- cache in front for hot products

Why replication helps:
- browse traffic is huge
- catalog writes are much smaller
- read replicas reduce primary load

Tradeoff:
- product page may briefly show old price if routed to a lagging replica

## Example B: user settings page

Need:
- correct read after update
- low write volume
- moderate read volume

Design:
- primary for write
- after save, read from primary or sticky session
- replicas for general browsing, not immediate post-save confirmation

Why:
- avoids stale confirmation page

## Example C: analytics dashboard

Need:
- heavy aggregation
- can tolerate delay
- should not hurt OLTP traffic

Design:
- Postgres primary for transactions
- replica or logical replication into analytics store
- dashboards read from replica or downstream warehouse

Why:
- keeps production writes safe
- dashboards can tolerate lag

## Example D: DR with delayed replica

Need:
- resilience against accidental deletes or bad migrations

Design:
- primary
- normal HA standby
- delayed replica that intentionally lags

Why:
- gives recovery window for operator mistakes
- useful for disaster recovery

## Example E: global app with Cassandra

Need:
- always-on writes
- regional failure tolerance
- high write availability

Design:
- Cassandra with RF across multiple nodes and regions
- LOCAL_QUORUM for most operations
- multi-DC topology

Why:
- no single-primary bottleneck
- high availability and locality

Tradeoff:
- consistency model is more nuanced than single-primary SQL

## Example F: MongoDB replica set for content platform

Need:
- simple operational model
- redundancy
- automatic election
- some secondary reads

Design:
- 3-member replica set
- writes to primary
- background and analytics reads from secondaries where safe

Why:
- replica set gives HA
- secondaries reduce some read pressure

Tradeoff:
- secondaries may lag

## 15. Read replicas are not free

A very common interview mistake is saying:

> I will just add read replicas

But replicas create new issues:
- lag
- routing complexity
- promotion complexity
- stale reads
- expensive cross-region traffic
- operational overhead

Use them thoughtfully.

## 16. Consistency questions to mention in interviews

Whenever replication appears, ask or state:

- Do clients require read-your-write consistency
- Can some screens tolerate stale data
- How much lag is acceptable
- Is failover automatic or manual
- What RPO and RTO are required
- Is cross-region replication needed
- Are we optimizing for reads, HA, DR, or all three

## 17. Important terms

### RPO
Recovery Point Objective.
How much data loss is acceptable on failure.

### RTO
Recovery Time Objective.
How long recovery can take.

### Standby
A replica intended for promotion during failure.

### Read replica
Replica mainly used to serve reads.

### Quorum
A majority or required subset of replicas for read or write success.

### Write concern
How many replicas must acknowledge a write, in systems like MongoDB.

### Consistency level
How many replicas participate in read or write, in systems like Cassandra.

## 18. Industry examples, publicly documented

### GitHub, MySQL
GitHub publicly says it runs classic MySQL primary and replica setups where writes go to the primary and replicas replay changes asynchronously. GitHub also uses Orchestrator for replication topology management and failover automation.

### Shopify, MySQL
Shopify publicly says it uses database replication for redundancy and failure recovery, and increasingly as a read-only source for applications. Shopify also describes replication topologies up to four hops deep and many replica sets across multiple GCP regions.

### GitLab, PostgreSQL
GitLab publicly documents a single primary plus multiple read-only replicas for PostgreSQL, delayed replication for DR, and streaming replication for OS upgrade and migration workflows.

### Netflix, Cassandra
Netflix publicly describes Cassandra as a scalable and resilient NoSQL persistence solution and discusses active-active multi-regional resiliency built on Cassandra.

## 19. Mermaid example, SQL read replica routing

```mermaid
flowchart LR
    U1[User browse traffic] --> LB[DB-aware router]
    U2[Checkout write] --> LB
    LB --> P[(Primary)]
    LB --> R1[(Read replica 1)]
    LB --> R2[(Read replica 2)]

    P --> R1
    P --> R2
```

### Routing rule
- writes to primary
- read-after-write flows to primary
- eventually consistent reads to replicas

## 20. Mermaid example, PostgreSQL standby and failover

```mermaid
flowchart TD
    A[PostgreSQL Primary] --> B[Streaming standby]
    A --> C[Read replica]
    B --> D[Promotion candidate]
```

## 21. Mermaid example, MongoDB replica set

```mermaid
flowchart LR
    P[Primary] --> S1[Secondary 1]
    P --> S2[Secondary 2]
    S1 -. election .-> P
    S2 -. election .-> P
```

## 22. Mermaid example, Cassandra replication factor

```mermaid
flowchart LR
    C[Client] --> N1[Replica A]
    C --> N2[Replica B]
    C --> N3[Replica C]
```

With RF = 3:
- one partition has three copies
- reads and writes can use consistency levels such as ONE or QUORUM

## 23. Common interview mistakes

### Mistake 1
Assuming replicas eliminate all read bottlenecks

Reality:
- replicas can lag
- some reads must still hit primary
- write bottleneck may remain

### Mistake 2
Assuming cross-region sync replication is easy

Reality:
- latency can become unacceptable
- availability tradeoffs become serious

### Mistake 3
Ignoring failover orchestration

Reality:
- promotion, discovery, fencing, and split-brain prevention matter

### Mistake 4
Treating Cassandra like MySQL replicas

Reality:
- Cassandra replication is built around RF and consistency levels, not one primary plus async followers

### Mistake 5
Forgetting application-level consistency needs

Reality:
- user profile save confirmation often should not read from a lagging replica

## 24. Strong interview answer

> I use database replication for three main goals: high availability, read scaling, and disaster recovery. In a SQL system like MySQL or PostgreSQL, my default model is a single primary with one or more replicas, usually asynchronous unless the durability requirements justify synchronous or semi-synchronous tradeoffs. I route writes and read-after-write flows to the primary, and I send eventually consistent reads to replicas. For systems like MongoDB, I think in terms of replica sets and elections, and for Cassandra I think in terms of replication factor and quorum consistency, not classic read replicas. I would also call out lag, failover, and split-brain prevention as the key tradeoffs.

## 25. One-line summary

**Replication gives you more copies of data for availability and scale, but every extra copy creates consistency, lag, and failover tradeoffs.**
