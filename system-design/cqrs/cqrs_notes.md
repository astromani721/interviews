# CQRS Notes

## 1. What CQRS is

CQRS stands for **Command Query Responsibility Segregation**.

The core idea is simple:

- **commands** change state
- **queries** read state
- you do **not** force both to use the exact same model, code path, or datastore

In a basic CRUD design, the same service and same schema often handle both reads and writes.

In CQRS, you separate them.

```mermaid
flowchart LR
    U[User or client] --> A[API layer]
    A --> C[Command side]
    A --> Q[Query side]
    C --> W[(Write model / primary store)]
    W --> E[Events or change stream]
    E --> R[(Read model / projection store)]
    Q --> R
```

---

## 2. Why CQRS exists

Reads and writes often have **very different needs**.

### Writes usually need
- validation
- business rules
- invariants
- transactions
- strong consistency
- smaller, focused aggregates

### Reads usually need
- simple lookup shape
- denormalized results
- low latency
- flexible filtering
- aggregation across entities
- separate scaling

CQRS lets you optimize both sides independently.

---

## 3. The simplest way to think about it

### Command side
Handles actions like:
- create order
- cancel order
- update shipping address
- approve refund

### Query side
Handles reads like:
- get order details
- list orders by customer
- show dashboard totals
- search orders by status and date

The command side protects correctness.  
The query side optimizes retrieval.

---

## 4. CQRS does not always mean two databases

A common misconception is:

> CQRS always means two separate databases and full event sourcing

That is false.

CQRS can be:

### Light CQRS
- same database
- separate command handlers and query handlers
- maybe different tables or views
- maybe read replicas

### Full CQRS
- different write and read models
- asynchronous projections
- separate stores
- maybe event sourcing

You can apply CQRS gradually.

```mermaid
flowchart TD
    A[CQRS spectrum] --> B[Light CQRS]
    A --> C[Medium CQRS]
    A --> D[Full CQRS]
    B --> B1[Separate commands and queries in code]
    C --> C1[Separate read model tables or views]
    D --> D1[Separate stores plus events plus projections]
```

---

## 5. CRUD vs CQRS

## CRUD style

```mermaid
flowchart LR
    U[Client] --> S[Single service]
    S --> DB[(Single relational model)]
    S --> DB
```

### Strengths
- simple
- fewer moving parts
- easier to reason about
- good default for most systems

### Weaknesses
- read and write concerns get mixed
- query performance may fight write correctness
- schema often becomes a compromise

---

## CQRS style

```mermaid
flowchart LR
    U[Client] --> API[API]
    API --> CMD[Command handlers]
    API --> QRY[Query handlers]
    CMD --> WDB[(Write store)]
    WDB --> EV[Events or CDC]
    EV --> PROJ[Projection workers]
    PROJ --> RDB[(Read store)]
    QRY --> RDB
```

### Strengths
- independent scaling
- read model can be denormalized
- command model can stay small and correct
- easier to support many read patterns
- works well with events and projections

### Weaknesses
- more complexity
- eventual consistency on reads, in many setups
- more infrastructure
- projection lag and repair become real concerns

---

## 6. Example 1: ecommerce orders

This is the classic CQRS example.

## Command side
Operations:
- place order
- cancel order
- refund order
- change shipping address

Write model:
- Order aggregate
- payment and inventory rules
- transaction boundaries

## Query side
Reads:
- order detail page
- customer order history
- warehouse pick list
- finance dashboard
- customer support search

The query side may want very different shapes:
- one table for customer history
- another materialized view for warehouse
- another aggregate view for dashboards

### Why CQRS fits
The command side is about correctness.  
The query side is about fast, varied access patterns.

```mermaid
flowchart LR
    C1[PlaceOrder command] --> O[(Order write store)]
    O --> E[OrderPlaced event]
    E --> P1[Customer history projection]
    E --> P2[Warehouse projection]
    E --> P3[Finance projection]
    P1 --> R1[(Customer orders read DB)]
    P2 --> R2[(Warehouse read DB)]
    P3 --> R3[(Finance read DB)]
```

### Concrete example
A warehouse screen might need:

- order_id
- sku list
- quantities
- picking priority
- shelf location

A customer screen might need:

- order_id
- status
- delivery ETA
- payment status
- return eligibility

Those are not the same model.

---

## 7. Example 2: ride sharing

## Command side
- request ride
- accept ride
- cancel trip
- complete trip
- rate driver

## Query side
- current trip status
- rider trip history
- driver earnings dashboard
- ops real-time monitoring map

### Why CQRS fits
Trip state transitions require correctness and invariants.  
The read side often needs denormalized, low-latency views for different actors.

---

## 8. Example 3: ticketing or booking

## Command side
- reserve seat
- pay for booking
- cancel booking

## Query side
- seat map
- event page
- booking history
- venue occupancy dashboard

### Why CQRS fits
Write rules are strict, but query needs are broad and high volume.

---

## 9. Example 4: social feed

