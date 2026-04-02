# Database Sharding Interview Cheat Sheet

## What it is

Database sharding means splitting one logical dataset across multiple database nodes so each node stores only part of the data.

## Why use it

- increase total storage capacity
- increase total write throughput
- isolate tenants or key ranges
- scale beyond one database machine

## Important warning

Sharding is usually not the first step.

Try first:
- indexing
- query tuning
- caching
- read replicas
- table partitioning
- archiving cold data

## Core concept

The most important choice is the **shard key**.

A good shard key is:
- high cardinality
- evenly distributed
- stable
- present in common queries

## Common shard keys

- tenant_id
- user_id
- account_id
- conversation_id

## Risky shard keys

- status
- country
- signup_month
- any low cardinality field

## Strategies

| Strategy | How it works | Good for | Main problem |
|---|---|---|---|
| Range sharding | Split by key ranges | Range queries, simple logic | Hot ranges, uneven growth |
| Hash sharding | Hash key to shard | Even distribution | Range queries are hard |
| Consistent hashing | Hash ring with limited remapping | Dynamic cluster resizing | More operational complexity |
| Directory based | Lookup table maps entity to shard | Tenant moves, flexibility | Extra metadata service |

## Examples

### SaaS app
Shard by `tenant_id`.
All projects, tasks, and settings for one customer stay together.

### Social app
Shard by `user_id`.
Profiles and settings are easy, but global feed queries are hard.

### Chat app
Shard by `conversation_id`.
Reads and writes for one chat are efficient.

### Geographic system
EU data on EU cluster, US data on US cluster.
Good for latency and compliance.

## Queries that work well

Queries that include the shard key.

Example:
```sql
SELECT * FROM orders WHERE tenant_id = 42 AND order_id = 987;
```

## Queries that get harder

Global queries and cross shard joins.

Examples:
```sql
SELECT COUNT(*) FROM orders;
```

```sql
SELECT * FROM orders WHERE created_at >= '2026-03-01';
```

## Main problems

### Cross shard joins
Hard and expensive.

### Distributed transactions
Avoid if possible.
Prefer single shard transactions.

### Fan out queries
Can hit all shards and hurt latency.

### Hot shards
One shard gets much more traffic.

### Resharding
Operationally difficult.

## Good interview language

- keep most requests single shard
- choose shard key based on dominant access pattern
- avoid frequent distributed transactions
- separate OLTP from analytics
- use warehouse or search system for global queries
- plan for resharding and hot tenants

## Sharding plus replication

Very common:
- shard for horizontal scale
- replica for HA and read scaling

## Strong interview answer

> I would shard only after simpler scaling options are exhausted. I would pick a shard key that aligns with the dominant access pattern, like tenant ID or user ID, so most reads and writes stay single shard. I would explicitly call out the tradeoffs, especially cross shard joins, distributed transactions, hot shards, and resharding, and I would move global reporting to a separate analytics path rather than querying every OLTP shard.

## One line memory trick

**A shard key that fits the access pattern makes sharding workable. A bad shard key makes everything hurt.**
