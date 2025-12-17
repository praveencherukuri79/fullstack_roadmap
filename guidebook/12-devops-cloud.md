## Chapter 12 — DevOps & Cloud

### Linux

- **Processes / signals**: Process lifecycle; signals for stop/kill/reload.  
  **Real‑world signal**: Graceful shutdown matters for deployments and avoiding data loss.

- **Permissions**: Users/groups, file modes, least privilege.  
  **Real‑world signal**: Most “it can’t read the file” issues are permission/ownership.

- **Networking tools**: `ss`, `netstat`, `curl`, `dig`, `traceroute`.  
  **Real‑world signal**: Debugging production often starts with “is the port open?”

- **Logs**: `journalctl`, log files, rotation.  
  **Real‑world signal**: No logs = no incident response.

#### Snippet: graceful shutdown signal handling (Node)

```js
const server = app.listen(3000);
process.on("SIGTERM", () => {
  server.close(() => process.exit(0));
});
```

---

### Docker

- **Images vs containers**: Image = immutable template; container = running instance.  
  **Real‑world signal**: “Works on my machine” becomes reproducible builds.

- **Layers / multi-stage builds**: Cache layers; keep runtime images small.  
  **Real‑world signal**: Smaller images deploy faster and have less attack surface.

- **Volumes / networking / Compose**: Persist data and connect services locally.  
  **Real‑world signal**: Local dev mirrors production service topology.

#### Snippet: multi-stage Dockerfile (Node example)

```dockerfile
FROM node:20 AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-slim
WORKDIR /app
COPY --from=build /app/dist ./dist
CMD ["node", "dist/server.js"]
```

---

### Kubernetes

- **Pods / deployments**: Pods run containers; deployments manage replicas and rollouts.  
  **Real‑world signal**: Stateless apps are easy; stateful apps need extra care.

- **Services / ingress**: Stable networking + HTTP routing.  
  **Real‑world signal**: Most “can’t reach service” issues are selectors/ports/ingress rules.

- **ConfigMaps / secrets**: Externalize configuration.  
  **Real‑world signal**: Don’t bake config into images; rotate secrets safely.

- **Scaling / health probes / rolling deployments**: Safe automation under load.  
  **Real‑world signal**: Wrong readiness probes cause traffic to hit unready pods.

#### Snippet: readiness + liveness probes (typical)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: api }
spec:
  replicas: 3
  selector: { matchLabels: { app: api } }
  template:
    metadata: { labels: { app: api } }
    spec:
      containers:
        - name: api
          image: acme/api:1.0.0
          ports: [{ containerPort: 8080 }]
          readinessProbe:
            httpGet: { path: /actuator/health/readiness, port: 8080 }
          livenessProbe:
            httpGet: { path: /actuator/health/liveness, port: 8080 }
```

---

### CI/CD

- **Build pipelines / testing stages**: Compile, unit, integration, security scans.  
  **Real‑world signal**: Catch issues before deploy; shorten feedback loops.

- **Artifact repositories / environment promotion**: Same artifact promoted across envs.  
  **Real‑world signal**: Avoids “built in prod is different than staging.”

- **Blue‑green / canary**:
  - Blue-green: switch traffic between two environments.
  - Canary: gradually ramp to new version with monitoring.
  **Real‑world signal**: Reduces blast radius of bad releases.

---

### Interview questions (no-coding) — with answers

1) **Why does graceful shutdown matter in container orchestration?**  
**Answer:** Orchestrators terminate pods during deployments and scaling. Without graceful shutdown, you drop in-flight requests and may corrupt state. Real-world: a payment request mid-transaction fails; clients retry; duplicates happen unless you handle shutdown and idempotency.

2) **What’s the difference between readiness and liveness probes in Kubernetes?**  
**Answer:** Readiness: “send me traffic.” Liveness: “restart me if I’m deadlocked.” Real-world: if readiness depends on a flaky downstream, you can accidentally remove all pods and create an outage; keep readiness focused on the service’s ability to serve core traffic.

3) **What problems do multi-stage Docker builds solve?**  
**Answer:** Smaller runtime images, faster deploys, and reduced attack surface. Real-world: bundling build tooling in production increases CVEs and image size; multi-stage keeps prod images lean.

4) **Why do teams adopt “immutable infrastructure” ideas with containers?**  
**Answer:** It reduces configuration drift. Real-world: instead of patching servers, you rebuild an image and redeploy—rollbacks become reliable and reproducible.

5) **What are common causes of “it works locally but not in Kubernetes”?**  
**Answer:** Missing environment variables/secrets, different networking/DNS, resource limits, and file system differences (read-only, no local disk). Real-world: an app writes to `/tmp` locally but a restrictive security context blocks it in cluster.

6) **How do resource limits cause performance issues even if CPU/memory isn’t “high”?**  
**Answer:** CPU throttling can increase latency; memory limits can trigger OOM kills. Real-world: a pod with low CPU limit sees p99 latency spikes under load due to throttling even though average CPU looks okay.

7) **What’s the practical purpose of an artifact repository and “promotion”?**  
**Answer:** The same built artifact moves from dev → staging → prod, reducing “different build” risk. Real-world: debugging is simpler because you can reproduce exactly what ran in production.

8) **Blue/green vs canary: when do you prefer each?**  
**Answer:** Blue/green is simpler when you can switch traffic quickly; canary is safer when you need gradual confidence and metrics-driven rollout. Real-world: canary is great for risky changes like DB query rewrites; blue/green works well for stateless services with strong smoke tests.

9) **Why do logs and metrics belong in the deployment definition (not just the app)?**  
**Answer:** Because operability is part of delivering software. Real-world: if your deployment lacks log shipping, dashboards, and alert rules, you’re shipping a black box—incidents take longer and cost more.

10) **What’s your approach to secret management across environments?**  
**Answer:** Centralize secrets, scope access with least privilege, rotate regularly, and avoid embedding in images or code. Real-world: leaks happen; strong rotation and auditing turn disasters into recoverable events.


