---
tags: [resource, reference, claude-code, docs]
---

# Claude Code Documentation Reference

> Key documentation links and summaries. Full docs at code.claude.com/docs.

---

## Official Docs (code.claude.com/docs)

| Section | URL | What's there |
|---------|-----|-------------|
| Overview | `/en/overview` | What Claude Code is |
| Setup | `/en/setup` | Installation, auth, config |
| Agent SDK | `/en/agent-sdk` | Building custom agents |
| Plugins | `/en/plugins` | Plugin system |
| Hooks | `/en/hooks` | Hook configuration |
| MCP | `/en/mcp` | MCP server setup |
| Settings | `/en/settings` | All settings options |
| Data Usage | `/en/data-usage` | Privacy and data policies |
| Agent View | `/en/agent-view` | `claude agents` dashboard |
| Web (Remote) | `code.claude.com/docs/en/claude-code-on-the-web` | Remote execution |

---

## Key Concepts Quick Reference

### Models Available (May 2026)
| Model | ID | Notes |
|-------|-----|-------|
| Opus 4.7 | `claude-opus-4-7` | Most capable; Fast mode default |
| Sonnet 4.6 | `claude-sonnet-4-6` | Default model (yours now) |
| Haiku 4.5 | `claude-haiku-4-5-20251001` | Fast sidequeries |

### Permission Modes
| Mode | Description |
|------|-------------|
| `auto` | Claude decides |
| `default` | Ask per tool |
| `bypass` | No prompts (careful!) |

Cycle with `Shift+Tab`.

### Settings Hierarchy
```
~/.claude/settings.json          ← Global (all projects)
.claude/settings.json            ← Project (committed)
.claude/settings.local.json      ← Project (not committed, personal)
```

---

## Recent Changelog Highlights (v2.1.139–2.1.143)

### Agent View (`claude agents`)
- Lists every session: running, blocked, done
- Accepts `--add-dir`, `--settings`, `--mcp-config`, `--plugin-dir`
- Accepts `--permission-mode`, `--model`, `--effort`
- `←` to detach session to background

### `/goal` Command
- Set a completion condition: `/goal All tests pass`
- Claude works autonomously across turns until met
- Shows live elapsed/turns/tokens overlay

### Plugin Improvements
- `claude plugin disable` blocks if another plugin depends on it
- Plugins with root `SKILL.md` auto-surfaced as a skill
- `claude plugin details <name>` shows component inventory + token cost

### Hooks Improvements
- `args: string[]` exec form — no shell, no quoting issues
- `continueOnBlock` on `PostToolUse` — feed rejection back to Claude
- `terminalSequence` for desktop notifications from hooks
- `CLAUDE_PROJECT_DIR` now in hook environment

### Background Sessions
- `/bg` preserves `--mcp-config`, `--settings`, `--add-dir`, `--plugin-dir`
- `worktree.bgIsolation: "none"` setting for repos where worktrees are impractical

---

## Settings.json Full Reference

```json
{
  "model": "claude-sonnet-4-6",
  
  "permissions": {
    "defaultMode": "auto",
    "allow": [
      "Bash(git *)",
      "Bash(npm *)",
      "Bash(ls *)",
      "Read(*)"
    ],
    "ask": [
      "Bash(rm *)"
    ],
    "deny": []
  },

  "env": {
    "NODE_ENV": "development"
  },

  "hooks": {
    "PreToolUse": [...],
    "PostToolUse": [...],
    "SessionStart": [...],
    "Stop": [...]
  },

  "worktree": {
    "bgIsolation": "worktree"
  }
}
```

---

## Claude Code on the Web (Remote Execution)

Key facts for web sessions:
- Runs in isolated ephemeral container
- Fresh repo clone each session
- Container reclaimed after inactivity
- **Must commit + push before session ends**
- DevContainer config used for environment setup
- Network policy set at environment creation

Full docs: `code.claude.com/docs/en/claude-code-on-the-web`
