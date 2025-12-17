## Chapter 13 — Observability & Reliability

- **Structured logging**: Log JSON with consistent fields (service, requestId, userId).  
  **Real‑world signal**: You can actually search and correlate incidents across services.

- **Metrics**: Counters/gauges/histograms for latency, error rate, saturation.  
  **Real‑world signal**: Alerting should be driven by SLOs, not “CPU is 80%.”

- **Tracing**: Distributed traces connect a request across services.  
  **Real‑world signal**: “Where is the latency?” becomes obvious.

- **Health checks**: Readiness vs liveness; reflect dependency health appropriately.  
  **Real‑world signal**: Bad health checks cause restart loops or send traffic to broken pods.

- **Circuit breakers**: Stop calling failing dependencies; recover gradually.  
  **Real‑world signal**: Prevents cascading failures under partial outages.

- **Timeouts**: Always bound waiting.  
  **Real‑world signal**: Missing timeouts = thread pool exhaustion = outage.

- **Retries / backoff strategies**: Retry only safe operations; use jittered backoff.  
  **Real‑world signal**: Naive retries amplify failures (retry storms).

- **SLAs / SLOs / SLIs**:
  - SLI: measured indicator (p95 latency, availability).
  - SLO: target (99.9%).
  - SLA: contractual promise.
  **Real‑world signal**: You trade feature velocity vs reliability using error budgets.

#### Snippet: structured log line (Node)

```js
console.log(JSON.stringify({
  level: "info",
  msg: "request_complete",
  requestId,
  method: req.method,
  path: req.url,
  status: res.statusCode,
  latencyMs
}));
```

#### Snippet: retries with jitter (concept)

```js
function sleep(ms) { return new Promise(r => setTimeout(r, ms)); }
async function retry(fn, { max = 5, baseMs = 100 } = {}) {
  for (let i = 0; i < max; i++) {
    try { return await fn(); }
    catch (e) {
      const backoff = baseMs * (2 ** i);
      const jitter = Math.floor(Math.random() * backoff);
      await sleep(jitter);
    }
  }
  throw new Error("retry_exhausted");
}
```

---

### Interview questions (no-coding) — with answers

1) **Logs vs metrics vs traces: when do you reach for each during an incident?**  
**Answer:** Metrics tell you *that* something is wrong (rates, latency, saturation). Traces tell you *where* time is spent across services. Logs tell you *what happened* for specific requests/errors. Real-world: start with an SLO alert (metrics), locate slow spans (traces), then inspect errors with request IDs (logs).

2) **What’s the difference between SLIs, SLOs, and SLAs in day-to-day engineering?**  
**Answer:** SLIs are measurements; SLOs are targets used for prioritization; SLAs are contractual promises. Real-world: you might have an internal SLO of 99.95% to comfortably meet a 99.9% SLA and preserve error budget for safe launches.

3) **Why are timeouts non-negotiable in distributed systems?**  
**Answer:** Without timeouts, work accumulates and consumes finite resources (threads, connections). Real-world: one slow dependency causes thread pool exhaustion and takes down otherwise healthy endpoints.

4) **Retries: when are they helpful, and when are they harmful?**  
**Answer:** Helpful for transient failures on idempotent operations with backoff and jitter. Harmful when they amplify load or retry non-idempotent actions. Real-world: retrying a “charge card” call without idempotency can double-charge; retrying “GET user profile” with jitter can smooth intermittent network loss.

5) **What does “tail latency” mean and why do customers feel it?**  
**Answer:** Tail latency is p95/p99/p999 response time. Customers experience it as occasional “hangs” even if average latency is fine. Real-world: one slow DB query or GC pause affects a small percentage of requests but dominates user complaints.

6) **What’s a good health check design principle?**  
**Answer:** Health checks should predict user experience: readiness checks should fail when the service can’t do its core job, not because some optional dependency is down. Real-world: if email provider is down, checkout can still succeed; don’t mark the whole API unready.

7) **How do you avoid “alert fatigue”?**  
**Answer:** Alert on symptoms that matter (SLOs) and route alerts to owners. Real-world: 200 noisy CPU alerts teach teams to ignore PagerDuty; a single p99 latency SLO burn alert with clear runbook gets action.

8) **What’s the role of structured logging in multi-service debugging?**  
**Answer:** It enables correlation across systems using consistent fields (requestId, traceId, tenantId). Real-world: during an incident you can pull all logs for one trace and see exactly which service broke and why.

9) **What’s a circuit breaker, and how does it reduce blast radius?**  
**Answer:** It stops sending traffic to a failing dependency and fails fast while it recovers. Real-world: if a downstream is timing out, your service avoids piling up stuck threads; the system remains partially functional.

10) **How do you measure “saturation” beyond CPU percentage?**  
**Answer:** Track queues (thread pool queue length), connection pool usage, GC time, disk IO wait, and rate limits. Real-world: a service can have low CPU but be saturated on DB connections, causing timeouts and high latency.


