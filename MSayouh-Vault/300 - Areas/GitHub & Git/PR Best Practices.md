---
tags: [area/github, reference]
---

# PR Best Practices

> A great PR is a gift to the reviewer. Make their job easy.

---

## The Perfect PR

1. **One concern** — One PR, one thing. Don't bundle unrelated changes.
2. **Under 400 lines** — If bigger, break it up or add context
3. **Self-reviewing first** — Review your own diff before asking others
4. **Context in the description** — Why, not what (the diff shows what)
5. **Tests included** — If you changed behavior, tests must change too

---

## PR Description Template

```markdown
## What

One sentence: what changed?

## Why

Why was this change needed? What problem does it solve?

## How

Brief description of the approach. Any non-obvious decisions?

## Testing

How was this tested? What should reviewers verify?

## Screenshots / Output

(If applicable)

## Related

- Closes #123
- Depends on #456
```

---

## PR Title Format

Follow Conventional Commits:
```
feat(scope): add X capability
fix(scope): resolve Y issue  
refactor(scope): simplify Z
docs: update setup instructions
chore: pin dependencies to commit SHAs
```

**Good:** `feat(hooks): add PreToolUse security validation`
**Bad:** `update stuff`, `fixes`, `WIP`

---

## Pre-PR Checklist

```
[ ] Rebased on latest main
[ ] Self-reviewed the full diff
[ ] Removed debug code, console.logs
[ ] All tests pass locally
[ ] New behavior has tests
[ ] No secrets or credentials in the diff
[ ] PR description explains the "why"
[ ] PR is focused on one concern
[ ] File changes make sense together
```

---

## Reviewing PRs Effectively

### With the code-review plugin
```
/code-review
```
Runs 5 parallel agents:
1. CLAUDE.md compliance
2. Bug detection
3. Historical context
4. PR history patterns
5. Code comment quality

### Manual review checklist
- [ ] Does the code do what the PR description says?
- [ ] Are there edge cases not handled?
- [ ] Is there any security concern? (OWASP Top 10)
- [ ] Could this break anything else?
- [ ] Is the code readable by a future developer?
- [ ] Are tests meaningful (not just coverage padding)?

---

## Responding to Review Comments

**To approve:** "LGTM! Ship it."

**To request changes:** Be specific — say what's wrong AND how to fix it:
- ❌ "This isn't great"
- ✅ "This function should handle the case where `user` is null. Consider adding a guard at line 42: `if (!user) return`"

**Prefixes for non-blocking comments:**
- `nit:` — Minor style/preference, don't block merge
- `optional:` — Good to have but not required
- `q:` — Genuine question, not a change request
- `blocking:` — Must be addressed before merge

---

## GitHub CLI Quick Reference

```bash
# List open PRs
gh pr list

# View a PR
gh pr view 123

# Checkout a PR locally
gh pr checkout 123

# Create a PR (Claude Code does this via /commit-push-pr)
gh pr create --title "..." --body "..."

# Check PR status / CI
gh pr status
gh pr checks

# Merge a PR
gh pr merge 123 --squash

# Close without merging
gh pr close 123
```

---

## The /commit-push-pr Workflow

```
1. Stage your changes (git add)
2. Run /commit-push-pr in Claude Code
3. Claude:
   a. Generates a conventional commit message
   b. Commits
   c. Pushes to remote branch
   d. Opens a PR with a proper description
4. Review the PR description Claude generated
5. Add reviewers
```

This is your standard shipping workflow. Use it.
