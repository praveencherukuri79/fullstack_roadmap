## Chapter 1 — Networking & Internet (Critical)

### Fundamentals

- **OSI model vs TCP/IP**: OSI is a teaching model; TCP/IP is the practical stack (Link → Internet → Transport → Application).  
  **Real‑world signal**: Debug by layer: DNS (app), TCP (transport), routing (internet), NIC (link).

- **TCP vs UDP**: TCP is reliable/ordered; UDP is best‑effort/low‑overhead.  
  **Real‑world signal**: Video calls often use UDP; payments APIs use TCP (HTTP/TLS).

- **3‑way handshake**: SYN → SYN‑ACK → ACK establishes a TCP connection.  
  **Real‑world signal**: SYN floods; connection setup latency dominates if you can’t reuse connections.

- **Flow control**: Receiver tells sender how much it can handle (window).  
  **Real‑world signal**: Slow client downloads throttle the sender.

- **Congestion control**: Sender adapts to network congestion (loss/RTT).  
  **Real‑world signal**: Cross‑region traffic has lower throughput; bursty latency under congestion.

- **Keep‑alive**: Reuse TCP connections for multiple requests.  
  **Real‑world signal**: Without it, your service burns CPU on handshakes and ephemeral ports.

- **MTU**: Maximum packet size on a link; fragmentation hurts.  
  **Real‑world signal**: “Works in office, fails in VPN” due to path MTU issues.

#### Snippet: see connection reuse in action

```bash
# One TCP connection, multiple HTTP requests (keep-alive) if the server supports it.
curl -v --http1.1 https://example.com/ -o NUL
```

---

### Internet plumbing

- **DNS resolution (recursive vs authoritative)**: Recursor asks authoritative servers and caches results.  
  **Real‑world signal**: An outage “only for some users” is often stale DNS cache or bad TTL.

- **IPv4 vs IPv6**: IPv4 is scarce/NAT-heavy; IPv6 is abundant and end-to-end.  
  **Real‑world signal**: Some mobile networks are IPv6‑first; broken IPv6 can cause long delays (Happy Eyeballs).

- **NAT**: Many private hosts share one public IP via port mapping.  
  **Real‑world signal**: Source IPs look like the NAT gateway unless you forward headers properly.

- **Subnets**: Partition networks; control routing/security boundaries.  
  **Real‑world signal**: “DB not reachable” is often subnet route table / security group mismatch.

- **Firewalls**: Allow/deny traffic by rules.  
  **Real‑world signal**: Works locally, times out in prod (blocked egress/ingress).

- **Proxies**: Forward traffic on behalf of clients.  
  **Real‑world signal**: Corporate proxies break websockets unless configured.

- **Reverse proxies**: Sit in front of servers; terminate TLS, route, cache, compress.  
  **Real‑world signal**: Most production HTTP apps are behind Nginx/Envoy/Ingress.

#### Snippet: simple reverse proxy (Nginx)

```nginx
server {
  listen 80;
  location /api/ {
    proxy_pass http://backend:8080/;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  }
}
```

---

### HTTP / HTTPS

- **HTTP/1.1 vs HTTP/2 vs HTTP/3**: 1.1 = many connections; 2 = multiplexing over one TCP; 3 = QUIC over UDP.  
  **Real‑world signal**: HTTP/2 reduces connection count; HTTP/3 improves performance on lossy networks.

- **Request lifecycle**: DNS → TCP → TLS → HTTP → app → response.  
  **Real‑world signal**: “Latency” might be DNS or TLS, not your code.

- **Headers**: Metadata (auth, caching, content type).  
  **Real‑world signal**: Missing `Cache-Control` causes overload; missing `Content-Type` breaks clients.

- **Cookies**: Client-stored key/value sent automatically per domain/path.  
  **Real‑world signal**: Large cookies bloat every request; `SameSite` affects auth flows.

- **Sessions**: Server-side auth state keyed by cookie/session id.  
  **Real‑world signal**: Sticky sessions required unless session storage is shared (Redis).

- **TLS handshake**: Negotiates keys and verifies certificates.  
  **Real‑world signal**: Expired cert = hard outage; slow handshakes = CPU pressure.

- **Certificates**: Bind a public key to a domain via CA trust.  
  **Real‑world signal**: Misissued/mismatched hostname yields browser errors.

