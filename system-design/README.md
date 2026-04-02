# System Design Interview Patterns

Quick reference for 11 core system design patterns. Each topic has detailed notes and a condensed interview cheat sheet.

---

## Patterns

### [API Gateway](api-gateway/)
The front door to backend services. Handles routing, auth, throttling, request validation, and hides internal topology.
- [Notes](api-gateway/api_gateway_notes.md)
- [Cheat Sheet](api-gateway/api_gateway_interview_cheat_sheet.md)

---

### [Caching](caching/)
Stores data closer to where it's needed so repeated reads are faster and the source of truth gets less traffic. Reduces latency, database load, and cost.
- [Notes](caching/caching_notes.md)
- [Cheat Sheet](caching/caching_interview_cheat_sheet.md)

---

### [Circuit Breaker](circuit-breaker/)
Stops repeated calls to a failing dependency so the caller can fail fast, protect its own resources, and avoid cascading failures. Has three states: Closed, Open, and Half-Open.
- [Notes](circuit-breaker/circuit_breaker_notes.md)
- [Cheat Sheet](circuit-breaker/circuit_breaker_interview_cheat_sheet.md)

---

### [CQRS](cqrs/)
Command Query Responsibility Segregation — separates commands (writes) from queries (reads) so each can use a different model or storage shape optimized for its workload.
- [Notes](cqrs/cqrs_notes.md)
- [Cheat Sheet](cqrs/cqrs_interview_cheat_sheet.md)

---

### [Database Indexing](database-indexing/)
A data structure that helps the database find rows faster without full table scans. Speeds up filters, joins, and sorting at the cost of write overhead and storage.
- [Notes](database-indexing/database_indexing_notes.md)
- [Cheat Sheet](database-indexing/database_indexing_interview_cheat_sheet.md)

---

### [Database Replication](database-replication/)
Keeps copies of data on multiple nodes for high availability, read scaling, disaster recovery, and maintenance flexibility. Typically uses a primary-plus-replicas model.
- [Notes](database-replication/database_replication_notes.md)
- [Cheat Sheet](database-replication/database_replication_interview_cheat_sheet.md)

---

### [Database Sharding](database-sharding/)
Splits one logical dataset across multiple database nodes so each node stores only a partition of the data. Increases total storage capacity and write throughput beyond a single machine.
- [Notes](database-sharding/database_sharding_notes.md)
- [Cheat Sheet](database-sharding/database_sharding_interview_cheat_sheet.md)
- [DynamoDB Hot Partition Note](database-sharding/dynamodb_hot_partition_celebrity_note.md)

---

### [Load Balancing](load-balancing/)
Sits in front of multiple backends and spreads traffic across them to improve scalability, availability, and resilience.
- [Notes](load-balancing/load_balancing_notes.md)
- [Cheat Sheet](load-balancing/load_balancing_interview_cheat_sheet.md)

---

### [Message Queues](message-queues/)
Decouples producers from consumers using async messaging. Core patterns: work queue, fanout event, and durable replayable event stream — the use case determines the tool.
- [Notes](message-queues/message_queues_notes.md)
- [Cheat Sheet](message-queues/message_queues_interview_cheat_sheet.md)

---

### [Rate Limiting](rate-limiting/)
Controls how many requests a client can make in a time window to protect backend systems, prevent abuse, enforce fairness, and isolate noisy clients.
- [Notes](rate-limiting/rate_limiting_notes.md)
- [Cheat Sheet](rate-limiting/rate_limiting_interview_cheat_sheet.md)

---

### [Service Discovery](service-discovery/)
Lets services find each other dynamically without hardcoding IPs. Essential when instances autoscale or pods/tasks restart frequently.
- [Notes](service-discovery/service_discovery_notes.md)
- [Cheat Sheet](service-discovery/service_discovery_interview_cheat_sheet.md)
