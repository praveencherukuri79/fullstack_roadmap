## Chapter 10 — Databases

### SQL (must be strong)

- **Data modeling / normalization**: Design tables to reduce inconsistency; denormalize intentionally for performance.  
  **Real‑world signal**: Duplicate “source of truth” fields drift over time.

- **Indexes**: Data structures to speed reads (at cost of writes/storage).  
  **Real‑world signal**: Slow queries become fast with the right index; too many indexes slow writes.

- **Execution plans**: How the DB decides to run your query.  
  **Real‑world signal**: You must read `EXPLAIN` to fix real production slowness.

- **Joins**: Combine tables; know join types and cardinality.  
  **Real‑world signal**: Wrong join explodes row counts and burns CPU/memory.

- **Window functions**: Analytics without collapsing rows (`ROW_NUMBER`, `SUM() OVER`).  
  **Real‑world signal**: Reporting queries become simpler and faster.

- **Transactions / locks / deadlocks / isolation levels**: Correctness under concurrency.  
  **Real‑world signal**: “It only fails under load” is usually a transaction/locking issue.

- **Replication / sharding concepts**: Scale reads with replicas; shard when one node can’t handle the dataset.  
  **Real‑world signal**: Replication lag causes stale reads; sharding complicates queries.

#### Snippet: index + explain (PostgreSQL-style)

```sql
-- Query pattern: find orders by user and recent date.
CREATE INDEX idx_orders_user_created_at ON orders(user_id, created_at DESC);

EXPLAIN ANALYZE
SELECT id, total_cents
FROM orders
WHERE user_id = 'u_123'
ORDER BY created_at DESC
LIMIT 20;
```

---

### NoSQL

- **Key‑value stores**: Simple get/set (Redis).  
  **Real‑world signal**: Caches, rate limiting, session storage.

- **Document databases**: JSON-like documents (MongoDB).  
  **Real‑world signal**: Flexible schemas; be careful with unbounded document growth.

- **Column stores**: Wide-column (Cassandra) for high write throughput and large-scale distribution.  
  **Real‑world signal**: Model queries first; joins are limited.

- **Time‑series DBs**: Optimized for metrics/events over time (Prometheus, Influx).  
  **Real‑world signal**: Observability pipelines depend on these.

- **CAP theorem / eventual consistency**: You trade off consistency vs availability under partitions; many NoSQL systems are eventually consistent.  
  **Real‑world signal**: “Read after write” might fail unless you use quorum/consistency knobs.

#### Snippet: Redis rate limiter (concept)

```lua
-- Lua script idea: increment counter + set TTL atomically
-- INCR key; if value==1 then EXPIRE key windowSeconds; return value
```

---

### ORM (across SQL/NoSQL adapters)

- **Entity lifecycle**: Managed/detached/transient affects when updates happen.  
  **Real‑world signal**: “Why did it update?” because ORM flushes at transaction boundaries.

- **Lazy vs eager loading**: Lazy defers; eager loads upfront.  
  **Real‑world signal**: Lazy is convenient but causes N+1; eager can over-fetch.

- **Caching / query optimization / native queries**: Know when to drop down to SQL.  
  **Real‑world signal**: “ORM is slow” usually means “queries are bad.”

#### Snippet: DTO query to avoid heavy entity graphs (JPA-style)

```java
// Select only what you need, avoid loading huge graphs:
@Query("select new com.acme.UserRow(u.id, u.email) from User u where u.status='ACTIVE'")
List<UserRow> listActiveUsers();
```

---

### Interview questions (no-coding) — with answers

1) **How do you decide what to index?**  
**Answer:** Index columns used in filters, joins, and sort orders—based on real query patterns. Real-world: indexing “everything” slows writes; indexing nothing makes reads slow. The best teams start from top slow queries and design compound indexes that match the where/order by patterns.

2) **What does an execution plan tell you that a query cannot?**  
**Answer:** It reveals how the DB will actually execute: index scans vs sequential scans, join strategies, estimated vs actual rows. Real-world: a query that “looks fine” can do a full table scan because statistics are stale or the index doesn’t match the predicate order.

3) **Why do transactions matter even when “the DB is reliable”?**  
**Answer:** Transactions define correctness under concurrency: atomicity and isolation. Real-world: without proper transaction boundaries, two concurrent checkouts can both decrement inventory and oversell; without isolation you can read partial states and make bad decisions.

4) **How do deadlocks happen in databases?**  
**Answer:** Two transactions lock resources in different order and then wait on each other. Real-world: transaction A updates rows 1 then 2; transaction B updates 2 then 1. Under load, deadlocks appear; the fix is consistent ordering or smaller transactions.

5) **When does eventual consistency show up as a user-visible issue?**  
**Answer:** When users expect read-after-write and the system can’t guarantee it. Real-world: user updates profile, refreshes immediately, and sees old data because a replica is lagging or a cache is stale.

6) **Replication: what problems does it solve, and what new problems does it introduce?**  
**Answer:** Solves read scaling and failover; introduces replication lag, split-brain risk, and complexity in read routing. Real-world: analytics dashboards reading from replicas can show stale counts; write paths must handle failover correctly.

7) **Sharding: why do teams postpone it as long as possible?**  
**Answer:** It complicates queries, joins, transactions, and operations. Real-world: once data is split across shards, “simple reporting query” becomes a distributed aggregation problem and requires new tooling and patterns.

8) **How do ORMs cause performance problems even when code “looks clean”?**  
**Answer:** They can hide queries, over-fetch data, and trigger N+1 patterns. Real-world: a page rendering a list triggers dozens of lazy loads; the code reads like property access but it’s doing DB work.

9) **What’s your strategy for separating OLTP and reporting workloads?**  
**Answer:** Use read replicas, separate analytics stores, caching, or ETL to a warehouse. Real-world: heavy reports on the primary DB cause lock contention and slow customer-facing endpoints.

10) **How do you model “multi-tenant” data safely in a database?**  
**Answer:** Ensure tenant isolation (row-level, schema-level, or DB-level), enforce tenant filters everywhere, and design indexes that include tenant keys. Real-world: missing tenant filters cause data leaks—often a company-ending incident.


