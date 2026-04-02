# Database Indexing Notes

## 1. What an index is

A database index is a data structure that helps the database find rows faster without scanning the whole table.

Think of it like the index in the back of a book:

- without it, you read every page
- with it, you jump near the right page immediately

```mermaid
flowchart LR
    Q[Query: find user by email] --> I[Index lookup]
    I --> R[Matching row locations]
    R --> T[Fetch rows]
```

## 2. Why indexes matter

Indexes improve:

- query latency
- throughput for read heavy workloads
- scalability of large tables
- efficiency of joins, filters, and sorting

Without a good index, the database may do a full table scan.

### Example

Table: `users` with 50 million rows.

Query:

```sql
SELECT * FROM users WHERE email = 'andy@example.com';
```

- without index: scan many or all rows
- with index on `email`: jump directly to matching entry

## 3. The main tradeoff

Indexes speed up reads, but they add cost to:

- writes
- storage
- maintenance

Every insert, update, or delete may need to update the index too.

### Example

If a table has 8 indexes and you insert one row, the database may need to update 8 extra structures in addition to the base table.

## 4. When a database uses an index

Databases often use indexes for:

- `WHERE` filters
- `JOIN` conditions
- `ORDER BY`
- `GROUP BY`
- uniqueness constraints
- range queries
- prefix matching, depending on database and index type

### Example

```sql
SELECT order_id, total_amount
FROM orders
WHERE customer_id = 42
ORDER BY created_at DESC;
```

A composite index like:

```sql
(customer_id, created_at DESC)
```

can help with both filtering and sorting.

## 5. Full table scan vs index scan

### Full table scan

The database reads many or all rows.

Good enough when:

- table is tiny
- query returns most of the table anyway
- index would not be selective enough

### Index scan

The database uses the index to narrow down the search.

Good when:

- result set is small relative to the table
- predicate is selective
- index matches the query pattern

```mermaid
flowchart TD
    A[Query arrives] --> B{Useful index exists?}
    B -- No --> C[Full table scan]
    B -- Yes --> D[Index scan]
    D --> E[Fetch matching rows]
```

## 6. Common index types

## B tree index

This is the most common general purpose index type in relational databases.

Good for:

- equality lookups
- range queries
- sorting
- prefix matching in many cases

### Examples

```sql
WHERE id = 123
WHERE price BETWEEN 10 AND 50
ORDER BY created_at
WHERE last_name LIKE 'Sm%'
```

## Hash index

Good mainly for equality lookups.

### Example

```sql
WHERE session_id = 'abc123'
```

Usually not good for range queries.

## Bitmap index

Useful in some analytical workloads with low cardinality columns.

### Example

Column `status` has only values:

- active
- inactive
- suspended

Can work well in read heavy warehouse style systems.

## Full text index

Useful for keyword search inside text.

### Example

Searching articles for words like:

- "distributed systems"
- "microservices"

## Specialized indexes

Depending on database:

- GIN
- GiST
- inverted indexes
- geospatial indexes
- vector indexes

### Example

- geospatial index for "restaurants within 2 miles"
- vector index for semantic similarity search

## 7. Clustered vs non clustered indexes

## Clustered index

The table data itself is stored in the order of the clustered index, conceptually.

There is usually one clustered order.

### Example

If `orders` is clustered by `order_id`, rows with nearby `order_id` values are stored near each other.

Benefits:

- very fast primary key lookups
- good range reads on clustered column

## Non clustered index

A separate structure that points to rows in the table.

You can have many of these.

### Example

- clustered by `order_id`
- non clustered index on `customer_id`
- non clustered index on `(customer_id, created_at)`

## 8. Primary key index

Most relational databases index the primary key.

### Example

```sql
CREATE TABLE users (
  id BIGINT PRIMARY KEY,
  email TEXT NOT NULL,
  created_at TIMESTAMP NOT NULL
);
```

Now this is fast:

```sql
SELECT * FROM users WHERE id = 1001;
```

## 9. Unique index

A unique index enforces uniqueness and speeds lookups.

### Example

```sql
CREATE UNIQUE INDEX idx_users_email ON users(email);
```

Benefits:

- fast email lookup
- database guarantees no duplicate emails

## 10. Composite indexes

A composite index covers more than one column.

### Example

```sql
CREATE INDEX idx_orders_customer_created
ON orders(customer_id, created_at DESC);
```

This helps queries like:

```sql
SELECT *
FROM orders
WHERE customer_id = 42
ORDER BY created_at DESC
LIMIT 20;
```

## 11. Leftmost prefix rule

For many B tree composite indexes, the order of columns matters.

If you have:

```sql
(customer_id, created_at, status)
```

then queries can usually benefit from the left side first.

### Often good

```sql
WHERE customer_id = 42
WHERE customer_id = 42 AND created_at > '2026-01-01'
WHERE customer_id = 42 AND created_at > '2026-01-01' AND status = 'PAID'
```

### Often less useful

```sql
WHERE created_at > '2026-01-01'
WHERE status = 'PAID'
```

because those skip the leftmost leading column.

## 12. Column order in composite indexes

