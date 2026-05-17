---
tags: [resource, prompts, claude-code]
---

# Power Prompts for Claude Code

> Battle-tested prompts that get results. Copy, adapt, use.

---

## Exploration & Understanding

### Understand a codebase quickly
```
Explore this codebase and give me:
1. The architecture in one paragraph
2. The main entry points
3. The data flow for [specific feature]
4. Any parts that look fragile or confusing
Be concise — I want the 80% picture in 20% of the time.
```

### Find where something lives
```
Find where [concept/function/behavior] is implemented. 
Give me file paths and line numbers, nothing else.
```

### Explain a complex piece of code
```
Explain [file/function] to me. Assume I'm a senior dev 
who hasn't seen this codebase. Focus on the "why" —
the design decisions — not just what it does.
```

---

## Building & Implementing

### Feature implementation
```
Implement [feature]. 

Requirements:
- [requirement 1]
- [requirement 2]

Constraints:
- TypeScript, strict mode
- No new dependencies unless absolutely necessary
- Follow the patterns already in this codebase
- Include error handling for [edge cases]

Before coding: tell me your plan in 3 bullet points.
After coding: tell me what you'd test first.
```

### Bug fix
```
This is broken: [describe the bug]
Expected: [what should happen]
Actual: [what happens]

Find the root cause, fix it, and explain in one sentence why it was broken.
Don't refactor surrounding code — just fix this.
```

### Refactor
```
Refactor [file/function] to be more readable/maintainable.

Hard constraints:
- Same behavior (don't change what it does)
- Same public API (don't rename exported functions)
- Don't add new dependencies

Show me the before/after diff and explain the key improvement.
```

---

## Code Review & Security

### Security review
```
Review this code for security issues. Focus on:
1. Input validation and injection risks
2. Authentication/authorization gaps
3. Secret or credential exposure
4. OWASP Top 10

For each finding: severity (critical/high/medium/low), 
what's wrong, how to fix it. Skip low-confidence guesses.
```

### Self-review before PR
```
You just wrote the code in this PR. Now review it 
as if you're a senior engineer who didn't write it.
Be harsh. Find:
- Bugs and edge cases
- Security issues
- Performance problems
- Readability issues

Then fix everything you find.
```

### Dependency audit
```
Check the dependencies in package.json / requirements.txt.
Flag any that:
- Have known CVEs
- Are unused
- Could be replaced with a lighter alternative
- Are very old or unmaintained
```

---

## Git & GitHub Workflows

### Smart commit message
```
Generate a conventional commit message for these changes.
Format: type(scope): description
Types: feat/fix/refactor/docs/test/chore/perf/ci
Be specific — "add user authentication" not "update auth"
```

### PR description
```
Write a PR description for these changes. Include:
- What changed (1 sentence)
- Why it was needed (2-3 sentences)  
- How to test it (checklist)
- Any gotchas or follow-up needed

Be a good citizen — write for the reviewer, not yourself.
```

---

## Plugin & Agent Development

### Scaffold a new plugin
```
I want to build a Claude Code plugin called [name] that [does X].

Design:
1. What commands should it have?
2. What agents (if any)?
3. What hooks (if any)?
4. What skills (if any)?

Then scaffold the full plugin structure with real, useful content.
```

### Build a custom hook
```
Create a PreToolUse hook that [does X].

It should:
- Match tool: [Bash/Edit/specific tool]
- Check: [condition]
- Block with message: [message] if condition fails
- Allow otherwise

Write it as a shell script. Make it robust.
```

### Debug an agent loop
```
This agent is [stuck/looping/not using tools correctly].

Transcript:
[paste transcript]

Diagnose what's wrong and fix the agent's system prompt 
or tool definitions to correct the behavior.
```

---

## Multi-Agent Patterns

### Parallel investigation
```
Spawn 3 parallel agents to investigate [problem] from different angles:
1. Agent 1: Look at [aspect 1]
2. Agent 2: Look at [aspect 2]  
3. Agent 3: Look at [aspect 3]

Each should report: findings, confidence level (1-10), recommended action.
Then synthesize into a final recommendation.
```

### Autonomous task completion
```
/goal [specific, measurable completion condition]
```

---

## Meta Prompts

### When Claude goes off-track
```
Stop. You're overcomplicating this. 
The task is: [restate simply]
Do only that. Nothing else.
```

### When you need a plan first
```
Before writing any code, give me a 5-bullet plan.
I'll approve or redirect before you start.
```

### When something breaks
```
Something broke. Don't fix it yet.
1. Reproduce the issue
2. Diagnose the root cause
3. Explain what's wrong
Then wait for me to confirm before fixing.
```

### Reset and focus
```
Clear your context on this problem. Fresh eyes.
The real question is: [reframe the question]
Answer that, directly.
```
