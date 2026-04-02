# Database Indexing Interview Cheat Sheet

## What an index is

A data structure that helps the database find rows faster without scanning the full table.

## Why use indexes

- speed up filters
- speed up joins
- speed up sorting
- enforce uniqueness
- reduce rows scanned

## Main tradeoff

Indexes improve reads but hurt:

- inserts
- updates
- deletes
- storage
- maintenance

## Default index type

Use **B tree** unless you have a reason to choose something else.

Good for:

- equality lookups
- range queries
- sorting
- many prefix matches

## Common examples

### Lookup by email

```sql
SELECT * FROM users WHERE email = 'andy@example.com';
```

Index:

```sql
UNIQUE(email)
```

### Latest orders for a customer

```sql
SELECT *
FROM orders
WHERE customer_id = 42
ORDER BY created_at DESC
LIMIT 20;
```

Index:

```sql
(customer_id, created_at DESC)
```

### Join child rows to parent

```sql
SELECT * FROM line_items WHERE order_id = 101;
```

Index:

```sql
(order_id)
```

## Composite index rule

Column order matters.

Common heuristic:

- equality filters first
- then range
- then order by

## Leftmost prefix idea

If index is:

```sql
(customer_id, created_at, status)
```

Then these are often good:

- `WHERE customer_id = ?`
- `WHERE customer_id = ? AND created_at > ?`

These are often less useful:

- `WHERE status = ?`
- `WHERE created_at > ?`

## Covering index

If the index contains all columns the query needs, the database may avoid reading the base table row.

Example:

```sql
SELECT order_id, created_at
FROM orders
WHERE customer_id = 42;
```

Index:

```sql
(customer_id, order_id, created_at)
```

## Good candidates for indexing

- frequent WHERE columns
- JOIN keys
- ORDER BY columns
- foreign keys
- unique business identifiers

## Be careful indexing

- tiny tables
- low selectivity columns
- frequently updated columns
- too many overlapping indexes

## Common reasons index is not used

- wrong column order
- function on column
- leading wildcard search
- implicit type cast
- low selectivity
- stale statistics

## Examples

### Functional index case

Query:

```sql
WHERE LOWER(email) = 'andy@example.com'
```

Possible fix:

```sql
INDEX ON LOWER(email)
```

### Partial index case

Query:

```sql
WHERE status = 'OPEN' AND customer_id = 42
```

Possible index:

```sql
(customer_id, created_at) WHERE status = 'OPEN'
```

## What to check in the plan

- index scan vs table scan
- rows estimated vs actual
- sort present or avoided
- join strategy

## What to say in an interview

> I design indexes around real query patterns, not around columns in isolation. I usually start with B tree indexes for frequent filters, joins, and order by clauses, use composite indexes when queries combine columns, and validate improvements with an execution plan. I also watch the tradeoff, because every extra index speeds reads but adds write cost and storage overhead.

## One line memory trick

**Index the way you query, not the way the table looks.**
