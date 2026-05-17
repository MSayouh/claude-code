---
tags: [moc, area/engineering]
---

# Software Engineering — Map of Content

---

## Languages & Runtimes

- [[TypeScript|TypeScript]] — Primary language for Claude Code plugins & scripts
- [[Python|Python]] — Secondary language (agent scripts, automation)
- [[DevContainers|DevContainers]] — Reproducible dev environments

---

## Key Files in msayouh/claude-code

| File | Language | Purpose |
|------|---------|---------|
| `scripts/sweep.ts` | TypeScript | Cleanup automation |
| `scripts/lifecycle-comment.ts` | TypeScript | Issue lifecycle |
| `scripts/issue-lifecycle.ts` | TypeScript | Issue state management |
| `scripts/auto-close-duplicates.ts` | TypeScript | Duplicate issue handling |
| `scripts/backfill-duplicate-comments.ts` | TypeScript | Comment backfilling |
| `scripts/gh.sh` | Bash | GitHub CLI wrapper |
| `Script/run_devcontainer_claude_code.ps1` | PowerShell | DevContainer launcher |

---

## Design Principles

1. **Simple > Clever** — Code is read more than written
2. **Explicit > Implicit** — Name things what they are
3. **Small functions** — One concern, one function
4. **No premature abstraction** — Three similar lines > wrong abstraction
5. **Types everywhere** (TypeScript) — Types are documentation
6. **Validate at boundaries** — User input, API responses, env vars

---

## Code Review Criteria

When reviewing (or having Claude review) your code:
- Correctness — Does it do what it's supposed to?
- Security — OWASP Top 10 check
- Performance — Are there obvious bottlenecks?
- Readability — Can a future-you understand it?
- Tests — Does it have meaningful tests?

---

## References

- [[TypeScript|TypeScript Patterns]]
- [[Python|Python Patterns]]
- [[../../400 - Resources/Code Snippets/TypeScript Snippets|TypeScript Snippets]]
- [[../../400 - Resources/Code Snippets/Python Snippets|Python Snippets]]
