---
tags: [resource, reference, github-actions, ci-cd]
---

# GitHub Actions

> CI/CD automation as code. Runs in `.github/workflows/`.

---

## Anatomy of a Workflow

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "22"
          cache: "npm"

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

      - name: Build
        run: npm run build
```

---

## Key Triggers

```yaml
on:
  push:
    branches: [main, develop]
    paths: ["src/**", "package.json"]   # Only run if these change

  pull_request:
    types: [opened, synchronize, reopened]

  schedule:
    - cron: "0 9 * * 1"   # Every Monday at 9am UTC

  workflow_dispatch:        # Manual trigger from GitHub UI
    inputs:
      environment:
        description: "Deploy target"
        required: true
        default: "staging"

  workflow_call:            # Called from another workflow
```

---

## Common Steps

### Checkout
```yaml
- uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683  # v4, pinned to SHA
  with:
    fetch-depth: 0          # Full history (needed for some tools)
    token: ${{ secrets.GITHUB_TOKEN }}
```

### Node.js setup with cache
```yaml
- uses: actions/setup-node@v4
  with:
    node-version: "22"
    cache: "npm"

- run: npm ci               # Always use ci in CI (not npm install)
```

### Python setup
```yaml
- uses: actions/setup-python@v5
  with:
    python-version: "3.12"
    cache: "pip"

- run: pip install -r requirements.txt
```

### Cache dependencies manually
```yaml
- uses: actions/cache@v4
  with:
    path: ~/.npm
    key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
    restore-keys: |
      ${{ runner.os }}-node-
```

---

## Secrets & Environment Variables

```yaml
env:
  NODE_ENV: production

steps:
  - name: Deploy
    env:
      API_KEY: ${{ secrets.API_KEY }}
      GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}   # Auto-provided
    run: ./deploy.sh
```

Set secrets in: **Repo Settings → Secrets and variables → Actions**

---

## Matrix Builds (test across versions)

```yaml
strategy:
  matrix:
    node-version: [18, 20, 22]
    os: [ubuntu-latest, windows-latest]

runs-on: ${{ matrix.os }}

steps:
  - uses: actions/setup-node@v4
    with:
      node-version: ${{ matrix.node-version }}
```

---

## Job Dependencies

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps: [...]

  build:
    needs: test           # Only runs if test passes
    runs-on: ubuntu-latest
    steps: [...]

  deploy:
    needs: [test, build]  # Waits for both
    runs-on: ubuntu-latest
    steps: [...]
```

---

## Conditional Steps

```yaml
- name: Deploy to production
  if: github.ref == 'refs/heads/main' && github.event_name == 'push'
  run: ./deploy-prod.sh

- name: Comment on PR
  if: github.event_name == 'pull_request'
  uses: actions/github-script@v7
  with:
    script: |
      github.rest.issues.createComment({
        issue_number: context.issue.number,
        owner: context.repo.owner,
        repo: context.repo.repo,
        body: 'Tests passed! ✅'
      })
```

---

## Security Best Practices

```yaml
# Pin actions to full commit SHA (not tags — tags can move)
- uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683  # v4

# Minimal permissions
permissions:
  contents: read
  pull-requests: write    # Only what's needed

# Don't use pull_request_target for untrusted code
# Use pull_request instead

# Avoid printing secrets in logs
- run: echo "::add-mask::${{ secrets.MY_SECRET }}"
```

---

## Useful Actions

| Action | Purpose |
|--------|---------|
| `actions/checkout` | Checkout code |
| `actions/setup-node` | Node.js setup |
| `actions/setup-python` | Python setup |
| `actions/cache` | Cache dependencies |
| `actions/upload-artifact` | Save build artifacts |
| `actions/download-artifact` | Load saved artifacts |
| `actions/github-script` | Run JS against GitHub API |
| `codecov/codecov-action` | Upload test coverage |

---

## Scripts from msayouh/claude-code

The repo uses these workflow patterns:
- `scripts/issue-lifecycle.ts` — Called by workflow to manage issue state
- `scripts/auto-close-duplicates.ts` — Triggered on new issues to find duplicates
- `scripts/lifecycle-comment.ts` — Adds comments when issues change state
- `scripts/sweep.ts` — Periodic cleanup via scheduled workflow

Pattern: TypeScript scripts that are invoked by GitHub Actions workflows via `npx ts-node` or compiled JS.
