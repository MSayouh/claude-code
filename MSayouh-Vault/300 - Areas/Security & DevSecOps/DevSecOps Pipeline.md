---
tags: [area/security, reference, devsecops, ci-cd]
---

# DevSecOps Pipeline

> Security baked into every stage of development. Shift left.

---

## The DevSecOps Model

```
Plan → Code → Build → Test → Release → Deploy → Operate → Monitor
  ↑      ↑      ↑       ↑       ↑         ↑        ↑         ↑
Threat  SAST   Dep    DAST   Sign      Config   Runtime   Alert
Model   Lint   Scan   Tests  Verify    Audit    Protect   & Log
```

---

## Stage 1: Plan
- Threat modeling before writing code
- Security requirements in tickets
- Privacy impact assessment for user data features

**Tool:** Draw architecture diagrams, list what can go wrong, define mitigations upfront.

---

## Stage 2: Code (Developer's Gate)

### Pre-commit hooks
```bash
#!/bin/bash
# .git/hooks/pre-commit (or via husky)

# Check for secrets
if command -v trufflehog &>/dev/null; then
  trufflehog git file://. --since-commit HEAD --only-verified
fi

# Run linter
npm run lint --silent
```

### Claude Code security hook
```json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "Edit",
      "hooks": [{
        "type": "command",
        "command": "./hooks/check-no-secrets.sh"
      }]
    }]
  }
}
```

---

## Stage 3: Build — SAST & Dependency Scanning

### GitHub Actions: Security workflow
```yaml
name: Security Scan

on: [push, pull_request]

jobs:
  sast:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Run Semgrep
        uses: semgrep/semgrep-action@v1
        with:
          config: "p/security-audit p/owasp-top-ten"

  dependency-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "22"
      - run: npm ci
      - run: npm audit --audit-level=high   # Fail on high/critical
```

---

## Stage 4: Test — DAST & Security Tests

### Security-focused test cases to always write

```typescript
describe("Authentication", () => {
  it("rejects expired tokens", async () => {
    const expiredToken = generateToken({ expiresIn: "-1h" });
    const res = await request(app)
      .get("/api/protected")
      .set("Authorization", `Bearer ${expiredToken}`);
    expect(res.status).toBe(401);
  });

  it("rejects tokens signed with wrong key", async () => {
    const badToken = jwt.sign({ userId: "x" }, "wrong-secret");
    const res = await request(app)
      .get("/api/protected")
      .set("Authorization", `Bearer ${badToken}`);
    expect(res.status).toBe(401);
  });

  it("blocks SQL injection in search", async () => {
    const res = await request(app)
      .get("/api/users?search=' OR 1=1--");
    expect(res.status).not.toBe(500);  // Should not throw DB error
    expect(res.body).not.toHaveProperty("password");
  });
});
```

---

## Stage 5: Release — Signing & Verification

```bash
# Sign releases with GPG
git tag -s v1.0.0 -m "Release 1.0.0"

# Or with GitHub's Sigstore (for Actions artifacts)
# actions/attest-build-provenance
```

---

## Stage 6: Deploy — Configuration Security

### Checklist before every deploy
- [ ] No secrets in environment config files committed to repo
- [ ] `.env` files excluded from Docker image
- [ ] Minimum IAM permissions for service account
- [ ] HTTPS enforced (no HTTP fallback)
- [ ] Security headers configured (`helmet()`)
- [ ] Rate limiting configured
- [ ] Error messages don't expose internals in production

---

## Stage 7: Operate — Runtime Security

### Rate limiting (Express)
```typescript
import rateLimit from "express-rate-limit";

const authLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,  // 15 minutes
  max: 10,                     // 10 attempts
  message: "Too many login attempts",
  standardHeaders: true,
  legacyHeaders: false
});

app.post("/login", authLimiter, loginHandler);
```

---

## Stage 8: Monitor — Alerting

### What to alert on
```
🔴 Critical (immediate page):
  - Auth failures spike (>10x baseline in 5 min)
  - Admin endpoint accessed from new IP
  - Database query errors spike

🟡 Warning (next business day):
  - New dependency vulnerability (high severity)
  - Failed login attempts from single IP (>50/hour)
  - Unusual data access patterns
```

---

## Security Toolbox

| Tool | Stage | What it does |
|------|-------|-------------|
| `truffleHog` | Code | Secret scanning in git history |
| `semgrep` | Build | SAST — find security patterns |
| `npm audit` / `pip-audit` | Build | Dependency CVE scanning |
| `OWASP ZAP` | Test | DAST — scan running app |
| `Snyk` | All | Continuous vulnerability monitoring |
| `helmet` | Deploy | HTTP security headers |
| `express-rate-limit` | Deploy | Rate limiting |

---

## The Security Mindset

> Think like an attacker. For every feature you build, ask:
> 1. How could someone abuse this?
> 2. What's the worst-case scenario?
> 3. Is the impact acceptable if this goes wrong?
> 4. What would it take to detect and respond?

The `security-guidance` plugin in your Claude Code setup enforces the top checks automatically — it's your always-on security reviewer.
