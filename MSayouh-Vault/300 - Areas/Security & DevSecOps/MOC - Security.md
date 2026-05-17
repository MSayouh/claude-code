---
tags: [moc, area/security]
---

# Security & DevSecOps — Map of Content

> Shift security left. Build it in, not bolt it on.

---

## Core Knowledge

- [[Security Best Practices|Security Best Practices]] — Principles and patterns
- [[OWASP Top 10|OWASP Top 10]] — The canonical vulnerability list
- [[DevSecOps Pipeline|DevSecOps Pipeline]] — Security in CI/CD

---

## Security in Claude Code Context

The `security-guidance` plugin in your repo uses **PreToolUse hooks** to enforce security guardrails. This is a powerful pattern:

```
User asks Claude to do something
         ↓
  PreToolUse hook fires
         ↓
  Security check runs
         ↓
  Block if violation / Allow if clean
         ↓
  Claude proceeds (or retries with feedback)
```

This means you can **codify your security policies as hooks** and Claude enforces them automatically.

---

## Security Checklist for Code Review

- [ ] No hardcoded secrets, tokens, passwords
- [ ] No SQL string concatenation (use parameterized queries)
- [ ] No eval() or dynamic code execution with user input
- [ ] Input validation at all system boundaries
- [ ] Output encoding for HTML/JS context
- [ ] Authentication and authorization checks in place
- [ ] Sensitive data not logged
- [ ] Dependencies scanned for vulnerabilities
- [ ] Error messages don't leak internals

---

## Tools

| Tool | Purpose |
|------|---------|
| `npm audit` | Node.js dependency vulnerabilities |
| `pip-audit` | Python dependency vulnerabilities |
| `semgrep` | Static analysis for security patterns |
| `truffleHog` | Secret scanning in git history |
| `OWASP ZAP` | Web app security testing |
| `Snyk` | Continuous vulnerability monitoring |

---

## Resources

- [[Security Best Practices|Security Best Practices]]
- [[OWASP Top 10|OWASP Top 10]]
