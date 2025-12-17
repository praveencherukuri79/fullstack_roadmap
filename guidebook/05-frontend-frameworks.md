## Chapter 5 — Frontend Frameworks

### Angular (Enterprise‑grade)

- **Angular architecture**: Components + templates + services; strong conventions.  
  **Real‑world signal**: Large teams ship consistently because patterns are enforced.

- **Modules vs standalone components**: Standalone reduces NgModule complexity; modules still common in legacy apps.  
  **Real‑world signal**: Migration projects gradually move from modules → standalone.

- **Change detection**: Default checks lots of bindings; `OnPush` reduces work.  
  **Real‑world signal**: Big pages get slow due to excessive checks.

- **Zones**: Zone.js patches async APIs to trigger change detection.  
  **Real‑world signal**: Unexpected CD runs after timers/promises; debugging “why did this rerender?”

- **Signals**: New reactive primitive for fine-grained updates.  
  **Real‑world signal**: Better performance/ergonomics than manual RxJS for local UI state.

- **RxJS fundamentals (Observable/Subject/BehaviorSubject, hot vs cold)**: Streams of values over time.  
  **Real‑world signal**: HTTP calls are usually cold; UI event streams are hot.

- **switchMap / mergeMap / concatMap / exhaustMap**:
  - `switchMap`: cancel previous (typeahead search).
  - `mergeMap`: run concurrently (fan-out requests).
  - `concatMap`: queue sequentially (ordered writes).
  - `exhaustMap`: ignore new until done (prevent double-submit).

- **Reactive forms**: Form state as a model (`FormControl`, validators).  
  **Real‑world signal**: Complex enterprise forms stay maintainable.

- **DI hierarchy**: Providers at root/module/component scope.  
  **Real‑world signal**: Accidental multiple singletons when providers are scoped incorrectly.

- **Guards / interceptors**: Routing security + cross-cutting HTTP logic.  
  **Real‑world signal**: Auth checks and token refresh live here.

- **Pipes**: Pure transformations in templates.  
  **Real‑world signal**: Expensive pipes hurt performance unless pure/memoized.

- **Lazy loading**: Split bundles by route/feature.  
  **Real‑world signal**: Faster initial load; watch out for too many chunks.

- **Module Federation / micro-frontends**: Deploy parts independently.  
  **Real‑world signal**: Org-scale apps where teams own separate surfaces.

- **Performance optimization**: `OnPush`, trackBy, avoid template thrash, measure with Angular DevTools.  
  **Real‑world signal**: Latency/jank often comes from over-rendering.

#### Snippet: RxJS operator choice (typeahead search)

```ts
// Pseudo Angular service snippet
searchTerms$
  .pipe(
    debounceTime(200),
    distinctUntilChanged(),
    switchMap((q) => http.get(`/api/search?q=${encodeURIComponent(q)}`)) // cancels previous
  )
  .subscribe(renderResults);
```

---

### React (Modern UI)

- **Virtual DOM / reconciliation**: React computes UI diffs and updates the DOM.  
  **Real‑world signal**: Performance depends on render frequency and component tree size.

- **Hooks lifecycle**: State/effects run based on render cycles.  
  **Real‑world signal**: Misused hooks cause infinite loops or stale state.

- **`useEffect` pitfalls**: Dependency arrays, cleanup, double-invocation in StrictMode.  
  **Real‑world signal**: “Why is my API called twice?” in dev; “why is this leaking?” without cleanup.

- **Controlled vs uncontrolled inputs**: React state-driven vs DOM-driven.  
  **Real‑world signal**: Controlled is consistent; uncontrolled is simpler for large forms with refs.

- **State immutability**: New references allow fast change detection.  
  **Real‑world signal**: Mutations cause UI not to update or memoization to fail.

- **Context**: Dependency injection for UI state; overuse causes rerenders.  
  **Real‑world signal**: Large contexts become global “rerender buttons.”