## Command side
- create post
- delete post
- follow user
- like post

## Query side
- home feed
- profile feed
- trending posts
- analytics

### Why CQRS can help
The write side can emit events.  
The read side can build feed projections, trend counters, and profile summaries.

Be careful though:
feed systems also need ranking, caching, and fanout choices. CQRS alone is not the whole answer.

---

## 10. Example 5: banking or ledger style systems

CQRS is often attractive when:
- commands must preserve business invariants
- query needs are varied
- auditability matters
- event sourcing may be useful

## Command side
- transfer funds
- post ledger entry
- reverse transaction

## Query side
- account summary
- monthly statement
- internal audit view
- fraud analysis view

### Caution
CQRS can help, but this is high-stakes.  
You still need strong transactional design, idempotency, and careful consistency rules.

---

## 11. Read models and projections

A **projection** is a read-optimized representation derived from write-side changes.

Examples:
- `customer_order_history`
- `product_inventory_summary`
- `sales_by_day`
- `driver_current_status`

A projection worker might consume:
- domain events
- CDC stream
- write-side table changes

```mermaid
flowchart LR
    W[(Write store)] --> C[Change stream or events]
    C --> P1[Projection worker A]
    C --> P2[Projection worker B]
    C --> P3[Projection worker C]
    P1 --> R1[(Customer read model)]
    P2 --> R2[(Search read model)]
    P3 --> R3[(Analytics read model)]
```

### Benefits
- query model can be denormalized
- query model can be tailored to one screen or one API
- different teams can own different projections

### Risks
- projection lag
- broken projections
- replay and rebuild complexity

---

## 12. Synchronous vs asynchronous CQRS

## Synchronous CQRS
Command writes data, then updates read model in the same request path.

### Pros
- fresher reads
- simpler mental model

### Cons
- tighter coupling
- less scalable
- harder to isolate failures

---

## Asynchronous CQRS
Command commits to the write model, then events or CDC update the read model later.

### Pros
- decoupled
- scalable
- easier to add projections

### Cons
- eventual consistency
- lag
- replay and monitoring are required

```mermaid
sequenceDiagram
    participant Client
    participant Command
    participant WriteStore
    participant Stream
    participant Projector
    participant ReadStore

    Client->>Command: PlaceOrder
    Command->>WriteStore: Commit order
    WriteStore-->>Client: Success
    WriteStore->>Stream: OrderPlaced
    Stream->>Projector: Event
    Projector->>ReadStore: Update read model
```

---

## 13. Eventual consistency in CQRS

A very common CQRS tradeoff is:

- command succeeds now
- read model catches up shortly after

So immediately after `PlaceOrder`, the command side knows the order exists, but the customer history page may take a moment to show it.

### How teams handle this
- show success from command response
- redirect to query page with retry
- use optimistic UI
- read from command-side store for a short period
- show “processing” status
- monitor projection lag

---

## 14. When CQRS is a good fit

CQRS is useful when:

- reads and writes have very different scaling patterns
- queries are numerous and specialized
- writes need strict business invariants
- you want denormalized read models
- you want event-driven projections
- many teams or products need different views of the same domain
- one read schema would become a painful compromise

### Great fits
- commerce order systems
- inventory and catalog systems
- booking and reservation systems
- workflow or approval systems
- dashboards over operational events
- systems with multiple read personas

---

## 15. When CQRS is overkill

Do not reach for CQRS just because it sounds advanced.

Avoid it when:
- CRUD is enough
- read and write models are similar
- the domain is small
- the team is small and complexity budget is limited
- eventual consistency would hurt too much
- you do not actually need multiple read models

### Example where CRUD is better
Internal admin app:
- create user
- update user
- list users
- simple filters
- low scale

A normal relational service is probably better.

---

## 16. CQRS plus event sourcing

CQRS and event sourcing are related, but not the same.

### CQRS
Separate command and query responsibilities

### Event sourcing
Store state changes as events, then rebuild state from them

They are often combined because:
- command side emits events naturally
- read side projections can be built from those events

But you can have:
- CQRS without event sourcing
- event sourcing without a large separate read system
- plain CRUD with neither

```mermaid
flowchart TD
    A[CQRS] --> B[Separate command and query models]
    C[Event Sourcing] --> D[State stored as events]
    A --> E[Can be combined]
    C --> E
```

---

## 17. CQRS plus read replicas

A lighter form of CQRS is:

- primary DB handles writes
- replica or read-optimized tables handle queries
- command and query code paths are separate

This is often a pragmatic midpoint.

### Example
- command side writes to Postgres primary
- query side reads from Postgres replica plus materialized views

That is not “full CQRS with projections everywhere,” but it is still useful separation.

---

## 18. CQRS plus search

A common pattern:

- write side stores canonical product or order state
- projection worker pushes a flattened read model into Elasticsearch or OpenSearch
- query side uses search index

### Example
Customer support wants:
- search by email
- search by order_id
- search by SKU
- search by date range and refund status

That search view is different from the write model.

---

