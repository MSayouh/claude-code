---
tags: [project, status/active, area/ai]
created: 2026-05-17
area: AI & Claude Development
status: active
---

# Project: Claude Code Plugin System Exploration

**Goal:** Map, document, and master every Claude Code plugin in the msayouh/claude-code repository, identifying patterns to build production-grade plugins.

**Why this matters:** Plugins are how you extend Claude Code for your exact workflow. Understanding the patterns lets you build automation nobody else has.

**Deadline:** 2026-06-01

---

## Plugin Inventory (msayouh/claude-code)

| Plugin | Type | Description | Studied? |
|--------|------|-------------|---------|
| `agent-sdk-dev` | Commands + Agents | New Agent SDK projects | [ ] |
| `claude-opus-4-5-migration` | Skill | Model string migration | [ ] |
| `code-review` | Commands + Agents | 5-agent parallel PR review | [ ] |
| `commit-commands` | Commands | `/commit`, `/commit-push-pr`, `/clean_gone` | [x] |
| `explanatory-output-style` | Hooks | Output style control | [ ] |
| `feature-dev` | Commands + Agents | Feature development workflow | [ ] |
| `frontend-design` | Skills | Frontend design guidance | [ ] |
| `hookify` | Full system | Hook automation framework | [ ] |
| `learning-output-style` | Hooks | Learning-focused output | [ ] |
| `plugin-dev` | Commands + Agents | Plugin development kit | [ ] |
| `pr-review-toolkit` | Commands + Agents | PR review automation | [ ] |
| `ralph-wiggum` | Hooks + Commands | (Personality plugin) | [ ] |
| `security-guidance` | Hooks | Security guardrails | [ ] |

---

## Key Patterns Found

### Commands
- Stored in `commands/` as `.md` files
- Use slash command syntax in Obsidian-style YAML frontmatter
- Can call agents

### Agents
- Stored in `agents/` directory
- Specialized Claude instances with specific system prompts
- Can be chained (see `code-review` — 5 parallel agents)

### Hooks
- Stored in `hooks/` directory
- React to Claude Code events (PreToolUse, PostToolUse, etc.)
- `hookify` plugin provides a full framework for building them

### Skills
- Single-purpose knowledge injections
- Can be activated per-session

---

## Next Actions

- [ ] Deep-dive `hookify` — understand the full hook framework
- [ ] Study `code-review` multi-agent pattern
- [ ] Build a simple custom command using `plugin-dev`
- [ ] Document agent chaining pattern

---

## Resources

- [[../300 - Areas/AI & Claude Development/Plugin Development|Plugin Development Guide]]
- [[../300 - Areas/AI & Claude Development/Hooks System|Hooks System]]
- [[../300 - Areas/AI & Claude Development/Agent SDK|Agent SDK Reference]]
