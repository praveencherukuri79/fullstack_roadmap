## Chapter 0 — Core Computer Science (Mandatory)

### Operating Systems

- **Process vs thread**: A **process** has its own memory space; a **thread** shares memory within a process.  
  **Real‑world signal**: One thread corrupts shared state → intermittent bugs; one process crashes → whole service restarts.

- **Context switching**: CPU saves/restores thread state to run another thread.  
  **Real‑world signal**: High CPU with low throughput; flamegraphs show lots of scheduler time.

- **Stack vs heap**: Stack = call frames; heap = long‑lived objects/allocations.  
  **Real‑world signal**: Stack overflow from deep recursion; heap OOM from leaks.

- **Virtual memory**: The OS gives each process the illusion of contiguous memory.  
  **Real‑world signal**: Your app “uses” more memory than the machine has; paging makes latency spike.

- **Paging & segmentation**: How virtual memory maps to physical memory (paging dominates modern OSes).  
  **Real‑world signal**: Page faults increase; performance tanks under memory pressure.

- **File descriptors**: Integer handles to OS resources (files, sockets, pipes).  
  **Real‑world signal**: “Too many open files” under load (leaked sockets/files).

- **Syscalls**: Boundary crossings from user space to kernel (e.g., `read`, `write`, `accept`).  
  **Real‑world signal**: Slow I/O dominated by syscalls; tracing shows time in `epoll_wait`, `read`, `accept`.

- **Blocking vs non‑blocking I/O**: Blocking waits; non‑blocking returns immediately (often used with readiness APIs).  
  **Real‑world signal**: A few slow clients stall a thread pool if you block per connection.

- **Sync vs async**: Sync = caller waits; async = caller continues and gets completion later.  
  **Real‑world signal**: “Async” code still blocks if it calls a blocking syscall on the main thread.

- **CPU‑bound vs IO‑bound workloads**: CPU‑bound wants parallelism; IO‑bound wants concurrency.  
  **Real‑world signal**: Node handles many IO‑bound requests well; CPU work needs worker threads/processes.

#### OS snippet (syscalls + file descriptors)

```c
// Linux/Unix: read/write are syscalls operating on file descriptors.
// Compile: cc io_demo.c -o io_demo
#include <unistd.h>
#include <string.h>

int main() {
  const char *msg = "hello fd=1 (stdout)\n";
  write(1, msg, strlen(msg));   // syscall: write(fd, buf, n)
  return 0;
}
```

---

### Concurrency

- **Race conditions**: Two operations interleave and produce a wrong result.  
  **Real‑world signal**: Bug disappears when you add logs (timing changes).

- **Deadlocks**: Two threads wait forever on each other’s locks.  
  **Real‑world signal**: Service “hangs” with near‑zero CPU; thread dump shows lock cycles.

- **Starvation**: A thread never gets CPU/lock time due to unfair scheduling/contention.  
  **Real‑world signal**: Some requests always time out under load; others succeed.

- **Mutex vs semaphore**: Mutex = exclusive lock; semaphore = permits (N concurrent).  
  **Real‑world signal**: Protect shared map with a mutex; limit DB concurrency with a semaphore.

- **Lock‑free concepts**: Progress without blocking locks using atomics/CAS.  
  **Real‑world signal**: High‑throughput queues/counters that avoid lock contention.

- **Memory visibility**: One thread’s write isn’t guaranteed visible to another without synchronization.  
  **Real‑world signal**: “Impossible” stale reads on multicore machines.

- **Happens‑before relationship**: Ordering guarantee created by synchronization (locks, volatile, thread start/join).  
  **Real‑world signal**: Correctness relies on **ordering**, not just “eventually the write happens.”

#### Concurrency snippet (race + fix in Java)

