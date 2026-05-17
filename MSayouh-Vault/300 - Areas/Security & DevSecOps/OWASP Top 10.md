---
tags: [area/security, reference, owasp]
---

# OWASP Top 10 (2021)

> The canonical list of web application security risks. Know these cold.

---

## A01 — Broken Access Control

**What:** Users can act outside their intended permissions.

**Examples:**
- Accessing other users' data by changing an ID in the URL
- Privilege escalation (regular user → admin)
- Missing function-level access control

**Prevention:**
- Deny by default
- Check authorization on every request, not just UI
- Implement access control once in server-side code
- Log failures, alert on repeated failures

```typescript
// Always check: can THIS user do THIS to THIS resource?
if (resource.ownerId !== currentUser.id && !currentUser.isAdmin) {
  throw new ForbiddenError();
}
```

---

## A02 — Cryptographic Failures

**What:** Failures related to cryptography that expose sensitive data.

**Examples:**
- Transmitting sensitive data in cleartext (HTTP, not HTTPS)
- Weak/old algorithms (MD5, SHA1)
- Storing passwords without hashing
- Not encrypting sensitive data at rest

**Prevention:**
- Force HTTPS (HSTS)
- Use bcrypt/Argon2 for passwords
- AES-256 for encryption
- Never use MD5/SHA1 for security purposes

---

## A03 — Injection

**What:** Hostile data tricks the interpreter into executing unintended commands.

**Types:** SQL, LDAP, OS command, NoSQL, XPath injection.

**Prevention:** See [[Security Best Practices#SQL Injection Prevention]]

```python
# ❌ Vulnerable
cursor.execute(f"SELECT * FROM users WHERE id = {user_id}")

# ✅ Safe
cursor.execute("SELECT * FROM users WHERE id = %s", (user_id,))
```

---

## A04 — Insecure Design

**What:** Security flaws in design, not just implementation.

**Examples:**
- No rate limiting on sensitive operations
- Recovery questions as security mechanism
- Storing credit cards unnecessarily

**Prevention:**
- Threat modeling before building
- Secure design patterns
- Reference architectures

---

## A05 — Security Misconfiguration

**What:** Insecure default configurations, unnecessary features enabled, default credentials.

**Examples:**
- Default admin passwords left unchanged
- Error messages exposing stack traces
- Unnecessary ports open
- Missing security headers
- S3 buckets with public read/write

**Prevention:**
- Automated configuration scanning
- Minimal footprint (disable unused features)
- Security headers (`helmet()` in Express)

---

## A06 — Vulnerable and Outdated Components

**What:** Using components with known vulnerabilities.

**Prevention:**
```bash
npm audit          # Check for Node.js vulnerabilities
pip-audit          # Check for Python vulnerabilities
```

- Update dependencies regularly
- Remove unused dependencies
- Subscribe to security advisories

---

## A07 — Identification and Authentication Failures

**What:** Attacks on authentication — credential stuffing, brute force, session hijacking.

**Prevention:**
- bcrypt for passwords (cost factor ≥ 12)
- Rate limit login attempts
- Implement MFA
- Don't expose session IDs in URLs
- Invalidate sessions on logout
- Short JWT expiry + refresh tokens

---

## A08 — Software and Data Integrity Failures

**What:** Code and infrastructure that doesn't protect against integrity violations.

**Examples:**
- Unsigned package updates
- Insecure deserialization
- Supply chain attacks (like npm package hijacking)

**Prevention:**
- Verify signatures on dependencies
- Pin dependency versions
- Review CI/CD pipeline security
- Never deserialize untrusted data with native methods

---

## A09 — Security Logging and Monitoring Failures

**What:** Insufficient logging allows attackers to go undetected.

**What to log:**
- All authentication attempts (success and failure)
- Access control failures
- Input validation failures
- All admin actions

**What NOT to log:**
- Passwords (even hashed)
- API keys / tokens
- Credit card numbers
- PII beyond what's necessary

---

## A10 — Server-Side Request Forgery (SSRF)

**What:** Application fetches a remote resource based on user-supplied URL without validation.

**Example:** `GET /fetch?url=http://169.254.169.254/latest/meta-data/` → AWS metadata theft.

**Prevention:**
```javascript
// Validate URL scheme and host
const allowedHosts = ["api.example.com", "cdn.example.com"];
const url = new URL(userSuppliedUrl);

if (!allowedHosts.includes(url.hostname)) {
  throw new Error("URL not allowed");
}

// Block internal IP ranges
const blocked = /^(127\.|10\.|172\.(1[6-9]|2\d|3[01])\.|192\.168\.|169\.254\.)/;
if (blocked.test(resolvedIp)) {
  throw new Error("Requests to internal IPs not allowed");
}
```

---

## Quick Reference Card

| # | Name | One-liner fix |
|---|------|--------------|
| A01 | Broken Access Control | Check auth server-side on every request |
| A02 | Crypto Failures | HTTPS everywhere, bcrypt passwords |
| A03 | Injection | Parameterized queries, no string concat |
| A04 | Insecure Design | Threat model before building |
| A05 | Misconfiguration | Secure defaults, disable unused features |
| A06 | Outdated Components | `npm audit`, update regularly |
| A07 | Auth Failures | Rate limiting, MFA, short session lifetimes |
| A08 | Integrity Failures | Pin deps, verify signatures |
| A09 | Logging Failures | Log auth events, never log secrets |
| A10 | SSRF | Allowlist external URLs, block internal IPs |
