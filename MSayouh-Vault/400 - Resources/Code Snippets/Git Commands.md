---
tags: [resource, snippets, git]
---

# Git Command Reference

> Every git command you'll actually need.

---

## Daily Driver

```bash
git status                          # What's changed
git diff                            # Unstaged changes
git diff --staged                   # Staged changes
git log --oneline -20               # Recent history
git log --oneline --graph --all     # Full branch graph

git add -p                          # Stage interactively (preferred)
git add <file>                      # Stage specific file
git commit -m "type(scope): msg"    # Commit
git push -u origin <branch>         # Push and track
```

---

## Branching

```bash
git checkout -b feature/name        # Create and switch to new branch
git checkout -                      # Switch to previous branch
git branch -a                       # List all branches (local + remote)
git branch -d feature/done          # Delete merged branch (safe)
git branch -D feature/forced        # Force delete (unmerged)
git branch -m old-name new-name     # Rename branch
```

---

## Syncing

```bash
git fetch origin                    # Fetch remote changes
git fetch --prune                   # Fetch + remove stale remote refs
git pull --rebase origin main       # Pull with rebase (preferred)
git push origin main                # Push to remote
git push --force-with-lease         # Force push safely (won't overwrite others' work)
```

---

## Inspecting

```bash
git show <commit>                   # Show commit details
git show HEAD~2                     # Show 2 commits ago
git blame <file>                    # Who changed each line
git log -p <file>                   # Full history of a file
git log --follow -p <file>          # History including renames
git diff main...HEAD                # Changes vs main (PR review)
git diff <branch1>..<branch2>       # Diff between branches
git shortlog -sn                    # Commit counts by author
```

---

## Undoing & Fixing

```bash
# Undo last commit (keep changes staged)
git reset --soft HEAD~1

# Undo last commit (keep changes unstaged)
git reset --mixed HEAD~1

# Undo last commit (discard changes completely)
git reset --hard HEAD~1   # ⚠️ Destructive

# Unstage a file
git restore --staged <file>

# Discard unstaged changes to a file
git restore <file>          # ⚠️ Destructive

# Fix last commit message
git commit --amend -m "corrected message"

# Add forgot file to last commit
git add forgotten-file
git commit --amend --no-edit

# Undo a specific commit (creates new commit)
git revert <commit-sha>     # Safe — doesn't rewrite history
```

---

## Stashing

```bash
git stash                           # Stash everything
git stash push -m "description"     # Named stash
git stash pop                       # Apply latest stash + remove it
git stash apply stash@{0}           # Apply without removing
git stash list                      # List all stashes
git stash drop stash@{0}            # Delete a stash
git stash clear                     # Delete all stashes
git stash show -p                   # Show stash diff
```

---

## Rebasing

```bash
# Rebase current branch onto main
git fetch origin
git rebase origin/main

# Interactive rebase — clean up last 3 commits
git rebase -i HEAD~3
# Commands: pick, reword, edit, squash, fixup, drop

# Continue after resolving conflict
git add <resolved-file>
git rebase --continue

# Abort rebase
git rebase --abort
```

---

## Cherry Picking

```bash
# Apply a specific commit to current branch
git cherry-pick <commit-sha>

# Cherry pick without committing
git cherry-pick --no-commit <commit-sha>

# Cherry pick a range
git cherry-pick A..B
```

---

## Tags

```bash
git tag v1.0.0                      # Lightweight tag
git tag -a v1.0.0 -m "Release 1.0" # Annotated tag
git push origin v1.0.0              # Push specific tag
git push origin --tags              # Push all tags
git tag -d v1.0.0                   # Delete local tag
git push origin --delete v1.0.0     # Delete remote tag
```

---

## Worktrees (multiple checkouts)

```bash
# Create a worktree for a branch
git worktree add ../project-feature feature/my-feature

# List worktrees
git worktree list

# Remove worktree
git worktree remove ../project-feature
```

---

## Searching

```bash
# Search commit messages
git log --oneline --grep="keyword"

# Search code across all commits
git log -S "function name" --oneline

# Search in current code
git grep "search term"
git grep -n "search term"           # With line numbers
```

---

## Config

```bash
git config --global user.name "MSayouh"
git config --global user.email "your@email.com"
git config --global core.editor "code --wait"
git config --global pull.rebase true    # Rebase by default on pull
git config --global init.defaultBranch main
git config --list                       # Show all config
```

---

## Clean Gone Branches (your /clean_gone command)

```bash
# Manual version of /clean_gone
git fetch --prune
git branch -vv | grep ': gone]' | awk '{print $1}' | xargs git branch -d

# Or with plugin
/clean_gone
```

---

## Emergency Commands

```bash
# Recover deleted branch (if recent)
git reflog                          # Find the SHA
git checkout -b recovered-branch <sha>

# Find what deleted a file
git log --all --full-history -- <file-path>

# See what's in the stash without applying
git stash show -p stash@{0}

# Temporarily ignore a file's changes
git update-index --skip-worktree <file>
git update-index --no-skip-worktree <file>   # Undo
```