Put columns in an order that matches the query pattern.

Common heuristic:

- equality filters first
- then range filters
- then sorting columns

### Example A

Query:

```sql
WHERE tenant_id = 7 AND status = 'OPEN' AND created_at > '2026-01-01'
ORDER BY created_at DESC
```

Possible index:

```sql
(tenant_id, status, created_at DESC)
```

### Example B

Query:

```sql
WHERE created_at > '2026-01-01' AND tenant_id = 7
```

This may still benefit, but the main optimization goal is often driven by equality predicates first.

## 13. Covering indexes

A covering index contains all columns needed by a query, so the database may not need to fetch the base table row.

### Example

Query:

```sql
SELECT order_id, created_at
FROM orders
WHERE customer_id = 42;
```

Index:

```sql
(customer_id, order_id, created_at)
```

The database may answer directly from the index.

Benefits:

- fewer random reads
- faster query execution

Tradeoff:

- wider index
- more storage
- more write overhead

## 14. Good candidates for indexes

Index columns that are:

- used often in filters
- used in joins
- used in sorting
- highly selective, often
- part of uniqueness constraints

### Examples

Good candidates:

- `users.email`
- `orders.customer_id`
- `orders.created_at`
- `payments.transaction_id`
- `line_items.order_id`

## 15. Bad index candidates, sometimes

Indexing is not always helpful for:

- tiny tables
- columns with very low selectivity, sometimes
- columns rarely used in queries
- highly volatile columns updated constantly
- too many overlapping indexes

### Example

Column `is_deleted` only has values `true` or `false`.

If most rows are `false`, then an index on just `is_deleted` may not help much for OLTP queries.

## 16. Selectivity

Selectivity means how well a filter narrows the data.

High selectivity means very few rows match.

### Example

- `email = 'andy@example.com'` is highly selective
- `country = 'US'` may be much less selective

Highly selective predicates often benefit more from indexes.

## 17. Range queries

B tree indexes are usually good for ranges.

### Examples

```sql
WHERE created_at >= '2026-03-01' AND created_at < '2026-04-01'
WHERE amount BETWEEN 100 AND 500
WHERE score > 9000
```

## 18. Indexes and sorting

An index can help avoid an expensive sort when it matches the `ORDER BY`.

### Example

```sql
SELECT *
FROM events
WHERE tenant_id = 9
ORDER BY occurred_at DESC
LIMIT 100;
```

Index:

```sql
(tenant_id, occurred_at DESC)
```

This lets the database read rows in the right order directly.

## 19. Indexes and joins

Indexes are extremely important for joins.

### Example

```sql
SELECT o.order_id, c.name
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id
WHERE c.customer_id = 42;
```

Helpful indexes:

- `customers(customer_id)`
- `orders(customer_id)`

Without them, join performance can degrade badly.

## 20. Foreign key indexing

Databases do not always automatically index foreign keys.

### Example

`line_items.order_id` references `orders.order_id`.

If you often query line items by order, add:

```sql
CREATE INDEX idx_line_items_order_id ON line_items(order_id);
```

Useful for:

- joins
- parent child reads
- deletes or updates on parent tables in some systems

## 21. Too many indexes

Over indexing causes problems.

### Costs

- slower inserts
- slower updates
- slower deletes
- more disk usage
- more memory usage
- more vacuum or maintenance work, depending on database

### Example

An `orders` table with 20 indexes may perform well on some reads but suffer badly on write throughput.

## 22. Write overhead example

Suppose you run:

```sql
INSERT INTO orders(order_id, customer_id, status, created_at, total_amount)
VALUES (101, 42, 'PAID', NOW(), 99.99);
```

If the table has indexes on:

- `order_id`
- `customer_id`
- `status`
- `created_at`
- `(customer_id, created_at)`
- `(status, created_at)`

then the database updates all of those structures.

## 23. Index maintenance and fragmentation

Indexes can become fragmented or bloated depending on the engine and workload.

Typical maintenance tasks may include:

- rebuilding indexes
- reindexing
- vacuuming
- updating statistics

Exact commands depend on the database.

## 24. Statistics and query planner

The database optimizer uses statistics to decide whether to use an index.

If statistics are stale, the planner may choose a bad plan.

### Example

A table recently grew from 100,000 rows to 100 million rows, but stats were not updated.

The planner may underestimate costs and choose a poor execution path.

## 25. Reading execution plans

You should use the database execution plan to confirm index usage.

### What to look for

- index scan vs table scan
- index seek vs scan, depending on database terminology
- estimated rows vs actual rows
- sort operations
- join type
- filter pushdown

### Example reasoning

If a query still does a full scan after you added an index, possible reasons include:

- predicate is not selective enough
- wrong column order
- function wrapped around indexed column
- type mismatch
- stale statistics

## 26. Common reasons an index is not used

### Function on indexed column

```sql
WHERE LOWER(email) = 'andy@example.com'
```

A plain index on `email` may not help.

Possible fix:

- store normalized value
- use a functional index, if supported

### Type mismatch

```sql
WHERE user_id = '42'
```

If `user_id` is numeric, implicit casts may hurt plan quality in some systems.

