---
tags: [area/ai, reference, agents, sdk]
---

# Claude Agent SDK

> Build, deploy, and orchestrate custom AI agents using the Anthropic Agent SDK.

---

## What Is the Agent SDK?

The Agent SDK lets you build autonomous agents that use Claude as their reasoning engine, with:
- **Tool use** — agents can call functions, APIs, and run code
- **Multi-agent orchestration** — agents can spawn sub-agents
- **Memory** — agents can read/write persistent state
- **Streaming** — real-time output as the agent works

---

## Quick Start

Use `/new-sdk-app` (via `agent-sdk-dev` plugin) to scaffold:

```bash
# In your project directory
/new-sdk-app
```

Choose: TypeScript or Python, then follow the interactive setup.

---

## TypeScript Agent Pattern

```typescript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

async function runAgent(userMessage: string) {
  const tools: Anthropic.Tool[] = [
    {
      name: "read_file",
      description: "Read the contents of a file",
      input_schema: {
        type: "object" as const,
        properties: {
          path: { type: "string", description: "File path to read" }
        },
        required: ["path"]
      }
    }
  ];

  const messages: Anthropic.MessageParam[] = [
    { role: "user", content: userMessage }
  ];

  while (true) {
    const response = await client.messages.create({
      model: "claude-sonnet-4-6",
      max_tokens: 8096,
      tools,
      messages
    });

    messages.push({ role: "assistant", content: response.content });

    if (response.stop_reason === "end_turn") break;

    if (response.stop_reason === "tool_use") {
      const toolResults: Anthropic.MessageParam = {
        role: "user",
        content: response.content
          .filter(block => block.type === "tool_use")
          .map(block => {
            if (block.type !== "tool_use") return null;
            const result = executeTool(block.name, block.input);
            return {
              type: "tool_result" as const,
              tool_use_id: block.id,
              content: result
            };
          })
          .filter(Boolean) as Anthropic.ToolResultBlockParam[]
      };
      messages.push(toolResults);
    }
  }

  return messages;
}

function executeTool(name: string, input: Record<string, unknown>): string {
  switch (name) {
    case "read_file":
      return require("fs").readFileSync(input.path as string, "utf-8");
    default:
      return `Unknown tool: ${name}`;
  }
}
```

---

## Python Agent Pattern

```python
import anthropic

client = anthropic.Anthropic()

def run_agent(user_message: str) -> list:
    tools = [
        {
            "name": "execute_bash",
            "description": "Run a bash command",
            "input_schema": {
                "type": "object",
                "properties": {
                    "command": {"type": "string", "description": "Command to run"}
                },
                "required": ["command"]
            }
        }
    ]

    messages = [{"role": "user", "content": user_message}]

    while True:
        response = client.messages.create(
            model="claude-sonnet-4-6",
            max_tokens=8096,
            tools=tools,
            messages=messages
        )

        messages.append({"role": "assistant", "content": response.content})

        if response.stop_reason == "end_turn":
            break

        if response.stop_reason == "tool_use":
            tool_results = []
            for block in response.content:
                if block.type == "tool_use":
                    result = execute_tool(block.name, block.input)
                    tool_results.append({
                        "type": "tool_result",
                        "tool_use_id": block.id,
                        "content": result
                    })
            messages.append({"role": "user", "content": tool_results})

    return messages

def execute_tool(name: str, input: dict) -> str:
    import subprocess
    if name == "execute_bash":
        result = subprocess.run(
            input["command"], shell=True, capture_output=True, text=True
        )
        return result.stdout or result.stderr
    return f"Unknown tool: {name}"
```

---

## Multi-Agent Orchestration

```typescript
// Orchestrator spawns sub-agents for parallel work
async function orchestrate(task: string) {
  const [securityReview, perfReview, testCoverage] = await Promise.all([
    runAgent(`Security review: ${task}`),
    runAgent(`Performance review: ${task}`),
    runAgent(`Test coverage review: ${task}`)
  ]);

  // Synthesize with a final agent
  return await runAgent(
    `Synthesize these reviews:\n${JSON.stringify({securityReview, perfReview, testCoverage})}`
  );
}
```

---

## Agent Verification

Use the verifier from `agent-sdk-dev` plugin:
- `agent-sdk-verifier-py` — validates Python agents
- `agent-sdk-verifier-ts` — validates TypeScript agents

What they check:
- Tool definitions are complete and accurate
- Error handling is correct
- The agentic loop terminates properly
- Tool results are properly formatted

---

## Best Practices

1. **Always include a stopping condition** — agents that loop forever are bugs
2. **Handle tool errors gracefully** — return error string, don't throw
3. **Keep tools focused** — one tool per concern
4. **Use structured output** — ask Claude to return JSON when you need it parsed
5. **Log everything in dev** — transcript is your debug log
6. **Set appropriate max_tokens** — complex tasks need 8k+
7. **Use streaming for UX** — `client.messages.stream()` for real-time output

---

## Prompt Caching (cost optimization)

For agents with large system prompts, use prompt caching:

```typescript
const response = await client.messages.create({
  model: "claude-sonnet-4-6",
  system: [
    {
      type: "text",
      text: largeSystemPrompt,
      cache_control: { type: "ephemeral" }  // Cache this
    }
  ],
  messages,
  tools,
  max_tokens: 8096,
  betas: ["prompt-caching-2024-07-31"]
});
```

Reduces cost by ~90% for the cached portion on subsequent calls.
