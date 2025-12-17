## Chapter 8 — Spring Boot (Enterprise Backbone)

### Spring Core

- **ApplicationContext**: The IoC container that holds and wires beans.  
  **Real‑world signal**: Startup errors often come from bean conflicts/missing beans.

- **Bean lifecycle / scopes**: Creation, injection, init, destroy; scopes like singleton/request/session.  
  **Real‑world signal**: Putting request data into singleton beans causes data leaks across requests.

- **Auto‑configuration**: Boot configures defaults based on classpath and properties.  
  **Real‑world signal**: “It works by magic” until you have two DB drivers and wrong one is picked.

- **Profiles**: Environment-specific configs (`dev`, `prod`).  
  **Real‑world signal**: Accidental prod config in dev (or vice versa) breaks deployments.

---

### Spring MVC

- **Validation**: Bean validation annotations for request DTOs.  
  **Real‑world signal**: Prevents bad data from reaching DB/business logic.

- **Exception handling**: `@ControllerAdvice` to map exceptions to responses.  
  **Real‑world signal**: Without it, clients get inconsistent errors and you leak stack traces.

- **Filters vs interceptors**:
  - Filters: servlet layer, before MVC (auth, logging).
  - Interceptors: MVC layer, around controller handling.
  **Real‑world signal**: Security/auth often uses filters; request timing can be either.

- **Async processing / scheduling**: Non-blocking controllers, background jobs.  
  **Real‑world signal**: Offload long tasks; don’t block request threads for emails/reports.

#### Snippet: validation + consistent errors

```java
import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;
import org.springframework.http.*;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.*;

record CreateUserReq(@Email String email, @NotBlank String name) {}

@RestController
class UserController {
  @PostMapping("/users")
  public ResponseEntity<?> create(@RequestBody @jakarta.validation.Valid CreateUserReq req) {
    return ResponseEntity.status(201).body(req);
  }
}

@RestControllerAdvice
class Errors {
  @ExceptionHandler(MethodArgumentNotValidException.class)
  ResponseEntity<?> bad(MethodArgumentNotValidException ex) {
    return ResponseEntity.badRequest().body(
      java.util.Map.of("error","validation_failed")
    );
  }
}
```

---

### Transactions & data access

- **Transactions (propagation, isolation)**:
  - Propagation decides how nested calls share transactions.
  - Isolation controls visibility between concurrent transactions.
  **Real‑world signal**: “Double charge” or “lost update” bugs often = wrong isolation/locking strategy.

- **Spring Data JPA / Hibernate internals**: ORM maps entities ↔ tables; persistence context tracks changes.  
  **Real‑world signal**: Hidden queries and lazy loading are the #1 surprise.

- **N+1 problem**: One query loads parents, then N queries load children.  
  **Real‑world signal**: Works in dev, melts in prod because data size grows.

- **Caching**: Cache expensive reads (application, Hibernate second-level, HTTP).  
  **Real‑world signal**: Incorrect caching causes stale data or security leaks.

#### Snippet: the N+1 smell (and a fix idea)

```java
// Typical symptom: iterating lazy children triggers N extra SELECTs.
// Fix patterns: join fetch, entity graphs, DTO queries, batch fetching.
@Query("select o from Order o join fetch o.items where o.id = :id")
Optional<Order> findByIdWithItems(@Param("id") Long id);
```

---

### Spring Security

- **Filter chain**: Security is a chain of filters that can authenticate/authorize requests.  
  **Real‑world signal**: Order matters; custom filters placed wrong can break auth.

- **JWT / OAuth2**:
  - JWT: stateless token; must validate signature, issuer, audience, expiry.
  - OAuth2: delegated authorization; flows like auth code.
  **Real‑world signal**: Most auth bugs are token validation mistakes or clock skew.

- **Actuator / metrics / health checks**: Operational endpoints.  
  **Real‑world signal**: Essential for Kubernetes readiness/liveness and alerting.

#### Snippet: Actuator health for load balancers

```properties
management.endpoints.web.exposure.include=health,info,metrics,prometheus
management.endpoint.health.probes.enabled=true
```

---

### Interview questions (no-coding) — with answers

1) **What is the Spring ApplicationContext in practical terms?**  
**Answer:** It’s the container that builds your object graph, manages lifecycle, and injects dependencies. Real-world: in a large service, it’s what ensures the same configured DB client is reused everywhere, and it’s where misconfigurations surface at startup.

2) **What’s a common “bean scope” bug in web apps?**  
**Answer:** Accidentally storing request-specific state in a singleton bean. Real-world: one user’s request data leaks into another user’s response because the bean is shared across threads/requests.

3) **Why do teams like auto-configuration, and what’s the downside?**  
**Answer:** It speeds bootstrapping and standardizes defaults. Downside: “invisible configuration” can surprise you. Real-world: a classpath change enables a new auto-config and alters security or serialization behavior without an explicit code change.

4) **Filters vs interceptors: when does it matter?**  
**Answer:** Filters run earlier in the servlet chain and can handle low-level concerns like security, CORS, compression. Interceptors live closer to controllers. Real-world: authentication typically belongs in filters; request logging can be either, but must consider what data is available at each stage.

5) **How do you design error handling so clients don’t hate you?**  
**Answer:** Use consistent error schemas, correct status codes, and stable “error codes” for programmatic handling. Real-world: if every endpoint returns different error formats, client teams write brittle parsing and incidents increase during edge cases.

6) **Explain the N+1 problem as you’d describe it to a product manager.**  
**Answer:** The app asks the database “one small question” many times instead of one bigger question, making the page slower as data grows. Real-world: a list page that loads 100 orders and then queries items for each order turns into 101 DB queries.

7) **How do transactions and isolation levels show up as real failures?**  
**Answer:** If isolation is too weak, you get anomalies (lost updates, double processing). If it’s too strong, you get contention and timeouts. Real-world: inventory systems need careful locking to avoid overselling; reporting queries can block writes if not isolated appropriately.

8) **What’s your approach to avoiding “hidden queries” in JPA/Hibernate?**  
**Answer:** Enable SQL logging in lower envs, use tracing/metrics for DB calls, and design repositories intentionally (DTO queries, fetch joins, entity graphs). Real-world: you keep performance predictable by making data access explicit.

9) **What are common JWT mistakes in enterprise APIs?**  
**Answer:** Not validating signature/issuer/audience, not handling expiry/clock skew, and trusting untrusted claims. Real-world: a token from the wrong environment (dev vs prod) might be accepted if issuer validation is sloppy.

10) **Why are Actuator health checks “platform critical”?**  
**Answer:** They are how orchestrators decide whether to route traffic and whether to restart instances. Real-world: incorrect readiness checks can route traffic to an app that hasn’t warmed up or is missing DB connectivity, causing rolling outages.