## 19. Common implementation patterns

### Pattern A: same service, separate handlers
- `/commands/...`
- `/queries/...`
- same DB or related stores

### Pattern B: separate modules
- command module
- query module
- same deployment, clearer boundaries

### Pattern C: separate services
- write service
- read service
- event bus between them

### Pattern D: projection pipelines
- command side emits events
- multiple projectors build different read stores

---

## 20. Common problems

### 1. Projection lag
Read model falls behind.

### 2. Broken projectors
Bad code corrupts or stalls a read model.

### 3. Rebuild pain
You need a way to replay from events or re-sync from source data.

### 4. Dual-write mistakes
Teams update write DB and read DB independently in the same code path without a reliable mechanism.

### 5. Read-your-write surprises
User submits a command, then immediately queries stale data.

### 6. Too many projections
Every team builds a custom projection and operational complexity explodes.

---

## 21. How to make CQRS safer

- make consumers and projectors idempotent
- monitor lag and failures
- keep projection rebuild strategy
- version events carefully
- keep command invariants tight
- keep query projections disposable
- document consistency expectations per API

---

## 22. API design in CQRS

You do not need special “CQRS protocols.”  
Often it is just API design discipline.

### Example
Commands:
- `POST /orders`
- `POST /orders/{id}/cancel`
- `POST /refunds`

Queries:
- `GET /orders/{id}`
- `GET /customers/{id}/orders`
- `GET /dashboards/sales`

Notice the mindset:
- commands are intention-oriented
- queries are retrieval-oriented

---

## 23. Industry examples, publicly documented

I found a few **publicly documented** examples that are safe to cite.

### Netflix
Netflix has a 2025 engineering post titled **“Netflix Tudum Architecture: from CQRS with Kafka to CQRS with RAW Hollow”**, which is a direct public example of CQRS in production. Their older Downloads posts also discuss event sourcing and projection-style patterns that fit the same family.  

### Zalando
Zalando’s 2025 engineering post on its Product Read API says the organization restructured around **CQRS principles**, splitting product data ingestion from product data serving. The post describes separate command and query responsibilities very explicitly.  

### LMAX
LMAX is the classic public case study. Martin Fowler’s write-up explains an architecture built around event sourcing with a central business logic processor and downstream consumers, and it is widely treated as a canonical CQRS/event-sourcing example.

### Google and Airbnb
I did **not** find a clear first-party public engineering post showing that Google or Airbnb use CQRS in a named, production case the way Netflix and Zalando do. Google Cloud docs discuss CQRS as a pattern and show how to build it, but that is product guidance, not a public case study about Google’s own production systems. Airbnb has many engineering posts, but I could not verify a first-party CQRS case quickly enough to claim one confidently.

That means:
- **Netflix** and **Zalando** are strong public examples
- **LMAX** is the classic reference example
- **Google** and **Airbnb** should be treated as “not publicly verified here”

---

## 24. Example architecture: order service with CQRS

```mermaid
flowchart TD
    A[Client] --> B[Command API]
    A --> C[Query API]

    B --> D[Order aggregate]
    D --> E[(Write DB)]
    E --> F[Order events]

    F --> G[Projector: customer history]
    F --> H[Projector: support search]
    F --> I[Projector: finance metrics]

    G --> J[(Customer history DB)]
    H --> K[(Search index)]
    I --> L[(Analytics store)]

    C --> J
    C --> K
    C --> L
```

### Why this is useful
- write side stays strict
- read side serves multiple screens and personas
- each projection is optimized for one job

---

## 25. Example architecture: booking system

```mermaid
flowchart LR
    U[User] --> CMD[Booking command API]
    U --> QRY[Booking query API]

    CMD --> W[(Booking write store)]
    W --> EV[Booking events]
    EV --> P1[Seat map projector]
    EV --> P2[Customer itinerary projector]
    EV --> P3[Venue occupancy projector]

    P1 --> R1[(Seat map read store)]
    P2 --> R2[(Itinerary read store)]
    P3 --> R3[(Ops dashboard)]
    QRY --> R1
    QRY --> R2
    QRY --> R3
```

### Why this is useful
- command side protects reservation correctness
- query side supports very different screens
- dashboards do not slow down booking writes

---

## 26. Example architecture: support search

Write side:
- order service writes canonical order state

Read side:
- projection pushes flattened docs into search index

### Search document example
- order_id
- customer_email
- sku_list
- total
- shipping_country
- refund_status
- payment_status
- last_updated_at

That search document is not the same as the write-side aggregate, and that is okay.

---

## 27. Interview framing

A strong answer sounds like this:

> I would use CQRS when the write side needs strong business rules and consistency, but the read side needs different shapes, denormalized views, or independent scaling. I would keep the command side small and correctness-focused, and build one or more read projections optimized for the actual query patterns. I would only pay this complexity cost if the read and write workloads are meaningfully different.

---

## 28. One-line summary

**CQRS separates the model that changes state from the model that serves reads, so each side can be designed for its own job.**
