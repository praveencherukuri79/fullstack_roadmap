## Chapter 15 — Engineering Maturity

- **Debugging production issues**: Form hypotheses, use logs/metrics/traces, reproduce minimally, mitigate first.  
  **Real‑world signal**: Fast mitigations (feature flags, rate limits, rollbacks) prevent long outages.

- **Reading legacy code**: Understand intent, invariants, and tests; change in small safe steps.  
  **Real‑world signal**: Most profitable software is “old,” not greenfield.

- **Code reviews**: Improve design, correctness, readability; spread knowledge.  
  **Real‑world signal**: Strong teams catch bugs before prod and build shared standards.

- **Documentation**: Preserve decisions and runbooks; reduce bus factor.  
  **Real‑world signal**: On-call success depends on docs more than heroics.

- **Trade‑off discussions**: State constraints, compare options, decide and record why.  
  **Real‑world signal**: Good engineers make *explicit* tradeoffs (latency vs consistency vs cost).

- **Estimation**: Break into tasks, identify unknowns, add buffers, communicate confidence.  
  **Real‑world signal**: Underestimation causes crunch, quality drops, and missed deadlines.

- **Saying NO to bad designs**: Protect users and systems; propose alternatives.  
  **Real‑world signal**: Staff+ engineers prevent “clever” designs that explode in operations.

#### Snippet: incident note template (copy/paste)

```text
Incident: <title>
Start/End: <timestamps>
Impact: <who/what>
Detection: <alert / user report>
Root cause: <technical cause + contributing factors>
Mitigation: <what stopped the bleeding>
Fix: <what prevents recurrence>
Follow-ups: <owners + due dates>
```

---

### Interview questions (no-coding) — with answers

1) **How do you debug a production issue when you can’t reproduce it locally?**  
**Answer:** Use observability: narrow scope via metrics, find examples via tracing/logs, form hypotheses, and test safely with feature flags or shadow traffic. Real-world: you identify that only one region and one endpoint is impacted, then discover a specific downstream dependency is timing out due to a config drift.

2) **What’s your incident response priority order?**  
**Answer:** Mitigate impact first (rollback, disable feature, rate limit), then diagnose root cause, then implement prevention. Real-world: users care that the service works; deep root-cause analysis can happen after stabilization, not during active outage escalation.

3) **What makes a good postmortem?**  
**Answer:** Blameless, specific root cause and contributing factors, and concrete follow-ups with owners/dates. Real-world: “human error” is not a root cause; missing guardrails and unclear runbooks are.

4) **How do you approach reading legacy code without breaking it?**  
**Answer:** Find invariants, add characterization tests, change in small steps, and use feature flags. Real-world: you refactor a critical billing module behind a flag and compare outputs between old and new paths before switching.

5) **What do you look for in a code review beyond correctness?**  
**Answer:** Clarity, maintainability, performance implications, security, and operational impact. Real-world: a PR that adds a new DB query inside a loop may be correct but dangerous at scale.

6) **How do you estimate work when there are unknowns?**  
**Answer:** Break into tasks, highlight risks, include spikes for discovery, and communicate confidence. Real-world: you estimate an integration with a third-party by allocating time for contract clarification and sandbox validation, not just coding.

7) **How do you say “no” effectively to a bad design?**  
**Answer:** Tie it to user impact, reliability, and long-term cost; propose safer alternatives. Real-world: instead of “no microservices,” you explain operational overhead and suggest a modular monolith with clear boundaries first.

8) **How do you prevent “tribal knowledge” from becoming a single point of failure?**  
**Answer:** Write runbooks, document decisions (ADRs), and rotate on-call ownership with mentorship. Real-world: the system becomes resilient when multiple engineers can safely operate it without the original author.

9) **How do you balance speed vs quality in a high-pressure environment?**  
**Answer:** Use risk-based decisions: ship small increments, test critical paths, and keep rollback easy. Real-world: you skip non-critical refactors during a launch, but you don’t skip data integrity checks.

10) **What does “engineering maturity” look like as a measurable outcome?**  
**Answer:** Faster recovery (lower MTTR), fewer severe incidents, predictable delivery, and high onboarding speed. Real-world: mature teams can deploy daily with low risk because they’ve invested in observability, testing, and safe rollout practices.


