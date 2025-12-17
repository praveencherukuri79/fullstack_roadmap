## Chapter 14 — Security (Always Tested)

- **OWASP Top 10**: Common web vulnerabilities (injection, broken auth, misconfig, etc.).  
  **Real‑world signal**: Security reviews and pentests map directly to these categories.

- **SQL injection**: Untrusted input becomes query logic.  
  **Real‑world signal**: Data leaks, account takeover; prevents compliance.

- **XSS**: Injected script runs in user’s browser.  
  **Real‑world signal**: Session theft, defacement, silent actions as the user.

- **CSRF**: Browser sends authenticated request without user intent.  
  **Real‑world signal**: Cookie-based auth must defend with SameSite + tokens.

- **Authentication vs authorization**: AuthN = who you are; AuthZ = what you can do.  
  **Real‑world signal**: Many breaches are AuthZ bugs (IDOR: Insecure Direct Object References).

- **Secrets management**: Store/rotate secrets outside code (vaults, KMS, secret stores).  
  **Real‑world signal**: Leaked `.env` or git history is a real incident.

- **Encryption at rest**: Protect stored data (disk/db).  
  **Real‑world signal**: Required for many compliance regimes; helps if storage is compromised.

- **Encryption in transit**: TLS everywhere between clients and services.  
  **Real‑world signal**: Prevents MITM and credential theft on networks.

#### Snippet: parameterized query (prevents SQL injection)

```sql
-- BAD (string concatenation):
-- SELECT * FROM users WHERE email = '" + email + "';

-- GOOD (parameterized):
SELECT id, email FROM users WHERE email = $1;
```

#### Snippet: security headers baseline

```http
Content-Security-Policy: default-src 'self'
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Referrer-Policy: no-referrer
```

---

### Interview questions (no-coding) — with answers

1) **What’s the difference between “broken authentication” and “broken authorization” in real incidents?**  
**Answer:** Broken authentication lets attackers become a user (credential stuffing, weak session handling). Broken authorization lets an authenticated user access data they shouldn’t (IDOR). Real-world: many breaches come from IDOR—changing `/users/123` to `/users/124` and seeing someone else’s data.

2) **How do you prevent SQL injection at the system level (not just “sanitize inputs”)?**  
**Answer:** Use parameterized queries/ORM safely, least-privilege DB users, and strong input validation at boundaries. Real-world: even if an injection exists, a restricted DB role can reduce blast radius (read-only vs full admin).

3) **XSS: what’s the most common modern cause?**  
**Answer:** Rendering untrusted HTML or unsafe string interpolation in the DOM, plus weak CSP. Real-world: a “rich text” feature that stores HTML can become an XSS vector if sanitization is incomplete and CSP is permissive.

4) **CSRF: when is it a real risk today?**  
**Answer:** When auth uses cookies automatically sent by browsers. Real-world: if your bank uses cookies for session auth, a malicious site can trick the browser into sending POST requests unless you enforce SameSite and CSRF tokens.

5) **JWT: what are the top validation checks you must do?**  
**Answer:** Verify signature, issuer, audience, expiry, and algorithm constraints; handle key rotation. Real-world: accepting tokens with the wrong issuer (dev vs prod) or wrong audience leads to privilege escalation.

6) **How should secrets be handled in CI/CD and runtime?**  
**Answer:** Never store in git; inject via secret stores; scope access; rotate; audit usage. Real-world: leaked API keys happen—rotation runbooks and short-lived credentials prevent long-term compromise.

7) **What does “encryption at rest” protect you from, and what doesn’t it protect you from?**  
**Answer:** It protects if disks/snapshots are stolen. It does not protect from an attacker who already has DB access. Real-world: if an attacker compromises app credentials, encryption at rest won’t stop data exfiltration—authorization and monitoring matter.

8) **What’s a practical approach to implementing least privilege?**  
**Answer:** Separate roles for read/write/admin, separate service accounts per service, and restrict network paths. Real-world: your reporting service shouldn’t be able to delete customer tables; reducing privileges reduces incident severity.

9) **How do you handle security patches without breaking delivery velocity?**  
**Answer:** Automate dependency scanning, patch regularly, and have fast rollbacks. Real-world: teams that patch weekly avoid “big bang” upgrades; those that ignore it eventually get forced into risky emergency upgrades during incidents.

10) **How do you detect security issues early?**  
**Answer:** Logging/auditing, anomaly detection (rate limits, geo anomalies), and threat modeling during design. Real-world: “someone tried 10k logins in 2 minutes” should alert; audit logs for admin actions are essential for forensics.