- **HSTS**: Forces HTTPS for a domain.  
  **Real‑world signal**: Once enabled, clients refuse HTTP (great for security, risky if you misconfigure).

#### Snippet: see TLS + headers

```bash
curl -I https://example.com/ | head -n 20
```

---

### Load balancers

- **L4 vs L7**: L4 routes by IP/port; L7 understands HTTP and can route by path/host/header.  
  **Real‑world signal**: WebSocket/TLS termination decisions live here.

- **Round robin / least connections**: Simple vs load-aware distribution.  
  **Real‑world signal**: “Least connections” helps when requests have variable duration.

- **Sticky sessions**: Same client → same backend instance.  
  **Real‑world signal**: Required if you store session in memory; avoid by using shared session store.

- **Health checks**: Remove broken instances automatically.  
  **Real‑world signal**: Bad health checks cause flapping; great health checks prevent cascading failures.

#### Snippet: health endpoint contract

```http
GET /health
200 OK
Content-Type: application/json

{"status":"UP","db":"UP","cache":"UP"}
```

---

### Interview questions (no-coding) — with answers

1) **A user reports “the site is slow.” What parts of the request lifecycle could be slow besides your server code?**  
**Answer:** DNS lookup, TCP connection setup, TLS handshake, connection reuse/keep-alive, proxy/load balancer routing, and network congestion/packet loss can all dominate. Real-world: a regional DNS issue can add hundreds of ms; a cert misconfiguration can force slow handshakes; HTTP/1.1 without keep-alive can create connection churn.

2) **Why does keep-alive matter so much at scale?**  
**Answer:** Without it you pay repeated TCP + TLS setup costs and exhaust ephemeral ports under high concurrency. Real-world: services behind a gateway can open thousands of short-lived connections per second and hit NAT limits; keep-alive reduces CPU and improves tail latency.

3) **How do you differentiate a DNS problem from an application problem?**  
**Answer:** DNS issues often show up as intermittent failures, region-specific impact, and long delays before any connection is made. Real-world: `dig` results differ between resolvers; TTL caching causes “some users fixed, some not.” App problems show consistent 5xx after connecting.

4) **What’s the practical difference between L4 and L7 load balancing?**  
**Answer:** L4 routes by IP/port and doesn’t understand HTTP; L7 can route by host/path/header and can terminate TLS. Real-world: L7 enables `/api` to go to one pool and `/static` to a CDN, but it also becomes a place where misconfigurations can break caching or auth headers.

5) **When do sticky sessions become a liability?**  
**Answer:** They reduce flexibility during scaling and failovers, and can amplify hot spots. Real-world: if one instance gets a disproportionate number of “heavy” users, it becomes overloaded while others are idle. Better: externalize session state (Redis) or use stateless tokens.

6) **Why does MTU cause “works on Wi‑Fi, fails on VPN” bugs?**  
**Answer:** VPNs often reduce effective MTU. If path MTU discovery is blocked or fragmentation is mishandled, larger packets get dropped. Real-world: TLS handshakes or large headers fail intermittently; smaller requests work fine.

7) **What’s NAT’s impact on troubleshooting and security?**  
**Answer:** NAT hides true client IPs and can collapse many users behind one address, complicating rate limiting and forensics. Real-world: you must rely on `X-Forwarded-For`/proxy protocol (trust carefully) or you’ll throttle whole offices/mobile carriers incorrectly.

8) **HTTP/2 and HTTP/3: what do they change for real systems?**  
**Answer:** HTTP/2 multiplexes streams on one connection which reduces connection count; HTTP/3 runs over QUIC (UDP) and handles loss better. Real-world: mobile networks with intermittent loss often benefit from HTTP/3; HTTP/2 can suffer head-of-line blocking at the TCP layer for some patterns.

9) **How do you design health checks so they don’t cause outages?**  
**Answer:** Liveness should indicate “process is alive,” readiness should indicate “safe to receive traffic.” Real-world: if readiness depends on a flaky downstream, the LB might remove all instances and cause a full outage; instead, degrade gracefully and alert separately.

10) **Why can “adding retries” make an outage worse?**  
**Answer:** Retries multiply load during partial failures and can create retry storms, saturating thread pools and network. Real-world: a slow DB leads to timeouts; clients retry; DB gets more pressure; latencies rise further. Fix: timeouts, backoff + jitter, circuit breakers, and limiting retries to idempotent operations.


