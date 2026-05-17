---
tags: [area/ai, reference, plugins]
---

# Claude Code Plugin Development

> Complete reference for building, testing, and shipping Claude Code plugins.

---

## Plugin Anatomy

```
my-plugin/
├── plugin.json          — Manifest (required)
├── README.md            — Documentation
├── commands/            — Slash commands
│   └── my-command.md
├── agents/              — Specialized agents
│   └── my-agent.md
├── skills/              — Knowledge injections
│   └── SKILL.md         — Root skill (auto-detected)
├── hooks/               — Event hooks
│   └── pre-tool.sh
└── .mcp.json            — MCP servers (optional)
```

---

## plugin.json Manifest

```json
{
  "name": "my-plugin",
  "version": "1.0.0",
  "description": "What this plugin does",
  "author": "MSayouh",
  "commands": ["commands/"],
  "agents": ["agents/"],
  "skills": ["skills/"],
  "hooks": "hooks/",
  "dependencies": []
}
```

---

## Building a Slash Command

Create `commands/my-command.md`:

```markdown
---
name: my-command
description: What the command does
---

You are helping the user with [task].

Given the context: $ARGUMENTS

Do the following:
1. Step one
2. Step two
3. Return the result
```

Usage: `/my-command [arguments]`

---

## Building an Agent

Create `agents/my-agent.md`:

```markdown
---
name: my-agent
description: Specialized agent for [purpose]
model: claude-sonnet-4-6
---

You are a specialized agent focused on [purpose].

Your capabilities:
- [capability 1]
- [capability 2]

Your constraints:
- Always [constraint]
- Never [constraint]

When given a task, you will:
1. Analyze the input
2. Execute your specialized function
3. Return structured results
```

---

## Multi-Agent Pattern (from code-review plugin)

The `code-review` plugin uses 5 parallel Sonnet agents with confidence-based scoring to filter false positives. This is the pattern for high-quality automated review:

```
Orchestrator Agent
  ├── Agent 1: CLAUDE.md compliance check
  ├── Agent 2: Bug detection
  ├── Agent 3: Historical context analysis
  ├── Agent 4: PR history review
  └── Agent 5: Code comments quality
       ↓
  Synthesizer: Merges results, applies confidence scoring
```

Key insight: **confidence-based filtering** — each agent rates confidence 1–10, and low-confidence findings are suppressed to avoid noise.

---

## Building Hooks

### PreToolUse — Run before a tool executes
```json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "Bash",
      "hooks": [{
        "type": "command",
        "command": "/path/to/hook.sh",
        "args": []
      }]
    }]
  }
}
```

### Hook can BLOCK tool use
Return exit code 1 with a message to block:
```bash
#!/bin/bash
TOOL_INPUT="$CLAUDE_TOOL_INPUT"
if echo "$TOOL_INPUT" | grep -q "rm -rf"; then
  echo "Blocked: rm -rf is not allowed" >&2
  exit 1
fi
```

### PostToolUse — Run after a tool executes
Use `continueOnBlock: true` to feed rejection reason back to Claude:
```json
{
  "type": "command",
  "command": "./validate.sh",
  "continueOnBlock": true
}
```

---

## Building Skills

A skill is a knowledge injection — a system prompt addition that gives Claude specialized knowledge for a session.

Single-file skill (root SKILL.md in plugin dir):
```markdown
# My Skill

When working on [domain], you should:

## Patterns
- Always do X before Y
- Use Z pattern when you see W

## Common Mistakes to Avoid
- Don't do A because B
```

---

## Testing Your Plugin

```bash
# Install plugin locally
claude plugin install ./my-plugin

# Verify it's loaded
/plugin
/doctor

# Test a command
/my-command test argument

# Check skill is active
/context
```

Use `agent-sdk-verifier-py` or `agent-sdk-verifier-ts` to validate against best practices.

---

## Publishing to Marketplace

1. Push plugin to GitHub: `github.com/MSayouh/my-claude-plugin`
2. Install from GitHub: `claude plugin install github:MSayouh/my-claude-plugin`
3. Submit to marketplace (when ready)

---

## Plugin Dev Toolkit

Use the `plugin-dev` plugin to bootstrap:
```
/new-plugin my-plugin-name
```

This generates the full scaffold.

---

## Patterns from the Repo

| Pattern | Where to study | What to learn |
|---------|---------------|---------------|
| Hook chaining | `hookify/` | Composable hook system |
| Multi-agent review | `code-review/` | Parallel agents + synthesis |
| Style control | `learning-output-style/` | Output style hooks |
| Security guardrails | `security-guidance/` | PreToolUse blocking |
| Git automation | `commit-commands/` | Simple command pattern |
