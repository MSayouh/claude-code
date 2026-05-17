---
tags: [area/ai, reference, mcp]
---

# MCP Servers (Model Context Protocol)

> MCP extends Claude Code with external tools, data sources, and APIs. It's how Claude connects to the world beyond the filesystem.

---

## What Is MCP?

MCP (Model Context Protocol) is Anthropic's open protocol for connecting AI models to external capabilities:
- **Resources** — Data Claude can read (files, databases, APIs)
- **Tools** — Actions Claude can take (send messages, query DBs, call APIs)
- **Prompts** — Reusable prompt templates

---

## Configuration

### Project-level `.mcp.json`
```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_TOKEN}"
      }
    },
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/dir"]
    }
  }
}
```

### In settings.json
```json
{
  "mcpServers": {
    "my-server": {
      "command": "node",
      "args": ["/path/to/server.js"]
    }
  }
}
```

---

## Available MCP Servers

### Official (Anthropic / MCP org)
| Server | What it provides |
|--------|----------------|
| `@modelcontextprotocol/server-github` | GitHub API — repos, PRs, issues |
| `@modelcontextprotocol/server-filesystem` | Read/write files outside project |
| `@modelcontextprotocol/server-memory` | Persistent key-value memory |
| `@modelcontextprotocol/server-web` | Web fetch and search |
| `@modelcontextprotocol/server-postgres` | PostgreSQL query tool |
| `@modelcontextprotocol/server-sqlite` | SQLite tool |
| `@modelcontextprotocol/server-slack` | Slack messaging |

### In This Repo (msayouh/claude-code)
The GitHub MCP server is pre-configured with access to `msayouh/claude-code`.

---

## Building a Custom MCP Server (TypeScript)

```typescript
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import {
  CallToolRequestSchema,
  ListToolsRequestSchema
} from "@modelcontextprotocol/sdk/types.js";

const server = new Server(
  { name: "my-server", version: "1.0.0" },
  { capabilities: { tools: {} } }
);

server.setRequestHandler(ListToolsRequestSchema, async () => ({
  tools: [
    {
      name: "my_tool",
      description: "Does something useful",
      inputSchema: {
        type: "object",
        properties: {
          input: { type: "string" }
        },
        required: ["input"]
      }
    }
  ]
}));

server.setRequestHandler(CallToolRequestSchema, async (request) => {
  if (request.params.name === "my_tool") {
    const { input } = request.params.arguments as { input: string };
    return {
      content: [{ type: "text", text: `Processed: ${input}` }]
    };
  }
  throw new Error(`Unknown tool: ${request.params.name}`);
});

const transport = new StdioServerTransport();
await server.connect(transport);
```

---

## Managing MCP Servers

```
/mcp                    — List all servers and status
/mcp reconnect          — Reconnect a failed server
```

**Status meanings:**
- ✅ Connected — Working
- ❌ Failed — Check auth/config
- ⚠️ Needs auth — OAuth or token required

---

## Remote MCP Servers (HTTP/SSE)

```json
{
  "mcpServers": {
    "remote": {
      "url": "https://my-mcp-server.example.com/sse",
      "headers": {
        "Authorization": "Bearer ${MY_API_TOKEN}"
      }
    }
  }
}
```

If the server returns 403, run `/mcp` → Auth.

---

## Environment Variable Interpolation

In `.mcp.json`, use `${VAR_NAME}` to reference environment variables:
```json
"env": {
  "API_KEY": "${MY_SECRET_KEY}"
}
```

Note: POSIX shell expansions like `${var%pattern}` are supported too.

---

## MCP in Plugin Context

From `plugin.json`:
```json
{
  "mcpServers": {
    "my-server": { "command": "..." }
  }
}
```

Or via `.mcp.json` at plugin root — auto-loaded when plugin is enabled.
