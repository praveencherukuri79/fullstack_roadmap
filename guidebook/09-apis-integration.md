## Chapter 9 — APIs & Integration

### REST

- **HTTP method semantics**:
  - `GET`: read (safe).
  - `POST`: create/submit.
  - `PUT`: replace (idempotent).
  - `PATCH`: partial update.
  - `DELETE`: delete (idempotent if designed well).
  **Real‑world signal**: Caches and proxies assume these semantics—violating them causes weird bugs.

- **Idempotency**: Repeating a request yields the same result.  
  **Real‑world signal**: Payments need idempotency keys to prevent double charges.

- **Status codes**: Contracts for clients (`200/201/204`, `400/401/403`, `404`, `409`, `429`, `500`).  
  **Real‑world signal**: Bad status codes break retries and client UX.

- **Pagination / filtering / sorting**: Keep responses bounded and queryable.  
  **Real‑world signal**: “Load all users” endpoints die as data grows.

- **Versioning / backward compatibility**: Additive changes preferred; breaking changes require versioning.  
  **Real‑world signal**: Mobile clients lag behind; you must support old schemas.

#### Snippet: idempotency key for POST (payments-style)

```http
POST /charges
Idempotency-Key: 2c6c0b5f-1d2f-4c2e-9c2e-2a9c5b8a4f01
Content-Type: application/json

{"amountCents":1999,"currency":"USD","source":"tok_visa"}
```

---

### API security

- **API keys**: Simple identification; not a full auth solution.  
  **Real‑world signal**: Keys leak; rotate and scope them; use rate limiting.

- **OAuth2**: Delegated access with standard flows.  
  **Real‑world signal**: Enterprise SSO and third-party integrations depend on it.

- **JWT (signed vs encrypted)**:
  - Signed (JWS): integrity/authenticity.
  - Encrypted (JWE): confidentiality (rare; adds complexity).
  **Real‑world signal**: Don’t put secrets in signed-only JWTs; clients can read them.

- **Token expiry & refresh**: Short-lived access tokens + refresh tokens.  
  **Real‑world signal**: Stolen access tokens have limited value; refresh requires extra protections.

- **Rate limiting**: Protects upstream dependencies and prevents abuse.  
  **Real‑world signal**: Without it, one noisy client takes down the system.

- **CORS**: Browser rule controlling cross-origin JS access to responses.  
  **Real‑world signal**: “Works in Postman, fails in browser” = CORS misconfig.

- **CSRF vs XSS**:
  - CSRF: trick a browser into sending authenticated requests.
  - XSS: inject JS and steal tokens/act as user.
  **Real‑world signal**: Cookie auth needs CSRF protections; token-in-localStorage is XSS-sensitive.

#### Snippet: CORS (Express example)

```js
import cors from "cors";
app.use(cors({
  origin: ["https://app.example.com"],
  methods: ["GET","POST","PUT","PATCH","DELETE"],
  credentials: true
}));
```

---

### OpenAPI / Swagger

- **Spec-first vs code-first**:
  - Spec-first: contract drives implementation.
  - Code-first: code generates docs.
  **Real‑world signal**: Spec-first reduces integration friction across teams.

- **Documentation**: Interactive docs reduce support load.  
  **Real‑world signal**: Good examples and error schemas prevent client bugs.

- **Contract testing**: Verify clients and servers against the same contract.  
  **Real‑world signal**: Prevents breaking changes from reaching production.

#### Snippet: minimal OpenAPI path (illustrative)

```yaml
openapi: 3.0.3
info: { title: Users API, version: 1.0.0 }
paths:
  /users/{id}:
    get:
      parameters:
        - in: path
          name: id
          required: true
          schema: { type: string }
      responses:
        "200":
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties: { id: {type: string}, email: {type: string} }
```

---

### Interview questions (no-coding) — with answers

1) **What does idempotency mean, and why does it matter most in payments/order systems?**  
**Answer:** Idempotency means repeating the same request won’t create multiple side effects. Real-world: a mobile network drops the response after charging a card; the client retries; without idempotency the customer is charged twice.

2) **How do you choose status codes in a way that improves reliability?**  
**Answer:** Status codes guide client behavior: retries, user messaging, and error handling. Real-world: returning `500` for validation errors causes clients to retry and waste capacity; returning `429` with retry hints protects the system.

3) **When do you version an API, and what changes should be backward compatible?**  
**Answer:** Additive changes (new fields) should be backward compatible. Breaking changes (renaming/removing fields, changing semantics) often require versioning. Real-world: older mobile apps may keep calling old endpoints for months—so you can’t break them casually.

4) **What are common pagination pitfalls at scale?**  
**Answer:** Offset pagination (`page=10000`) gets slower as data grows and can produce duplicates/misses if data changes. Real-world: cursor-based pagination (using a stable sort key) yields better performance and consistency.

5) **How do you design APIs to avoid “chatty” client behavior?**  
**Answer:** Provide endpoints that match client needs without requiring many round trips (batching, embedding, filtering). Real-world: a dashboard that calls 20 endpoints on load increases latency and failure probability; a carefully designed aggregate endpoint reduces that.

6) **What’s the difference between authentication and authorization in API design?**  
**Answer:** AuthN proves identity; AuthZ enforces permissions. Real-world: many breaches happen when endpoints authenticate users but forget to check ownership, allowing IDOR (accessing someone else’s data by changing an ID).

7) **CORS: why does it confuse teams?**  
**Answer:** Because it’s a browser security model, not a server-to-server rule. Real-world: calls from Postman succeed but the browser blocks access to response data; teams mistakenly add auth workarounds instead of configuring allowed origins/headers correctly.

8) **JWT: what are the real production tradeoffs?**  
**Answer:** Stateless and scalable, but revocation and session invalidation are harder; tokens can leak; clock skew and rotation must be managed. Real-world: logout semantics require token blacklists or short expiry with refresh tokens.

9) **Why do rate limits belong in the API layer, not just at the edge?**  
**Answer:** Edge limits protect entry points, but per-user/per-tenant/per-endpoint limits protect internal dependencies and fairness. Real-world: one tenant can abuse a heavy endpoint and starve others unless you enforce limits with tenant context.

10) **How do OpenAPI contracts improve team velocity in practice?**  
**Answer:** They reduce ambiguity: clients generate SDKs, QA tests against schemas, and changes are reviewed as contract diffs. Real-world: multi-team orgs avoid “guess the payload” integration failures and shorten onboarding time.


