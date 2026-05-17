---
tags: [area/ai, reference, hooks]
---

# Claude Code Hooks System

> Hooks let you run shell commands in response to Claude Code events. They're how you enforce policies, automate tasks, and integrate external systems.

---

## Hook Events

| Event | When it fires | Can block? |
|-------|-------------|-----------|
| `SessionStart` | When a Claude Code session begins | No |
| `PreToolUse` | Before Claude uses any tool | Yes |
| `PostToolUse` | After a tool completes | Yes (with `continueOnBlock`) |
| `Stop` | When Claude stops responding | No |
| `SubagentStart` | When a sub-agent spawns | No |

---

## Hook Configuration

In `.claude/settings.json` or `~/.claude/settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "/path/to/hook.sh"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "*",
        "hooks": [
          {
            "type": "command",
            "command": "echo 'Tool completed'"
          }
        ]
      }
    ],
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "notify-send 'Claude Code session started'"
          }
        ]
      }
    ]
  }
}
```

---

## Hook Matchers

Match specific tools to apply hooks selectively:

```json
"matcher": "Bash"           // Only bash commands
"matcher": "Edit"           // Only file edits
"matcher": "Bash(rm *)"     // Bash commands starting with rm
"matcher": "Skill(name *)"  // Wildcard skill names
"matcher": "*"              // All tools
```

---

## Environment Variables in Hooks

| Variable | Description |
|----------|-------------|
| `$CLAUDE_TOOL_NAME` | Tool being called (e.g., "Bash") |
| `$CLAUDE_TOOL_INPUT` | JSON of tool arguments |
| `$CLAUDE_PROJECT_DIR` | Current project directory |
| `$CLAUDE_SESSION_ID` | Unique session identifier |

---

## Blocking with Hooks

Return exit code 1 + message to stderr to block a tool:

```bash
#!/bin/bash
# security-hook.sh — Block dangerous commands

COMMAND=$(echo "$CLAUDE_TOOL_INPUT" | jq -r '.command // ""')

# Block force push to main
if echo "$COMMAND" | grep -qE "git push.*--force.*(main|master)"; then
  echo "BLOCKED: Force push to main/master is not allowed." >&2
  exit 1
fi

# Block rm -rf without explicit path
if echo "$COMMAND" | grep -qE "rm -rf\s*/\s*$"; then
  echo "BLOCKED: rm -rf / is never allowed." >&2
  exit 1
fi

exit 0
```

---

## The hookify Plugin Pattern

The `hookify` plugin provides a composable hook framework. Key concepts:

```
hookify/
├── core/          — Base hook runner
├── matchers/      — Reusable matchers
├── hooks/         — Individual hook implementations
├── utils/         — Shared utilities
└── commands/      — /hookify commands
```

Pattern: each hook is a small, focused script. The framework composes them.

---

## Practical Hook Examples

### Log every tool use
```bash
#!/bin/bash
echo "$(date -Iseconds) | $CLAUDE_TOOL_NAME | $CLAUDE_TOOL_INPUT" >> ~/.claude/tool-log.jsonl
```

### Notify on session stop
```bash
#!/bin/bash
# PostToolUse or Stop hook
osascript -e 'display notification "Claude finished" with title "Claude Code"'
# Linux: notify-send "Claude Code" "Claude finished"
```

### Block writes to production config
```bash
#!/bin/bash
FILE=$(echo "$CLAUDE_TOOL_INPUT" | jq -r '.file_path // ""')
if echo "$FILE" | grep -q "production\|prod\."; then
  echo "BLOCKED: Do not edit production config files directly." >&2
  exit 1
fi
```

### Auto-run tests after file edits
```bash
#!/bin/bash
FILE=$(echo "$CLAUDE_TOOL_INPUT" | jq -r '.file_path // ""')
if echo "$FILE" | grep -qE "\.(ts|js|py)$"; then
  npm test --passWithNoTests 2>/dev/null || true
fi
```

---

## Hook + continueOnBlock

When you want the hook rejection to feed back to Claude (so Claude can fix the issue):

```json
{
  "type": "command",
  "command": "./validate-output.sh",
  "continueOnBlock": true
}
```

Claude receives the block message and tries again — automated self-correction loop.

---

## Exec Form (no shell)

For hooks that shouldn't need shell quoting:

```json
{
  "type": "command",
  "command": "/path/to/hook",
  "args": ["--flag", "value"]
}
```

Direct spawn, no shell interpolation risks.

---

## terminalSequence

Hooks can emit terminal sequences for desktop notifications:

```json
{
  "terminalSequence": "\033]9;Claude Code task complete\007"
}
```
