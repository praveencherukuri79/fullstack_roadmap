## Chapter 6 — Backend: Node.js

### Core model

- **Event‑driven architecture**: Work is triggered by events (requests, timers, I/O completions).  
  **Real‑world signal**: Great for I/O-heavy APIs; mistakes show up as event-loop stalls.

- **Single‑threaded model**: JS runs on one main thread; I/O uses kernel async mechanisms.  
  **Real‑world signal**: CPU spikes stall *all* requests unless offloaded.

- **Non‑blocking I/O**: Initiate I/O and handle completion later.  
  **Real‑world signal**: One process can handle many concurrent connections.

- **Worker threads**: Offload CPU-bound work without forking processes.  
  **Real‑world signal**: Image processing/crypto/large JSON transforms belong here.

---

### Streams & backpressure

- **Streams**: Process data incrementally (files, HTTP bodies) without loading everything in memory.  
  **Real‑world signal**: Avoids OOM when users upload/download large files.

- **Backpressure**: Slow downstream should slow upstream to prevent memory blowups.  
  **Real‑world signal**: Buffer growth under load indicates missing backpressure handling.

#### Snippet: streaming download with backpressure (Node)

```js
import http from "node:http";
import fs from "node:fs";
import { pipeline } from "node:stream/promises";

http.createServer(async (req, res) => {
  if (req.url === "/video") {
    res.setHeader("Content-Type", "video/mp4");
    await pipeline(fs.createReadStream("./big.mp4"), res); // handles backpressure
    return;
  }
  res.end("ok");
}).listen(3000);
```

---

### Production concerns

- **Memory leaks**: Unbounded caches, retained closures, global arrays, listeners.  
  **Real‑world signal**: RSS grows until container OOM kills.

- **Express vs Fastify**: Express is ubiquitous; Fastify is faster and more schema-driven.  
  **Real‑world signal**: Choose based on ecosystem + performance + validation needs.

- **Middleware chains**: Request passes through multiple layers (auth, logging, parsing).  
  **Real‑world signal**: Bugs hide in ordering; “body already consumed” errors.

- **Error handling**: Centralize errors; avoid leaking stack traces; set correct status codes.  
  **Real‑world signal**: 500 storms without logs is missing error middleware and correlation IDs.

- **Security pitfalls**: SSRF, prototype pollution, insecure deserialization, weak JWT validation.  
  **Real‑world signal**: You’ll see CVEs for common packages—pin versions, audit, validate inputs.

#### Snippet: safe-ish Express error handler + request id

```js
import express from "express";
import crypto from "node:crypto";

const app = express();
app.use(express.json());
app.use((req, res, next) => {
  req.id = crypto.randomUUID();
  res.setHeader("X-Request-Id", req.id);
  next();
});

app.get("/boom", () => { throw new Error("fail"); });

app.use((err, req, res, _next) => {
  console.error({ requestId: req.id, err });
  res.status(500).json({ error: "internal_error", requestId: req.id });
});

app.listen(3000);
```

---

### Interview questions (no-coding) — with answers

1) **Why can Node handle many concurrent connections even though it’s “single-threaded”?**  
**Answer:** The JS execution is single-threaded, but I/O is handled asynchronously by the OS and libuv, letting many requests be “in flight” while the event loop processes callbacks. Real-world: a chat server can maintain thousands of sockets if it avoids blocking operations.

2) **What are signs your Node service is CPU-bound?**  
**Answer:** High CPU, increasing event-loop lag, and rising latency across endpoints even when downstreams look healthy. Real-world: synchronous JSON parsing, crypto, or image manipulation can stall all requests; the fix is offloading to workers/processes or reducing CPU work per request.

3) **What are signs your Node service is IO-bound?**  
**Answer:** CPU isn’t maxed, but latency correlates with DB/HTTP calls, connection pools saturate, and timeouts happen under load. Real-world: adding caching, batching, or reducing downstream fan-out yields big gains.

4) **What is backpressure and why does it matter in HTTP file handling?**  
**Answer:** Backpressure prevents a fast producer from overwhelming a slow consumer. Real-world: if you stream a large file to a slow client without backpressure, memory buffers grow and your process OOMs; correct piping naturally throttles.

5) **How do memory leaks typically happen in Node?**  
**Answer:** Unbounded in-memory caches, retaining request objects in closures, never removing event listeners, and storing large arrays/maps keyed by user input. Real-world: a “cache everything forever” optimization passes tests but dies after a day in production.

6) **Express vs Fastify: what usually drives the choice in real teams?**  
**Answer:** Ecosystem familiarity and middleware availability vs performance and built-in validation. Real-world: a startup might pick Express for speed of integration; a high-throughput API team might prefer Fastify with schema validation to reduce runtime bugs.

7) **How do you handle graceful shutdown in Node during deployments?**  
**Answer:** Stop accepting new connections, allow in-flight requests to finish, close DB connections, and enforce a max shutdown time. Real-world: without graceful shutdown, rolling deploys cause request failures and partial writes.

8) **Why do “unhandled promise rejections” matter?**  
**Answer:** They indicate lost failures: work failed but nobody handled it. Real-world: background tasks silently fail, causing data drift; or the process crashes depending on runtime settings, causing instability.

9) **How do you avoid cascading failures from downstream dependencies?**  
**Answer:** Timeouts, retries with backoff/jitter (only for safe operations), circuit breakers, bulkheads (separate pools), and load shedding. Real-world: a slow payment gateway shouldn’t take down your entire API.

10) **What’s a practical approach to diagnosing latency in production Node services?**  
**Answer:** Start with metrics (p95/p99), check event-loop lag, correlate with downstream timings, and use tracing to attribute time. Real-world: you often discover the “slow endpoint” is spending 70% time waiting on one DB query or on TLS handshakes to a downstream.


