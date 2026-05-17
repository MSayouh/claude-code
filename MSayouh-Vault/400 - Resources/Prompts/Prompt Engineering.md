---
tags: [resource, prompts, prompt-engineering]
---

# Prompt Engineering

> How to get the best out of Claude and any LLM.

---

## Core Principles

### 1. Be specific about the output you want
```
❌ "Write code for user authentication"
✅ "Write a TypeScript function that validates a JWT token 
    using the jsonwebtoken library. It should return the 
    decoded payload on success or throw an AuthError on failure.
    Include JSDoc."
```

### 2. Give context, not just instructions
```
❌ "Fix this bug"
✅ "This function should return an empty array when the input 
    is null, but it currently throws. Fix only this case — 
    don't change the function's other behavior."
```

### 3. Specify constraints upfront
```
- Language/framework: TypeScript, strict mode
- No new dependencies
- Follow existing patterns in [file]
- Max N lines
```

### 4. Ask for a plan before execution on complex tasks
```
"Before writing code, give me a 3-bullet plan. 
 I'll approve before you start."
```

### 5. One concern per prompt
Break multi-part work into sequential prompts. Compound prompts get compound errors.

---

## Prompt Anatomy

```
[ROLE/CONTEXT]       Who are you, what's the situation?
[TASK]               What exactly do I want?
[CONSTRAINTS]        What must / must not be done?
[OUTPUT FORMAT]      How should the result look?
[EXAMPLES]           (Optional) Show me what good looks like
```

**Example:**
```
You are reviewing code for a security-sensitive financial application.
[CONTEXT]

Review this authentication module for vulnerabilities.
[TASK]

Focus only on auth logic — ignore style issues. 
Flag only issues with severity High or Critical.
[CONSTRAINTS]

Format: one finding per bullet, with: severity, file:line, what's wrong, how to fix.
[OUTPUT FORMAT]
```

---

## Chain of Thought

For complex reasoning, ask Claude to think step by step:

```
"Think through this step by step before giving your final answer."

"Work through the edge cases before committing to an implementation."

"What could go wrong with this approach? List 3 failure modes, then tell me if they're acceptable."
```

---

## Few-Shot Prompting

Show examples of the pattern you want:

```
Convert these function names to snake_case:

getUserById → get_user_by_id
fetchAllProjects → fetch_all_projects
handleApiError → handle_api_error

Now convert these:
parseJsonResponse
validateUserInput
```

---

## Negative Prompting

Tell Claude what NOT to do (often more effective than what to do):

```
"Do not refactor code outside the function I specified."
"Do not add comments — the code should be self-documenting."
"Do not suggest alternative approaches — implement this one."
"Do not add error handling for cases that can't happen."
```

---

## Output Format Control

### Force structured JSON
```
Respond ONLY with valid JSON in this exact schema:
{
  "findings": [
    { "severity": "high|medium|low", "description": "...", "fix": "..." }
  ]
}
No prose before or after the JSON.
```

### Force conciseness
```
Answer in one sentence.
Answer in 3 bullet points max.
Give me the file path and line number only.
```

### Force a specific structure
```
Use this exact format:
## Finding: [name]
**Severity:** [critical/high/medium/low]
**Location:** [file:line]
**Problem:** [one sentence]
**Fix:** [concrete code change]
```

---

## Agentic Prompting (Claude Code specific)

### For long-running tasks
```
This is a multi-step task. After each major step, 
pause and tell me what you did and what's next.
Don't proceed to the next step without confirmation.
```

### For autonomous tasks with /goal
```
/goal All tests pass and the PR has no failing CI checks.
```
Claude works until the condition is met.

### For parallel workstreams
```
Run these three things in parallel using subagents:
1. [task A]
2. [task B]  
3. [task C]
Report when all three complete.
```

---

## Prompting Anti-Patterns

| Anti-pattern | Problem | Fix |
|-------------|---------|-----|
| "Make it better" | Too vague | Specify what dimension to improve |
| Mega-prompts | Claude loses track | Break into sequential steps |
| No constraints | Scope creep | Always add explicit constraints |
| "Try different approaches" | Wastes turns | Pick one approach, commit |
| Asking for opinions on code you'll ignore | Noise | Ask for what you'll act on |

---

## Model Selection Guide

| Task | Best Model | Why |
|------|-----------|-----|
| Complex architecture, deep reasoning | Opus 4.7 | Most capable |
| Daily coding, PR review, default work | Sonnet 4.6 | Best balance (your default) |
| Fast side-queries, simple tasks | Haiku 4.5 | Speed + cost |
| Anything that needs max reasoning | Opus 4.7 + `/fast` | Fast mode for speed |

---

## Prompt Templates to Steal

```bash
# The "Explorer" — understand before acting
"Explore [X]. Report: what it does, how it works, what's surprising.
 Be concise. Then I'll ask you to do something with it."

# The "Surgeon" — precise, minimal changes
"Change only [specific thing]. Touch nothing else. 
 Show me a diff when done."

# The "Critic" — adversarial review
"Try to break [X]. Find edge cases, security issues, failure modes.
 Be adversarial. Then prioritize what to fix first."

# The "Architect" — design before building
"Design [system/feature]. No code yet. 
 Give me: components, interfaces between them, failure modes, 
 one open question I should answer before building."
```
