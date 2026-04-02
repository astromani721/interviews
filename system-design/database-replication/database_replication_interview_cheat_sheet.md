# Database Replication Interview Cheat Sheet

## What replication is

Replication keeps copies of data on multiple nodes for:

- high availability
- read scaling
- disaster recovery
- maintenance flexibility

## Default SQL mental model

### Primary plus replicas
- writes go to primary
- some reads go to replicas
- replica can be promoted on failure

```mermaid
flowchart LR
    P[Primary] --> R1[Replica 1]
    P --> R2[Replica 2]
```

## Async vs sync

### Async
- lower write latency
- replicas can lag
- failover may lose very recent writes

### Sync
- stronger durability
- higher write latency
- lower availability if replica ack is required

### Semi synchronous
- middle ground in some systems

## Physical vs logical

### Physical
Good for:
- full standby copy
- HA
- failover

### Logical
Good for:
- per-table replication
- migrations
- feeding read models and search indexes

## Replication lag

Always mention:
- stale reads
- read-your-write problems
- lag monitoring
- routing critical reads to primary

## Failover checklist

- detect failure
- choose best replica
- promote
- update routing
- prevent split brain

## SQL examples

### MySQL
Use primary plus read replicas for:
- web browsing
- reporting
- standby failover

### PostgreSQL
Use:
- streaming replication for standby
- logical replication for selective copy or migrations

## NoSQL examples

### MongoDB
Replica set with:
- one primary
- multiple secondaries
- election on failure

### Cassandra
Think in:
- replication factor
- multiple replicas
- quorum consistency
Not classic primary plus replica

## When to read from replica

Good:
- catalog browsing
- dashboards
- analytics
- search results that can be slightly stale

Bad:
- just-after-write confirmation
- checkout state
- account settings confirmation
- anything needing read-your-write consistency

## Public industry examples

- **GitHub** publicly describes classic MySQL primary and async replica setups, plus Orchestrator for failover
- **Shopify** publicly describes MySQL replication for redundancy, failover, and read scaling, with deep replication topologies
- **GitLab** publicly describes PostgreSQL primary plus read-only replicas and delayed replication for DR
- **Netflix** publicly describes Cassandra for active-active multi-region resiliency

## Common mistakes

- “Just add read replicas” without discussing lag
- ignoring failover mechanics
- ignoring split brain
- treating Cassandra like MySQL
- assuming replica reads are always safe

## Strong interview answer

> My default SQL answer is a single primary with one or more replicas. I use replicas for HA and eventually consistent reads, but I keep writes and read-after-write flows on the primary. I choose async replication by default for lower latency, and I move toward sync only when durability requirements justify the cost. For MongoDB I think in terms of replica sets and elections, and for Cassandra I think in terms of replication factor and consistency levels.

## One-line memory trick

**Replication improves availability and read scale, but adds lag and failover complexity.**
