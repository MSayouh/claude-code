---
tags: [moc, area/ai]
---

# AI & Claude Development — Map of Content

> Your primary domain. Everything Claude Code, agents, plugins, hooks, and AI-assisted development.

---

## Core Knowledge

- [[Claude Code Mastery|Claude Code Mastery]] — The full picture
- [[Plugin Development|Plugin Development]] — Building plugins
- [[Agent SDK|Agent SDK]] — Building custom agents
- [[Hooks System|Hooks System]] — Automating with hooks
- [[MCP Servers|MCP Servers]] — Model Context Protocol

---

## Plugin Reference (msayouh/claude-code)

| Plugin | Type | What it does |
|--------|------|-------------|
| `agent-sdk-dev` | Commands + Agents | Bootstrap new Agent SDK projects |
| `code-review` | Commands + Agents | 5-parallel-agent PR review with scoring |
| `commit-commands` | Commands | `/commit`, `/commit-push-pr`, `/clean_gone` |
| `feature-dev` | Commands + Agents | Feature development workflow |
| `hookify` | Full system | Hook automation framework |
| `plugin-dev` | Commands + Agents | Build new plugins |
| `pr-review-toolkit` | Commands + Agents | PR review automation |
| `security-guidance` | Hooks | Security guardrails on tool use |
| `frontend-design` | Skills | Frontend design guidance |
| `learning-output-style` | Hooks | Structured learning output |
| `explanatory-output-style` | Hooks | Verbose explanatory output |
| `claude-opus-4-5-migration` | Skill | Migrate model strings |
| `ralph-wiggum` | Hooks + Commands | Personality plugin |

---

## Active Projects

- [[../../200 - Projects/Active/Plugin System Exploration|Plugin System Exploration]]
- [[../../200 - Projects/Active/Agent SDK Mastery|Agent SDK Mastery]]

---

## Prompts & Power Moves

- [[../../400 - Resources/Prompts/Claude Code Prompts|Claude Code Prompts]] — Prompts that work
- [[../../400 - Resources/Prompts/Prompt Engineering|Prompt Engineering]] — How to prompt well

---

## Key Concepts

### The Claude Code Hierarchy
```
Claude Code (CLI)
  └── Sessions
       └── Agents (subagents)
            └── Tools (Bash, Read, Edit, Write, ...)
                 └── Hooks (PreToolUse, PostToolUse, ...)
```

### Plugin System
```
Plugin
  ├── commands/     — Slash commands
  ├── agents/       — Specialized agent definitions
  ├── hooks/        — Event-driven automation
  ├── skills/       — Knowledge injections (SKILL.md)
  └── plugin.json   — Manifest
```

### Hook Event Order
```
SessionStart
  → PreToolUse
    → [Tool executes]
  → PostToolUse
Stop
```

---

## Claude Code Models (2026)

| Model | ID | Best For |
|-------|-----|---------|
| Opus 4.7 | `claude-opus-4-7` | Complex reasoning, architecture |
| Sonnet 4.6 | `claude-sonnet-4-6` | Default, balanced (your current model) |
| Haiku 4.5 | `claude-haiku-4-5-20251001` | Fast tasks, sidequeries |

**Fast mode:** Uses Opus with faster output. Toggle with `/fast`.

---

## Learning Path

```
Level 1: Use Claude Code fluently
  ✅ Basic prompting
  ✅ File editing workflow
  ✅ Git workflow

Level 2: Customize Claude Code
  [ ] Install and configure plugins
  [ ] Write custom hooks
  [ ] Build slash commands

Level 3: Build with Claude Code
  [ ] Ship a production plugin
  [ ] Build and deploy an agent
  [ ] Contribute upstream

Level 4: Architect AI systems
  [ ] Multi-agent pipelines
  [ ] Custom MCP servers
  [ ] Production agent deployments
```
