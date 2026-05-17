---
tags: [area/engineering, reference, typescript]
---

# TypeScript

> The language of Claude Code plugins and scripts.

---

## Setup

```bash
# Init a new TypeScript project
npm init -y
npm install -D typescript @types/node ts-node
npx tsc --init
```

`tsconfig.json` baseline:
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "outDir": "./dist",
    "rootDir": "./src",
    "declaration": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

---

## Type Patterns

### Discriminated Unions (model state clearly)
```typescript
type Result<T> =
  | { status: "ok"; data: T }
  | { status: "error"; message: string };

function processResult<T>(result: Result<T>) {
  if (result.status === "ok") {
    console.log(result.data);    // TypeScript knows this exists
  } else {
    console.error(result.message); // And this
  }
}
```

### Branded Types (prevent mixing IDs)
```typescript
type UserId = string & { readonly _brand: "UserId" };
type ProjectId = string & { readonly _brand: "ProjectId" };

function createUserId(id: string): UserId {
  return id as UserId;
}

// Now you can't accidentally pass a ProjectId where UserId is expected
```

### Utility Types (use these)
```typescript
// Make all fields optional
Partial<User>

// Make all fields required
Required<User>

// Make all fields readonly
Readonly<User>

// Pick specific fields
Pick<User, "id" | "email">

// Omit specific fields
Omit<User, "password">

// Extract return type of a function
ReturnType<typeof myFunction>

// Extract type of array elements
type Element = User[][number]; // = User
```

---

## Async Patterns

### Error handling with Result type
```typescript
async function fetchUser(id: string): Promise<Result<User>> {
  try {
    const response = await fetch(`/api/users/${id}`);
    if (!response.ok) {
      return { status: "error", message: `HTTP ${response.status}` };
    }
    const data = await response.json();
    return { status: "ok", data };
  } catch (e) {
    return { status: "error", message: String(e) };
  }
}
```

### Parallel execution
```typescript
// Run all in parallel, fail fast if any fails
const [users, projects, settings] = await Promise.all([
  fetchUsers(),
  fetchProjects(),
  fetchSettings()
]);

// Run all, collect successes and failures
const results = await Promise.allSettled([
  fetchUsers(),
  fetchProjects()
]);

results.forEach(result => {
  if (result.status === "fulfilled") {
    console.log(result.value);
  } else {
    console.error(result.reason);
  }
});
```

---

## Module Patterns

### Barrel exports (clean public API)
```typescript
// src/index.ts — export only what's public
export { UserService } from "./services/user";
export type { User, CreateUserInput } from "./types/user";
// Keep internal implementations private
```

### Singleton services
```typescript
class DatabaseService {
  private static instance: DatabaseService;
  private constructor() {}

  static getInstance(): DatabaseService {
    if (!DatabaseService.instance) {
      DatabaseService.instance = new DatabaseService();
    }
    return DatabaseService.instance;
  }
}

const db = DatabaseService.getInstance();
```

---

## Type Guards
```typescript
function isUser(value: unknown): value is User {
  return (
    typeof value === "object" &&
    value !== null &&
    "id" in value &&
    "email" in value
  );
}

// Usage
const data: unknown = JSON.parse(response);
if (isUser(data)) {
  console.log(data.email); // Type safe
}
```

---

## Zod for Runtime Validation
```typescript
import { z } from "zod";

const UserSchema = z.object({
  id: z.string().uuid(),
  email: z.string().email(),
  role: z.enum(["user", "admin"]),
  createdAt: z.string().datetime()
});

type User = z.infer<typeof UserSchema>; // Derive type from schema

// At runtime boundary (API response, user input):
const user = UserSchema.parse(rawData); // Throws if invalid
const result = UserSchema.safeParse(rawData); // Returns {success, data/error}
```

---

## Claude Code Script Pattern (from repo scripts)

```typescript
#!/usr/bin/env node
import { execSync } from "child_process";
import { readFileSync } from "fs";

// Get GitHub token from environment
const token = process.env.GITHUB_TOKEN;
if (!token) {
  console.error("GITHUB_TOKEN not set");
  process.exit(1);
}

// Main async function pattern
async function main() {
  // ... logic
}

main().catch(err => {
  console.error(err);
  process.exit(1);
});
```
