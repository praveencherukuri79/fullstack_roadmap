## Chapter 2 — JavaScript (Absolute Core)

### Runtime model

- **Execution context / call stack**: JS runs functions in stack frames; each call pushes a frame.  
  **Real‑world signal**: “Maximum call stack size exceeded” from recursion or accidental loops.

- **Event loop**: Schedules work between the call stack and queues (timers, I/O, microtasks).  
  **Real‑world signal**: UI freezes or server stalls when long CPU work blocks the loop.

- **Microtasks vs macrotasks**: Promise callbacks run before timers after the current stack clears.  
  **Real‑world signal**: Ordering bugs when mixing `Promise.then` and `setTimeout`.

- **Promises / async-await internals**: `async` functions return promises; `await` yields to the microtask queue.  
  **Real‑world signal**: Unhandled rejections crash processes or cause silent failures.

#### Snippet: ordering (microtasks vs macrotasks)

```js
console.log("A");
setTimeout(() => console.log("timeout"), 0);
Promise.resolve().then(() => console.log("microtask"));
console.log("B");
// Output: A, B, microtask, timeout
```

---

### Functions, scope, objects

- **Closures**: A function “remembers” variables from its outer scope.  
  **Real‑world signal**: Great for encapsulation; risky when you accidentally keep large objects alive.

- **Scope chain / hoisting**: Identifier lookup walks outward; `var` hoists differently than `let/const`.  
  **Real‑world signal**: “Why is this undefined?” because of `var` hoisting or temporal dead zone with `let`.

- **Prototypes / inheritance**: Objects delegate property lookup via prototype chain.  
  **Real‑world signal**: Polyfills and framework internals rely on prototype behaviors.

- **`this` binding rules**: Depends on call site (method call, plain function, `bind`, arrow).  
  **Real‑world signal**: Handlers lose `this` when passed as callbacks.

#### Snippet: closure + `this`

```js
function makeCounter() {
  let n = 0;                 // closed over
  return () => ++n;          // arrow inherits `this`, but we don't need it here
}

const c = makeCounter();
console.log(c(), c());       // 1 2

const obj = { x: 10, getX() { return this.x; } };
const f = obj.getX;
console.log(f());            // undefined (or global), because `this` is lost
console.log(obj.getX());     // 10
```

---

### Data handling & correctness

- **Immutability**: Don’t mutate shared state; create new values.  
  **Real‑world signal**: React state updates and cache invalidation depend on immutability.

- **Shallow vs deep copy**: Shallow copies share nested references; deep copies clone recursively.  
  **Real‑world signal**: “I updated one user and another changed too” because nested objects are shared.

- **Structured cloning**: Browser/Node algorithm to deep-clone many built-ins safely.  
  **Real‑world signal**: Use `structuredClone` for safe copies vs `JSON.parse(JSON.stringify(...))`.

#### Snippet: shallow copy bug + fix

```js
const a = { user: { name: "Sam" } };
const shallow = { ...a };
shallow.user.name = "Priya";
console.log(a.user.name); // Priya (shared nested reference)

const deep = structuredClone(a);
deep.user.name = "Lee";
console.log(a.user.name); // Priya (now independent)
```

---

### Performance & memory

- **Memory leaks**: Unbounded growth (listeners, caches, timers, globals).  
  **Real‑world signal**: RSS steadily grows; GC pauses increase; container OOM kills.

- **GC behavior**: Engines reclaim unreachable objects; large heaps mean slower collections.  
  **Real‑world signal**: Tail latency spikes from GC under allocation pressure.

- **Performance profiling**: Measure, don’t guess (CPU profiles, heap snapshots).  
  **Real‑world signal**: “It’s slow” becomes “JSON parsing is 40% CPU” with profiles.

#### Snippet: classic leak (event listeners) + cleanup

```js
// Browser example (same idea in Node with EventEmitter):
function mount(button) {
  const onClick = () => console.log("clicked");
  button.addEventListener("click", onClick);

  return () => {
    button.removeEventListener("click", onClick); // prevents leaks
  };
}
```

---

### Interview questions (no-coding) — with answers

1) **Explain the event loop like you would to a teammate debugging “random latency spikes.”**  
**Answer:** JavaScript runs on a single call stack. The event loop picks work from queues when the stack is clear. If you block the stack with CPU-heavy work, *everything* waits: timers, incoming requests, UI events. Real-world: a Node API that parses huge JSON synchronously can freeze all requests; in the browser, a heavy render loop makes scrolling janky.

2) **What’s the practical difference between microtasks and macrotasks?**  
**Answer:** Microtasks (promise reactions) run *before* the next timer/I/O callback after the current stack completes. Real-world: code that mixes `Promise.then` and `setTimeout` can execute in surprising order and cause “it works locally but breaks in prod” timing assumptions.

3) **Why do closures both help and hurt in production?**  
**Answer:** They help encapsulate state cleanly (counters, factories, memoization). They hurt when they unintentionally retain large objects or DOM nodes, preventing GC. Real-world: a closure capturing a huge response body and storing it in a long-lived handler can cause steady memory growth.

4) **How does `this` cause bugs in real apps?**  
**Answer:** `this` depends on the call site, not where the function is written (except arrows). Real-world: passing a method as a callback to a library loses the object context; the fix is binding, wrapping, or using class fields/arrow methods depending on style.

5) **When does immutability matter beyond “React likes it”?**  
**Answer:** It improves predictability and makes caching/memoization correct. Real-world: if you mutate shared objects, you can corrupt in-memory caches, create subtle race-like behavior across async callbacks, and make debugging nearly impossible because past state changes unexpectedly.

6) **Why is `JSON.parse(JSON.stringify(x))` a risky deep copy?**  
**Answer:** It loses types (Date → string), drops undefined/functions, fails on circular references, and can be slow. Real-world: copying request objects this way can break validation or cause subtle data corruption; structured cloning or explicit mapping is safer.

7) **What’s a common source of memory leaks in the browser vs Node?**  
**Answer:** Browser: forgotten DOM event listeners, detached DOM nodes retained in arrays, long-lived timers. Node: unbounded caches, leaked EventEmitter listeners, holding onto request/response objects, and not closing streams. Real-world: a WebSocket server that never removes listeners per connection slowly leaks memory until OOM.

8) **How do you reason about async code correctness without “guessing timing”?**  
**Answer:** Treat each async boundary as a possible interleaving point and define invariants. Real-world: if two concurrent requests update the same in-memory map, order is nondeterministic; you need locking, queuing, or external transactional storage for correctness.

9) **What does “CPU-bound vs IO-bound” look like in Node metrics?**  
**Answer:** CPU-bound shows high CPU, increasing event-loop lag, and rising latency even if downstreams are healthy. IO-bound shows time waiting on DB/HTTP, with CPU relatively lower, and thread pools (libuv) or connection pools saturating first. Real-world: adding caching helps IO-bound; moving CPU work to workers helps CPU-bound.

10) **Why can “faster code” still be “slower system”?**  
**Answer:** Local optimizations can increase contention or amplify downstream load. Real-world: removing a debounce or adding parallel fan-out might reduce median latency for one endpoint but overload a shared DB, increasing tail latency for everyone. System performance is about the whole dependency graph.


