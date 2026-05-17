---
tags: [area/github, reference]
---

# Git Workflows

---

## Branch Strategy (Trunk-Based Development)

```
main (always deployable)
  ├── feature/short-lived-feature
  ├── fix/specific-bug
  └── claude/task-name-XXXXX   ← Claude Code branches
```

- Feature branches are short-lived (1–3 days max)
- Always branch from main
- PR → review → squash merge → delete branch

---

## Daily Workflow

```bash
# Start of day: get latest
git fetch origin
git rebase origin/main

# New feature
git checkout -b feature/my-feature
# ... work ...
git add -p           # Stage interactively (review what you're committing)
git commit -m "feat: add X"
git push -u origin feature/my-feature
# → open PR → /commit-push-pr via Claude Code
```

---

## Commit Message Format (Conventional Commits)

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

**Types:**
| Type | When |
|------|------|
| `feat` | New feature |
| `fix` | Bug fix |
| `refactor` | Code change that's neither feat nor fix |
| `docs` | Documentation only |
| `test` | Adding/updating tests |
| `chore` | Build process, tooling changes |
| `perf` | Performance improvement |
| `ci` | CI/CD changes |

**Examples:**
```
feat(hooks): add PreToolUse security validation
fix(agent): handle null response in tool executor
docs(readme): update installation instructions
chore: pin GitHub Actions to commit SHAs
```

---

## Useful Commands

### Inspection
```bash
git log --oneline -20                    # Recent commits
git log --oneline --graph --all          # Visual branch graph
git diff HEAD~1                          # What changed in last commit
git diff main...HEAD                     # All changes vs main
git show <commit>                        # Show a specific commit
git blame <file>                         # Who changed each line
```

### Fixing Mistakes
```bash
# Undo last commit (keep changes staged)
git reset --soft HEAD~1

# Unstage a file
git restore --staged <file>

# Discard unstaged changes to a file
git restore <file>

# Fix last commit message
git commit --amend -m "corrected message"

# Interactive rebase (clean up last N commits)
git rebase -i HEAD~3
```

### Stashing
```bash
git stash                     # Save work in progress
git stash pop                 # Restore last stash
git stash list                # List all stashes
git stash drop stash@{0}      # Delete a stash
```

### Branches
```bash
git branch -a                 # List all branches (including remote)
git branch -d feature/done    # Delete merged branch
git branch -D feature/forced  # Force delete unmerged branch
git checkout -                 # Switch to previous branch
```

### Remote
```bash
git fetch origin              # Fetch remote changes (don't merge)
git pull --rebase origin main # Pull and rebase (preferred over merge)
git push -u origin feature    # Push and track remote
git remote -v                 # Show remote URLs
```

---

## Rebase vs Merge

**Rebase** (preferred for feature branches):
```bash
git rebase origin/main   # Replay your commits on top of main
```
- Keeps history linear
- Use before opening a PR

**Merge** (for integrating branches):
```bash
git merge feature/my-feature   # Creates a merge commit
```
- Preserves branch history
- Use when you want to see when a feature was integrated

---

## Conflict Resolution

```bash
# When rebase hits a conflict:
# 1. Fix the conflict in the file
# 2. Stage the file
git add <conflicted-file>
# 3. Continue rebase
git rebase --continue

# To abort and go back to before rebase
git rebase --abort
```

---

## .gitignore Essentials

```gitignore
# Environment
.env
.env.local
.env.*.local

# Dependencies
node_modules/
.venv/
__pycache__/
*.pyc

# Build output
dist/
build/
*.js.map

# OS
.DS_Store
Thumbs.db

# IDE
.vscode/settings.json
.idea/
*.swp

# Secrets
*.pem
*.key
credentials.json
service-account.json
```

---

## Clean Gone Branches

After PRs are merged, remote tracking branches become stale ("gone"):
```bash
# Manual
git fetch --prune
git branch -vv | grep ': gone]' | awk '{print $1}' | xargs git branch -d

# Via plugin
/clean_gone
```