### Leading wildcard

```sql
WHERE name LIKE '%smith'
```

A standard B tree index often cannot help much.

### Wrong composite order

Index exists on `(customer_id, created_at)` but query filters only on `created_at`.

## 27. Functional and expression indexes

Some databases let you index expressions.

### Example

```sql
CREATE INDEX idx_users_lower_email ON users(LOWER(email));
```

Then this can be fast:

```sql
SELECT * FROM users WHERE LOWER(email) = 'andy@example.com';
```

## 28. Partial indexes

Some databases support indexing only a subset of rows.

### Example

```sql
CREATE INDEX idx_open_orders
ON orders(customer_id, created_at)
WHERE status = 'OPEN';
```

Good when:

- one subset is queried very often
- you want a smaller, more targeted index

### Example query

```sql
SELECT *
FROM orders
WHERE status = 'OPEN' AND customer_id = 42
ORDER BY created_at DESC;
```

## 29. Partitioning vs indexing

Partitioning and indexing solve different problems.

- partitioning reduces the data searched by splitting large tables
- indexing speeds lookup within a partition or table

### Example

Huge `events` table partitioned by month.

Query for March 2026 only touches one partition, then still uses an index on `(tenant_id, occurred_at)` inside that partition.

## 30. OLTP examples

## Example A: user login

Query:

```sql
SELECT user_id, password_hash
FROM users
WHERE email = 'andy@example.com';
```

Index:

```sql
UNIQUE(email)
```

Why:

- fast lookup by email
- uniqueness enforcement

## Example B: latest orders for a customer

Query:

```sql
SELECT order_id, total_amount, created_at
FROM orders
WHERE customer_id = 42
ORDER BY created_at DESC
LIMIT 20;
```

Index:

```sql
(customer_id, created_at DESC)
```

Why:

- filter by customer
- serve newest orders first
- limit early

## Example C: payment by transaction id

Query:

```sql
SELECT *
FROM payments
WHERE transaction_id = 'txn_123';
```

Index:

```sql
UNIQUE(transaction_id)
```

## Example D: open tickets for an agent

Query:

```sql
SELECT ticket_id, priority, updated_at
FROM tickets
WHERE assignee_id = 100 AND status = 'OPEN'
ORDER BY updated_at DESC;
```

Index:

```sql
(assignee_id, status, updated_at DESC)
```

## Example E: line items for an order

Query:

```sql
SELECT * FROM line_items WHERE order_id = 101;
```

Index:

```sql
(order_id)
```

## 31. Analytics examples

## Example A: daily revenue by date range

Query:

```sql
SELECT order_date, SUM(total_amount)
FROM orders
WHERE order_date >= '2026-03-01' AND order_date < '2026-04-01'
GROUP BY order_date;
```

Helpful index might be:

```sql
(order_date)
```

But in some warehouses, partitioning or columnar storage may matter more than classic B tree indexing.

## Example B: filter by region and date

Query:

```sql
SELECT *
FROM sales
WHERE region = 'US' AND sale_date >= '2026-01-01';
```

Possible index:

```sql
(region, sale_date)
```

## 32. Search examples

## Prefix search

```sql
WHERE last_name LIKE 'Sm%'
```

A B tree index may help in many systems.

## Contains search

```sql
WHERE description LIKE '%wireless earbuds%'
```

Usually better served by a full text or inverted index.

## 33. Geospatial example

Query:

- find all drivers within 3 km of rider

This often needs a specialized geospatial index, not a standard B tree on latitude and longitude separately.

## 34. Time series example

Query:

```sql
SELECT *
FROM metrics
WHERE host_id = 10 AND ts >= NOW() - INTERVAL '1 hour'
ORDER BY ts DESC;
```

Possible index:

```sql
(host_id, ts DESC)
```

## 35. Anti patterns

### Index every column

Bad because write cost and storage explode.

### Ignore query patterns

Indexes should support real queries, not hypothetical ones.

### Duplicate overlapping indexes

Example:

- `(customer_id)`
- `(customer_id, created_at)`
- `(customer_id, created_at, status)`

Sometimes you need fewer than you think. Review overlap carefully.

### Never checking plans

An index is only useful if the planner actually uses it and the workload benefits.

## 36. Practical workflow for adding an index

1. Identify the slow query
2. Inspect the execution plan
3. Look at filters, joins, and sorting
4. Design an index around the actual query pattern
5. Test read improvement and write impact
6. Watch production metrics
7. Remove redundant indexes later if needed

## 37. Metrics to watch

- query latency
- rows scanned
- buffer or page reads
- index size
- write latency
- dead tuples or fragmentation, depending on engine
- cache hit ratio at DB level

## 38. Good interview answer

> I add indexes to support real query patterns, especially frequent filters, joins, and sorts. My default choice is usually a B tree index, and for multi column queries I choose column order based on equality filters first, then ranges and ordering needs. I always balance read improvement against write cost, storage, and maintenance overhead, and I validate the result with an execution plan rather than assuming the index will be used.

## 39. One line memory trick

Indexes trade extra write cost and storage for much faster reads.
