## Chapter 11 — System Design (Senior Differentiator)

### Design skills (what you actually build)

- **Designing scalable APIs**: Control latency, protect dependencies, version safely.  
  **Real‑world signal**: Your “simple endpoint” becomes 10k RPS with mobile/web clients.

- **Authentication systems**: Establish identity (sessions/JWT/OAuth2).  
  **Real‑world signal**: Account takeover incidents are usually auth bugs + weak monitoring.

- **Authorization (RBAC, ABAC)**:
  - RBAC: roles → permissions (simple).
  - ABAC: policies based on attributes (flexible).
  **Real‑world signal**: Multi-tenant products often outgrow pure RBAC.

- **Workflow engines**: Long-running state machines (approvals, onboarding).  
  **Real‑world signal**: “Just a few steps” becomes retries, compensations, audits.

- **Notification systems**: Email/SMS/push with retries, templates, preferences, deliverability.  
  **Real‑world signal**: Providers rate-limit; you need queues and idempotency.

- **File upload/download**: Streaming, resumable, virus scanning, signed URLs, CDN.  
  **Real‑world signal**: Memory spikes if you buffer uploads; security issues if you trust filenames.

- **Reporting systems**: Heavy queries, ETL, caching, async generation, exports.  
  **Real‑world signal**: Reports kill OLTP databases unless isolated.

- **Multi‑tenant architecture**: Isolation by schema/db/row; tenant-aware caching and auth.  
  **Real‑world signal**: One tenant’s spike must not degrade others.

---

### Core concepts (tradeoffs)

- **Stateless vs stateful**: Stateless scales horizontally; stateful needs coordination/storage.  
  **Real‑world signal**: Sticky sessions are a smell unless you have a strong reason.

- **Horizontal vs vertical scaling**: More nodes vs bigger node.  
  **Real‑world signal**: Vertical hits limits; horizontal adds distributed complexity.

- **Caching strategies**: Cache-aside, write-through, TTLs, invalidation.  
  **Real‑world signal**: Cache stampedes and stale reads are common failure modes.

- **Consistency models**: Strong vs eventual vs causal; choose per domain.  
  **Real‑world signal**: Payments need strong-ish consistency; feeds can be eventual.

- **Message queues**: Decouple producers/consumers; buffer spikes; enable retries.  
  **Real‑world signal**: Without queues, a downstream outage cascades.

- **Event‑driven systems**: Publish events; many consumers react independently.  
  **Real‑world signal**: Great for analytics/integration; tricky for debugging and ordering.

- **Saga pattern**: Distributed transactions via steps + compensations.  
  **Real‑world signal**: “Cancel order” must undo inventory, billing, shipping reliably.

- **Circuit breakers**: Stop calling a failing dependency; fail fast.  
  **Real‑world signal**: Prevents retry storms and resource exhaustion.

#### Snippet: queue + consumer retry (conceptual)

```js
// Pseudo-code: consume jobs with retries + backoff (use SQS/Rabbit/Kafka in real life)
async function handle(job) { /* send email, update DB, etc */ }

async function worker(queue) {
  for await (const job of queue) {
    try { await handle(job); queue.ack(job); }
    catch (e) { queue.retry(job, { backoffMs: 1000, maxAttempts: 5 }); }
  }
}
```

---

### Interview questions (no-coding) — with answers

1) **How do you start a system design problem when requirements are vague?**  
**Answer:** Clarify goals (latency, throughput, consistency), constraints (budget, compliance), and workload (traffic patterns, burstiness). Real-world: “design notifications” becomes email+push, user preferences, rate limits, deliverability, retries, and audit trails once you ask the right questions.

2) **What’s the difference between scalability and reliability?**  
**Answer:** Scalability is handling more load; reliability is continuing to work under failures. Real-world: a system that scales to 1M users can still be unreliable if one dependency outage takes it down.

3) **When do you use a queue instead of synchronous calls?**  
**Answer:** When you need decoupling, buffering, retries, or async processing. Real-world: sending emails synchronously makes checkout slow and fragile; queuing emails makes checkout fast and isolates provider outages.

4) **How do you prevent duplicate processing in distributed systems?**  
**Answer:** Use idempotency keys, deduplication stores, and design consumers to be idempotent. Real-world: “order created” events may be delivered twice; if your inventory decrement isn’t idempotent, you oversell.

5) **What is the Saga pattern in practical terms?**  
**Answer:** It’s a sequence of steps across services with compensations if later steps fail. Real-world: if billing succeeds but shipping fails, you refund or mark order for manual review; you can’t rely on a single ACID transaction across services.

6) **How do you decide between strong consistency and eventual consistency?**  
**Answer:** Base it on business risk and user expectations. Real-world: bank balances require strong guarantees; “likes count” can be eventual. Many systems mix models: strong for money, eventual for feeds.

7) **What’s a cache invalidation strategy that works in practice?**  
**Answer:** Prefer cache-aside with TTLs and explicit invalidation on writes for critical keys. Real-world: user profile cache invalidated when profile updates; TTL handles missed invalidations; avoid “cache forever” for mutable data.

8) **What are common causes of cascading failures and how do you stop them?**  
**Answer:** Shared thread pools, retries without backoff, and dependencies timing out slowly. Stop them with timeouts, circuit breakers, bulkheads, and load shedding. Real-world: if a downstream is slow, your service should fail fast rather than tying up all threads waiting.

9) **How do multi-tenant systems fail in surprising ways?**  
**Answer:** “Noisy neighbor” load, tenant-aware caching mistakes, and accidental data leaks. Real-world: caching by `userId` without including `tenantId` can leak data across tenants; one tenant’s report job can saturate shared DB resources.

10) **What does “design for operability” mean?**  
**Answer:** Build in observability, safe deploys, feature flags, and runbooks. Real-world: the best designs aren’t just correct—they’re debuggable at 3 a.m., and they degrade gracefully under partial failure.


