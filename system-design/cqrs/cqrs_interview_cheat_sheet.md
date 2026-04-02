# CQRS Interview Cheat Sheet

## What CQRS is

CQRS means:

- **commands** change state
- **queries** read state
- they do not have to use the same model or storage shape

---

## Why use it

Use CQRS when reads and writes have very different needs.

### Writes need
- validation
- invariants
- transactions
- correctness

### Reads need
- speed
- denormalized views
- flexible filtering
- different shapes for different screens

---

## Good use cases

- ecommerce orders
- booking and reservations
- inventory and catalog
- support search
- dashboards over operational data
- workflows with many read personas

---

## Bad use cases

- small CRUD apps
- admin tools
- simple relational systems
- teams without complexity budget
- systems where eventual consistency is unacceptable and read models are not meaningfully different

---

## CQRS spectrum

### Light CQRS
- separate command and query handlers
- same database

### Medium CQRS
- separate read tables, views, or replicas

### Full CQRS
- separate write store and read store
- async projections
- maybe event sourcing

---

## Core tradeoffs

### Pros
- read and write side can scale independently
- read model can be denormalized
- command model stays small and correct
- works well with events and projections

### Cons
- more moving parts
- projection lag
- eventual consistency
- rebuild and replay complexity

---

## Typical architecture

```mermaid
flowchart LR
    A[Client] --> B[Command API]
    A --> C[Query API]
    B --> D[(Write store)]
    D --> E[Events or CDC]
    E --> F[Projection workers]
    F --> G[(Read store)]
    C --> G
```

---

## Common examples

### Orders
Commands:
- place order
- cancel order

Queries:
- customer order history
- warehouse pick list
- finance dashboard

### Booking
Commands:
- reserve seat
- cancel booking

Queries:
- seat map
- itinerary
- occupancy dashboard

### Support search
Commands:
- update order state

Queries:
- search by email, SKU, country, refund status

---

## Event sourcing vs CQRS

### CQRS
Separate command and query models

### Event sourcing
Store state changes as events

They are often combined, but they are not the same thing.

---

## Eventual consistency line

Very common in CQRS:

- command succeeds first
- read model updates shortly after

Always mention:
- lag monitoring
- read-your-write behavior
- projection rebuild strategy

---

## Practical interview answer

> I would use CQRS when the write side needs strong business rules and consistency, but the read side needs different denormalized views or much higher read scale. I would keep the command model small and invariant-focused, then build read projections shaped around the real query patterns. I would avoid CQRS for small CRUD systems because the extra moving parts are not worth it.

---

## Publicly documented examples

- **Netflix** has a public 2025 post describing **CQRS with Kafka** for Tudum
- **Zalando** has a public 2025 engineering post describing a split between ingestion and serving using **CQRS principles**
- **LMAX** is the classic public reference example
- I did **not** verify a first-party public Google or Airbnb production CQRS case strongly enough to claim it

---

## One-line memory trick

**Commands protect correctness, queries optimize retrieval.**
