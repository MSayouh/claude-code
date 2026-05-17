---
tags: [area/ai, reference, claude-code]
---

# Claude Code Mastery

> The definitive reference for using Claude Code at an elite level.

---

## Installation

```bash
# macOS/Linux (recommended)
curl -fsSL https://claude.ai/install.sh | bash

# Homebrew
brew install --cask claude-code

# Windows
irm https://claude.ai/install.ps1 | iex

# WinGet
winget install Anthropic.ClaudeCode
```

---

## Essential Commands

### Navigation
| Command | What it does |
|---------|-------------|
| `/help` | Show all commands |
| `/model` | Switch models |
| `/fast` | Toggle fast mode (Opus, faster output) |
| `/context` | Show context usage |
| `/clear` | Clear conversation |
| `/exit` | Quit session |

### Workflow
| Command | What it does |
|---------|-------------|
| `/bug` | Report a bug |
| `/doctor` | Diagnose configuration issues |
| `/mcp` | Manage MCP servers |
| `/plugin` | Plugin marketplace |
| `/goal` | Set a completion condition |
| `/bg` | Fork session to background |
| `/loop` | Run a command on a recurring interval |

### Git (commit-commands plugin)
| Command | What it does |
|---------|-------------|
| `/commit` | Smart commit with message |
| `/commit-push-pr` | Commit, push, open PR |
| `/clean_gone` | Delete branches merged/gone from remote |

---

## Power Techniques

### Multi-Agent Workflows
```
"Spawn 3 parallel agents to:
 1. Review the security of this code
 2. Check for performance issues
 3. Verify test coverage
Then synthesize findings."
```

### Context Management
- Use `/context all` to see per-skill token costs
- Use `/clear` strategically — start fresh for new problems
- Rewind: `Ctrl+Z` style, from the Rewind menu
- Compaction triggers automatically near context limit

### Iterative Development Pattern
```
1. "Explore [codebase area] and report what you find"
2. "Based on that, implement [feature]"
3. "Now write tests for what you built"
4. "Review your own code for issues"
5. "/commit-push-pr"
```

### Background Agents
```bash
# Fork current session to background
/bg

# Or from terminal
claude agents   # Open agent dashboard
```

### The /goal Pattern
```
/goal The PR is green and all tests pass
```
Claude works autonomously until the condition is met.

---

## Settings Reference

`~/.claude/settings.json` — Global settings
`.claude/settings.json` — Project settings (checked in)

### Key Settings
```json
{
  "model": "claude-sonnet-4-6",
  "permissions": {
    "defaultMode": "auto",
    "allow": ["Bash(git *)", "Bash(npm *)"],
    "ask": ["Bash(rm *)"]
  },
  "env": {
    "ANTHROPIC_MODEL": "claude-sonnet-4-6"
  }
}
```

### Permission Modes
| Mode | Behavior |
|------|---------|
| `auto` | Claude decides what to approve |
| `default` | Ask for each tool use |
| `bypass` | No permission prompts (use carefully) |

---

## Hooks Reference

Hooks are shell commands that run on Claude Code events.

```json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "Bash",
      "hooks": [{
        "type": "command",
        "command": "echo 'Running: $CLAUDE_TOOL_INPUT'"
      }]
    }],
    "PostToolUse": [...],
    "SessionStart": [...],
    "Stop": [...]
  }
}
```

### Hook Environment Variables
| Variable | Value |
|----------|-------|
| `$CLAUDE_TOOL_NAME` | Name of the tool being used |
| `$CLAUDE_TOOL_INPUT` | JSON input to the tool |
| `$CLAUDE_PROJECT_DIR` | Current project directory |

---

## MCP Servers

MCP (Model Context Protocol) extends Claude Code with external tools.

```json
// .mcp.json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_TOKEN}"
      }
    }
  }
}
```

---

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+C` | Cancel current operation |
| `Ctrl+Z` | Undo (in some contexts) |
| `↑/↓` | Navigate history |
| `Shift+Tab` | Cycle permission modes |
| `←←` | Detach session to background |

---

## Debugging & Troubleshooting

```bash
# Diagnose issues
/doctor

# Check MCP server status
/mcp

# See what model is active
/model

# Check context usage
/context
```

**Common issues:**
- `stream idle timeout` — Retry, usually transient
- Permission denied — Check `permissions.allow` in settings
- MCP server failing — Run `/mcp` > Reconnect
