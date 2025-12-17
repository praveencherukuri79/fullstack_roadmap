## Chapter 7 — Backend: Java

### JVM fundamentals

- **JVM architecture**: Bytecode executed by JVM with JIT compilation and GC.  
  **Real‑world signal**: Performance depends heavily on warmup and allocation patterns.

- **Class loading**: Loads classes at runtime (bootstrap/system/custom loaders).  
  **Real‑world signal**: “Works locally, fails in prod” due to classpath/version conflicts.

- **Bytecode**: Compiled `.class` instructions, not native machine code.  
  **Real‑world signal**: Frameworks (Spring) use bytecode/proxies for AOP and DI.

- **JIT compilation**: Hot methods compiled to optimized native code.  
  **Real‑world signal**: First requests can be slower; steady-state improves after warmup.

---

### Memory & GC

- **Garbage collectors (G1, ZGC)**:
  - **G1**: default in many setups; good general-purpose.
  - **ZGC**: ultra-low pause times (newer JVMs), often higher overhead.
  **Real‑world signal**: Tail latency issues can be GC pause related.

- **Heap tuning**: Size and GC settings must match container limits and traffic.  
  **Real‑world signal**: Container OOM kills when heap + native memory exceed limits.

#### Snippet: basic JVM flags mindset (illustrative)

```bash
# Example: set heap explicitly inside containers (values depend on your environment)
java -Xms512m -Xmx512m -XX:+UseG1GC -jar app.jar
```

---

### Concurrency & async

- **Thread model**: Many concurrent requests often mapped to threads (or virtual threads in modern Java).  
  **Real‑world signal**: Thread pool exhaustion shows up as request queues and timeouts.

- **Executors**: Manage thread pools and task submission.  
  **Real‑world signal**: Unbounded pools cause resource blowups; bounded queues need backpressure.

- **ForkJoinPool**: Work-stealing for parallel tasks (used by parallel streams).  
  **Real‑world signal**: CPU-heavy parallel streams can starve other tasks.

- **Locks / `volatile`**: Locks provide mutual exclusion; `volatile` provides visibility/order for a field.  
  **Real‑world signal**: Rare “stale value” bugs without proper synchronization.

- **CompletableFuture**: Async composition with explicit executors.  
  **Real‑world signal**: Great for parallelizing I/O calls—bad if you block inside futures.

- **Reactive vs imperative tradeoffs**: Reactive handles high concurrency with fewer threads but adds complexity.  
  **Real‑world signal**: Choose reactive when you truly need it (high fan-out I/O, streaming).

#### Snippet: bounded executor + CompletableFuture fan-out

```java
import java.util.List;
import java.util.concurrent.*;

class Fanout {
  static ExecutorService ioPool = new ThreadPoolExecutor(
      20, 20, 0L, TimeUnit.MILLISECONDS,
      new ArrayBlockingQueue<>(500)); // bounded queue => backpressure via RejectedExecution

  static CompletableFuture<String> call(String name) {
    return CompletableFuture.supplyAsync(() -> "ok:" + name, ioPool);
  }

  public static void main(String[] args) {
    var all = CompletableFuture.allOf(call("a"), call("b"), call("c"));
    all.join();
  }
}
```

---

### Interview questions (no-coding) — with answers

1) **Why does “JVM warmup” matter in production?**  
**Answer:** The JVM optimizes hot code over time via JIT. Early requests can be slower until methods get compiled and optimized. Real-world: after a deploy, p95 latency spikes for a few minutes—warming traffic gradually (canary) smooths this.

2) **What’s the relationship between GC and tail latency?**  
**Answer:** GC pauses can block application threads, increasing p99/p999 latency. Real-world: a service with big heaps and high allocation rate can have occasional long pauses; reducing allocations, tuning GC, or choosing a low-pause GC can improve tail.

3) **How do thread pools cause outages?**  
**Answer:** If threads are exhausted (all blocked on I/O), new requests queue up and time out, creating a feedback loop. Real-world: one slow downstream call without timeouts can consume the entire pool; everything else fails even though your code is “fine.”

4) **Why are unbounded queues dangerous?**  
**Answer:** They turn load into memory usage. Real-world: a spike causes millions of queued tasks; the service OOMs. Bounded queues force backpressure so the system fails faster and recovers.

5) **How do you choose between imperative and reactive approaches in Java?**  
**Answer:** Imperative is simpler and usually fine. Reactive can help when you need massive concurrency with limited threads or streaming pipelines, but it increases complexity. Real-world: teams often regret reactive when used prematurely; they love it when they truly need it for high fan-out I/O.

6) **What’s a common classpath/versioning failure mode in Java services?**  
**Answer:** Dependency conflicts causing runtime `NoSuchMethodError` or behavior mismatches. Real-world: two libraries pull different versions of a transitive dependency; the build succeeds but fails at runtime in a specific code path.

7) **What does `volatile` solve, and what does it not solve?**  
**Answer:** It solves visibility and ordering for a variable, but not atomicity for compound operations. Real-world: `volatile boolean running` is good for stop flags; `volatile int count++` is still racey.

8) **How do you debug deadlocks in Java production?**  
**Answer:** Capture thread dumps and look for lock cycles. Real-world: you often find two synchronized blocks locking resources in inconsistent order; you fix by defining lock ordering or reducing shared locking.

9) **What’s your strategy for safe JVM memory configuration in containers?**  
**Answer:** Ensure heap sizing accounts for native memory (metaspace, threads, buffers) and container limits. Real-world: setting `-Xmx` too high causes OOM kills even when heap looks okay because native memory pushes total usage over the limit.

10) **How do you minimize “framework magic” surprises in Java/Spring stacks?**  
**Answer:** Make implicit behavior visible through docs and metrics: log effective configs, expose health/metrics, and keep defaults explicit in production profiles. Real-world: teams avoid incidents by standardizing service templates and observability rather than relying on guesswork.


