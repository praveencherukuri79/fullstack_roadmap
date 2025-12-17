## Chapter 3 — TypeScript (At Scale)

### Type system essentials

- **Structural typing**: Compatibility is based on shape, not declared name.  
  **Real‑world signal**: Two “different” interfaces can be assignable if they have the same fields.

- **Nominal vs structural typing**: TS is structural; you simulate nominal via branding.  
  **Real‑world signal**: Prevent mixing `UserId` and `OrderId` with branded types.

- **`interface` vs `type`**: `interface` merges and is great for object shapes; `type` is better for unions, primitives, mapped/conditional combos.  
  **Real‑world signal**: Libraries prefer `interface` for public extension points.

#### Snippet: nominal-ish “brands”

```ts
type Brand<T, B extends string> = T & { readonly __brand: B };
type UserId = Brand<string, "UserId">;
type OrderId = Brand<string, "OrderId">;

function loadUser(id: UserId) {}
const uid = "u_123" as UserId;
loadUser(uid);
// loadUser("o_999" as OrderId); // error: OrderId not assignable to UserId
```

---

### Generics & advanced types

- **Generics**: Parameterize types to keep correctness without duplication.  
  **Real‑world signal**: Typed API clients, typed data access, typed hooks.

- **Constraints**: Restrict generic types with `extends`.  
  **Real‑world signal**: “Must have an `id` field” for shared utilities.

- **Conditional types**: Types that branch based on input types.  
  **Real‑world signal**: Derive return types from input options (e.g., `as const` flags).

- **Mapped types**: Transform properties across an object type (`Readonly<T>`, `Partial<T>`).  
  **Real‑world signal**: Build DTOs and “patch” payload types safely.

- **Utility types**: `Pick`, `Omit`, `Record`, `ReturnType`, etc.  
  **Real‑world signal**: Reduce boilerplate in large codebases.

#### Snippet: typed “patch” DTO

```ts
type User = { id: string; email: string; name: string; createdAt: Date };
type UserPatch = Partial<Pick<User, "email" | "name">>;

function updateUser(id: string, patch: UserPatch) {
  // only email/name are allowed; createdAt can't be patched
}
```

---

### Unions, narrowing, and safety

- **Discriminated unions**: Use a tag field to safely narrow variants.  
  **Real‑world signal**: Model API responses and UI states (idle/loading/success/error).

- **Type narrowing**: TS refines types via control flow (`if`, `switch`, predicates).  
  **Real‑world signal**: Remove `as` casts by using proper narrowing.

- **`any` vs `unknown` vs `never`**:
  - `any`: turns off type checking (dangerous at scale).
  - `unknown`: safe “I don’t know yet”; you must narrow.
  - `never`: impossible state; great for exhaustiveness checks.

#### Snippet: exhaustive checks

```ts
type Result =
  | { kind: "ok"; value: string }
  | { kind: "error"; message: string };

function render(r: Result) {
  switch (r.kind) {
    case "ok": return r.value;
    case "error": return `ERR: ${r.message}`;
    default: {
      const _exhaustive: never = r;
      return _exhaustive;
    }
  }
}
```

---

### Tooling & build pipelines

- **TS config (`tsconfig`)**: Compiler settings define safety and build output.  
  **Real‑world signal**: Enabling `strict` prevents entire classes of runtime bugs.

- **Build pipelines**: `tsc`, bundlers (Vite/Webpack), path aliases, incremental builds, type-check in CI.  
  **Real‑world signal**: Fast feedback locally, strong guarantees in CI.

#### Snippet: “safe by default” tsconfig starter

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "skipLibCheck": true
  }
}
```

---

### Interview questions (no-coding) — with answers

1) **How does TypeScript reduce production bugs if it doesn’t run at runtime?**  
**Answer:** TS prevents whole categories of mistakes *before* deploy: wrong shapes, missing fields, incorrect assumptions about null/undefined, and incompatible refactors. Real-world: you rename a field in a DTO—TS catches every consumer; without it, you ship and only some user flows break.

2) **What is structural typing, and when is it a surprise?**  
**Answer:** Types are compatible if their shapes match, regardless of “names.” Surprise: two different domain IDs that are both `string` become interchangeable. Real-world: mixing `userId` and `orderId` can silently compile unless you brand them.

3) **When do you prefer `unknown` over `any`?**  
**Answer:** Use `unknown` when data is untrusted or external (API responses, JSON). It forces narrowing and validation. Real-world: if a partner API changes shape, `any` lets runtime exceptions slip into production; `unknown` pushes you to validate and fail gracefully.

4) **How do discriminated unions help UI and API design?**  
**Answer:** They encode valid states and force exhaustive handling. Real-world: a request state must be idle/loading/success/error; unions prevent “success with no data” or “error without message” accidental states.

5) **What’s the risk of “type-level complexity” at scale?**  
**Answer:** Overly clever types slow builds, confuse engineers, and reduce velocity. Real-world: 5-second type-check becomes 60 seconds; devs start using `as any` and the safety net collapses.

6) **What TS compiler options typically give the biggest safety wins?**  
**Answer:** `strict`, `noUncheckedIndexedAccess`, and good `tsconfig` hygiene. Real-world: indexing into maps/arrays is a common source of undefined; this option forces you to handle missing values instead of crashing in production.

7) **How do you prevent “types drift” from runtime truth?**  
**Answer:** Validate at boundaries and generate types from schemas or vice versa (OpenAPI/JSON Schema/Zod). Real-world: a TS type says a field exists, but the backend stopped sending it—without runtime validation you get undefined behavior and brittle UI.

8) **When would you choose `interface` over `type` (or vice versa) in a team codebase?**  
**Answer:** Use `interface` for public object shapes intended for extension/merging; `type` for unions and advanced composition. Real-world: library-style definitions use interfaces so users can augment; domain models might use unions to represent real variants.

9) **How does TypeScript change the way you refactor?**  
**Answer:** It makes refactoring safer and more aggressive because the compiler acts like a high-confidence reviewer. Real-world: you can split a module, rename parameters, and change return types while confidently updating all call sites.

10) **What’s your approach when you must integrate a “loosely typed” third-party library?**  
**Answer:** Wrap it behind a small, strongly typed adapter and validate inputs/outputs. Real-world: you isolate unsafe edges and keep the rest of the codebase clean; incident response becomes easier because the risky behavior is centralized.