- **Redux / Recoil**: External state management tradeoffs.  
  **Real‑world signal**: Redux for auditability/large apps; smaller apps often don’t need it.

- **Concurrent rendering / Suspense**: React can pause/resume rendering and coordinate async UI.  
  **Real‑world signal**: Better perceived performance but requires careful data patterns.

- **Memoization**: `memo`, `useMemo`, `useCallback`—only when it helps.  
  **Real‑world signal**: Premature memoization adds bugs; measure first.

#### Snippet: `useEffect` cleanup + stable deps

```tsx
import { useEffect, useState } from "react";

export function Clock() {
  const [now, setNow] = useState(() => Date.now());

  useEffect(() => {
    const id = window.setInterval(() => setNow(Date.now()), 1000);
    return () => window.clearInterval(id); // prevents leaks
  }, []); // stable deps

  return <div>{new Date(now).toLocaleTimeString()}</div>;
}
```

---

### Interview questions (no-coding) — with answers

1) **In Angular, what are common causes of “mysterious” performance issues on large pages?**  
**Answer:** Excessive change detection cycles, too many bindings, expensive pipes, and lack of `trackBy` in large lists. Real-world: an enterprise table with thousands of rows rerenders repeatedly because some timer or websocket triggers change detection frequently.

2) **How do you decide when to use RxJS in Angular vs simpler state mechanisms (like Signals/local state)?**  
**Answer:** Use RxJS for streams that naturally change over time (websocket events, typeahead, combined async dependencies) and when composition operators simplify logic. Use simpler local state when it’s “component state” with minimal async composition. Real-world: using RxJS everywhere can make onboarding hard; using it selectively keeps codebase approachable.

3) **What’s the biggest “gotcha” with Observables for new engineers?**  
**Answer:** Cold vs hot and subscriptions: cold streams don’t do anything until subscribed; hot streams keep producing. Real-world: a team accidentally triggers multiple HTTP calls because multiple subscriptions occur, causing duplicated load and inconsistent UI states.

4) **In React, why can Context cause performance regressions?**  
**Answer:** Any change to a context value triggers rerenders of all consumers. Real-world: putting large “app state” into one context means typing in one field rerenders half the app; splitting contexts or using selectors fixes it.

5) **How do you reason about React re-renders when debugging jank?**  
**Answer:** Identify what state changes frequently, where it lives, and which components depend on it. Real-world: moving state closer to where it’s used, memoizing only hot components, and avoiding unstable props can drastically cut render work.

6) **What are typical causes of “useEffect infinite loops”?**  
**Answer:** Unstable dependencies (new objects/functions every render), effects that update state without proper guards, or derived state recalculated in effect. Real-world: building request params as `{}` inline and listing it in deps causes endless re-fetch.

7) **Controlled vs uncontrolled inputs: how do you choose?**  
**Answer:** Controlled inputs provide consistent validation and state sync; uncontrolled can reduce rerenders for huge forms and integrate with native browser behavior. Real-world: complex enterprise forms often use controlled with form libs; very large forms may prefer uncontrolled + refs for performance.

8) **When do micro-frontends help, and when are they a trap?**  
**Answer:** Help when teams need independent deploy cycles and ownership boundaries. Trap when they duplicate dependencies, fragment UX, and increase operational complexity. Real-world: micro-frontends can work for large orgs with clear contracts, but small teams often move slower with them.

9) **How do you ensure consistency in UI architecture across multiple teams?**  
**Answer:** Shared design system, component library, linting conventions, and cross-team RFCs. Real-world: without shared primitives, every team reimplements modals, tables, and auth handling differently and bugs multiply.

10) **How do you debug “works in dev, breaks in prod” in frontend frameworks?**  
**Answer:** Differences often come from build optimizations, environment config, caching, and race conditions. Real-world: production uses minified bundles, aggressive caching, and different API base URLs; missing source maps makes diagnosis harder—so invest in observability and release discipline.


