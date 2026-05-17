---
tags: [resource, snippets, typescript]
---

# TypeScript Snippets

> Copy-paste ready. Tested patterns.

---

## Async / Error Handling

### Retry with exponential backoff
```typescript
async function withRetry<T>(
  fn: () => Promise<T>,
  maxAttempts = 4,
  baseDelayMs = 2000
): Promise<T> {
  for (let attempt = 1; attempt <= maxAttempts; attempt++) {
    try {
      return await fn();
    } catch (err) {
      if (attempt === maxAttempts) throw err;
      const delay = baseDelayMs * Math.pow(2, attempt - 1);
      await new Promise(resolve => setTimeout(resolve, delay));
    }
  }
  throw new Error("unreachable");
}

// Usage
const result = await withRetry(() => fetch("https://api.example.com/data"));
```

### Timeout wrapper
```typescript
function withTimeout<T>(promise: Promise<T>, ms: number): Promise<T> {
  const timeout = new Promise<never>((_, reject) =>
    setTimeout(() => reject(new Error(`Timed out after ${ms}ms`)), ms)
  );
  return Promise.race([promise, timeout]);
}
```

### Safe JSON parse
```typescript
function safeJsonParse<T>(raw: string): T | null {
  try {
    return JSON.parse(raw) as T;
  } catch {
    return null;
  }
}
```

---

## File System (Node.js)

### Read file safely
```typescript
import { readFile } from "fs/promises";

async function readFileSafe(path: string): Promise<string | null> {
  try {
    return await readFile(path, "utf-8");
  } catch {
    return null;
  }
}
```

### Ensure directory exists
```typescript
import { mkdir } from "fs/promises";

async function ensureDir(path: string): Promise<void> {
  await mkdir(path, { recursive: true });
}
```

### Walk directory recursively
```typescript
import { readdir, stat } from "fs/promises";
import { join } from "path";

async function* walk(dir: string): AsyncGenerator<string> {
  for (const entry of await readdir(dir)) {
    const fullPath = join(dir, entry);
    const stats = await stat(fullPath);
    if (stats.isDirectory()) {
      yield* walk(fullPath);
    } else {
      yield fullPath;
    }
  }
}

// Usage
for await (const file of walk("./src")) {
  console.log(file);
}
```

---

## HTTP / Fetch

### Fetch with error handling
```typescript
async function apiFetch<T>(url: string, options?: RequestInit): Promise<T> {
  const response = await fetch(url, options);
  if (!response.ok) {
    const body = await response.text().catch(() => "");
    throw new Error(`HTTP ${response.status}: ${body}`);
  }
  return response.json() as Promise<T>;
}
```

### GitHub API helper (used in repo scripts)
```typescript
async function githubApi<T>(
  path: string,
  options: RequestInit = {}
): Promise<T> {
  const token = process.env.GITHUB_TOKEN;
  return apiFetch<T>(`https://api.github.com${path}`, {
    ...options,
    headers: {
      Authorization: `Bearer ${token}`,
      Accept: "application/vnd.github+json",
      "X-GitHub-Api-Version": "2022-11-28",
      ...options.headers
    }
  });
}
```

---

## Arrays & Objects

### Group by key
```typescript
function groupBy<T>(items: T[], key: keyof T): Record<string, T[]> {
  return items.reduce((groups, item) => {
    const groupKey = String(item[key]);
    return {
      ...groups,
      [groupKey]: [...(groups[groupKey] ?? []), item]
    };
  }, {} as Record<string, T[]>);
}
```

### Chunk array
```typescript
function chunk<T>(array: T[], size: number): T[][] {
  return Array.from({ length: Math.ceil(array.length / size) }, (_, i) =>
    array.slice(i * size, i * size + size)
  );
}
```

### Deep merge objects
```typescript
function deepMerge<T extends Record<string, unknown>>(
  target: T,
  source: Partial<T>
): T {
  const result = { ...target };
  for (const key of Object.keys(source) as (keyof T)[]) {
    const sourceVal = source[key];
    const targetVal = result[key];
    if (
      sourceVal &&
      targetVal &&
      typeof sourceVal === "object" &&
      typeof targetVal === "object" &&
      !Array.isArray(sourceVal)
    ) {
      result[key] = deepMerge(
        targetVal as Record<string, unknown>,
        sourceVal as Record<string, unknown>
      ) as T[keyof T];
    } else if (sourceVal !== undefined) {
      result[key] = sourceVal as T[keyof T];
    }
  }
  return result;
}
```

---

## CLI Scripts (Node.js)

### Parse CLI args
```typescript
function parseArgs(argv: string[]): Record<string, string | boolean> {
  const args: Record<string, string | boolean> = {};
  for (let i = 2; i < argv.length; i++) {
    const arg = argv[i];
    if (arg.startsWith("--")) {
      const key = arg.slice(2);
      const next = argv[i + 1];
      if (next && !next.startsWith("--")) {
        args[key] = next;
        i++;
      } else {
        args[key] = true;
      }
    }
  }
  return args;
}

// Usage
const args = parseArgs(process.argv);
// node script.js --owner msayouh --repo claude-code --dry-run
// → { owner: "msayouh", repo: "claude-code", "dry-run": true }
```

### Exec shell command
```typescript
import { execSync } from "child_process";

function exec(command: string): string {
  return execSync(command, { encoding: "utf-8" }).trim();
}

// Usage
const branch = exec("git rev-parse --abbrev-ref HEAD");
const sha = exec("git rev-parse HEAD");
```

---

## Validation

### Assert non-null (type-narrowing helper)
```typescript
function assertDefined<T>(
  value: T | null | undefined,
  message: string
): asserts value is T {
  if (value == null) {
    throw new Error(message);
  }
}

// Usage
const userId = req.headers["x-user-id"];
assertDefined(userId, "x-user-id header is required");
// userId is now string (narrowed)
```

### Environment variable loader
```typescript
function requireEnv(name: string): string {
  const value = process.env[name];
  if (!value) {
    throw new Error(`Required environment variable ${name} is not set`);
  }
  return value;
}

// At startup — fail fast if config is missing
const config = {
  apiKey: requireEnv("ANTHROPIC_API_KEY"),
  githubToken: requireEnv("GITHUB_TOKEN"),
  model: process.env.MODEL ?? "claude-sonnet-4-6"
};
```