```java
import java.util.concurrent.atomic.AtomicInteger;

class CounterDemo {
  static int broken = 0;
  static AtomicInteger ok = new AtomicInteger(0);

  public static void main(String[] args) throws Exception {
    Thread t1 = new Thread(() -> { for (int i = 0; i < 1_000_000; i++) { broken++; ok.incrementAndGet(); }});
    Thread t2 = new Thread(() -> { for (int i = 0; i < 1_000_000; i++) { broken++; ok.incrementAndGet(); }});
    t1.start(); t2.start();
    t1.join(); t2.join();
    System.out.println("broken=" + broken); // often < 2_000_000 due to races
    System.out.println("ok=" + ok.get());  // always 2_000_000
  }
}
```

---

### Interview questions (no-coding) — with answers

1) **Why do “high CPU” incidents sometimes get fixed by adding more threads, and sometimes get worse?**  
**Answer:** If the work is **I/O-bound** (waiting on DB/network), more threads can increase concurrency and keep the CPU busy while many requests wait. If the work is **CPU-bound**, more threads can increase **context switching**, cache misses, and lock contention—so throughput drops and tail latency rises. Real-world: an API that spends 80% time waiting on a database might benefit from a larger pool; an image-resize service doing heavy CPU math often benefits from fewer threads and better parallelism control.

2) **What’s a good mental model for “stack vs heap” when debugging crashes?**  
**Answer:** The stack is “what you’re doing right now” (call frames); the heap is “what you’re keeping around.” Real-world: a recursive parser can overflow the stack even with plenty of RAM. A request cache that keeps growing can OOM the heap even if each request is small.

3) **What does “blocking I/O” mean operationally for a web server?**  
**Answer:** A thread is **stuck waiting** for I/O completion (disk, network). With a small thread pool, a few slow clients or slow downstream calls can exhaust threads and stall the whole service. Real-world: file download endpoints that read entire files into memory and block during slow client transfers can starve other requests.

4) **How do file descriptor leaks show up in production?**  
**Answer:** You see errors like “too many open files,” new connections failing, and sometimes weird partial outages (some endpoints work; others fail). Real-world: not closing DB connections or not consuming HTTP response bodies in a client can leak sockets; load tests pass briefly then degrade after minutes/hours.

5) **What’s the practical difference between concurrency and parallelism?**  
**Answer:** Concurrency is about **overlapping** work (many in-flight tasks), while parallelism is about **simultaneous CPU execution**. Real-world: Node handles high concurrency (many sockets) well; it’s not automatically parallel for CPU-heavy work unless you add workers/processes.

6) **How do deadlocks happen even in “simple” code?**  
**Answer:** They often emerge from **inconsistent lock ordering** across code paths. Real-world: one thread locks `User` then `Account`, another locks `Account` then `User`, and under load they freeze. This is why shared lock ordering conventions and small critical sections matter.

7) **What’s starvation and how is it different from deadlock?**  
**Answer:** In deadlock, progress is impossible due to a cycle. In starvation, progress is possible but one actor rarely gets resources. Real-world: a “hot” lock held frequently by high-priority tasks causes some requests to time out repeatedly even though the system is not “stuck.”

8) **When is a semaphore a better fit than a mutex?**  
**Answer:** Use a mutex to protect a shared invariant (only one writer). Use a semaphore to **limit concurrency** to a scarce resource. Real-world: allow only 50 concurrent calls to a legacy downstream to prevent overload, while still letting other requests proceed.

9) **What does “memory visibility” mean for real-world bugs?**  
**Answer:** It means one thread can read stale values unless synchronization creates an ordering guarantee. Real-world: a “stop flag” set by one thread might never be observed by another, causing runaway tasks. This is why volatile/locks/atomic primitives matter.

10) **How do you decide whether to fix a performance issue by optimizing code vs changing architecture?**  
**Answer:** First measure: is it CPU, I/O, locking, GC, or waiting? If the bottleneck is local (tight loop, hot allocation), optimize code. If it’s systemic (single DB, single shared lock, synchronous fan-out), architecture changes (caching, queues, sharding, async) usually win. Real-world: optimizing JSON serialization helps, but it won’t fix a design that calls three slow downstream services per request without timeouts or caching.


