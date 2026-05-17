---
tags: [area/security, reference]
---

# Security Best Practices

> Rules that don't change. Internalize these.

---

## The Golden Rules

1. **Never trust user input** — Validate, sanitize, encode at every boundary
2. **Least privilege** — Services and users get minimum permissions needed
3. **Defense in depth** — Multiple layers; one failure doesn't mean total failure
4. **Fail secure** — On error, deny access (not grant it)
5. **Don't roll your own crypto** — Use established libraries
6. **Secrets are never in code** — Environment variables, secret managers only
7. **Log everything suspicious, never log secrets**

---

## Secret Management

### Never Do This
```javascript
// ❌ NEVER
const apiKey = "sk-abc123...";
const dbPassword = "hunter2";
```

### Always Do This
```javascript
// ✅ Correct
const apiKey = process.env.API_KEY;
if (!apiKey) throw new Error("API_KEY not set");
```

### For Claude Code Projects
```bash
# .env (never commit)
ANTHROPIC_API_KEY=sk-ant-...
GITHUB_TOKEN=ghp_...

# .gitignore (always include)
.env
.env.local
*.key
*.pem
credentials.json
```

---

## Input Validation

### TypeScript (Zod)
```typescript
import { z } from "zod";

const UserSchema = z.object({
  email: z.string().email(),
  age: z.number().int().min(0).max(150),
  role: z.enum(["user", "admin"])
});

// Throws if invalid
const user = UserSchema.parse(req.body);
```

### Python (Pydantic)
```python
from pydantic import BaseModel, EmailStr, Field

class User(BaseModel):
    email: EmailStr
    age: int = Field(ge=0, le=150)
    role: Literal["user", "admin"]

user = User(**request.json)  # Raises ValidationError if invalid
```

---

## SQL Injection Prevention

```python
# ❌ NEVER
query = f"SELECT * FROM users WHERE name = '{user_input}'"

# ✅ Always parameterized
cursor.execute("SELECT * FROM users WHERE name = %s", (user_input,))
```

```typescript
// ❌ NEVER
const query = `SELECT * FROM users WHERE name = '${userInput}'`;

// ✅ Always parameterized (with Prisma, Drizzle, etc.)
const user = await db.user.findFirst({ where: { name: userInput } });

// ✅ Raw SQL with params
await db.$queryRaw`SELECT * FROM users WHERE name = ${userInput}`;
```

---

## Authentication Patterns

### JWT Best Practices
```javascript
// Use short expiry + refresh tokens
const token = jwt.sign(
  { userId: user.id, role: user.role },
  process.env.JWT_SECRET,
  { expiresIn: "15m" }  // Short-lived
);

// Verify properly
try {
  const decoded = jwt.verify(token, process.env.JWT_SECRET);
} catch (e) {
  return res.status(401).json({ error: "Invalid token" });
}
```

### Password Hashing
```javascript
import bcrypt from "bcrypt";

// Hash
const hash = await bcrypt.hash(password, 12);  // Cost factor 12+

// Verify
const isValid = await bcrypt.compare(candidatePassword, hash);
```

---

## XSS Prevention

```javascript
// ❌ Never insert raw user content into DOM
element.innerHTML = userContent;

// ✅ Use textContent for text
element.textContent = userContent;

// ✅ Or encode for HTML context
function escapeHtml(str) {
  return str
    .replace(/&/g, "&amp;")
    .replace(/</g, "&lt;")
    .replace(/>/g, "&gt;")
    .replace(/"/g, "&quot;")
    .replace(/'/g, "&#039;");
}
```

---

## Command Injection (Bash/Shell)

```javascript
// ❌ Never
const { exec } = require("child_process");
exec(`ls ${userInput}`);

// ✅ Use execFile with array args (no shell)
const { execFile } = require("child_process");
execFile("ls", [userInput]);

// ✅ Or shellescape
import { shellEscape } from "shell-quote";
exec(`ls ${shellEscape([userInput])}`);
```

---

## HTTPS & Headers

```javascript
// Essential security headers (Express)
app.use(helmet());  // Sets all critical headers

// Manually:
res.setHeader("X-Content-Type-Options", "nosniff");
res.setHeader("X-Frame-Options", "DENY");
res.setHeader("X-XSS-Protection", "1; mode=block");
res.setHeader("Strict-Transport-Security", "max-age=31536000; includeSubDomains");
res.setHeader("Content-Security-Policy", "default-src 'self'");
```

---

## Dependency Security

```bash
# Check for vulnerabilities regularly
npm audit
npm audit fix

pip install pip-audit
pip-audit

# Check in CI
npm audit --audit-level=high  # Fail on high severity
```

---

## The Security-Guidance Plugin Pattern

Your repo's `security-guidance` plugin uses hooks to enforce these rules during Claude Code sessions. Study its implementation to understand how to automate security policy enforcement.

Key idea: **Security policies as code** → hooks enforce them at runtime.
