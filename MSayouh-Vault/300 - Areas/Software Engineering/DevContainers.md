---
tags: [area/engineering, reference, devcontainers]
---

# Dev Containers

> Reproducible, isolated dev environments. Your project has `.devcontainer/` — this is how you use them.

---

## What Is a Dev Container?

A Dev Container is a Docker-based development environment defined in code. Everyone on the team (or every Claude Code session) gets the exact same environment — same Node version, same tools, same extensions.

Your repo has `.devcontainer/` configured — Claude Code cloud sessions use this automatically.

---

## `.devcontainer/devcontainer.json` Structure

```json
{
  "name": "MSayouh Dev",
  "image": "mcr.microsoft.com/devcontainers/typescript-node:22",

  // Or build from Dockerfile:
  // "build": { "dockerfile": "Dockerfile" },

  "features": {
    "ghcr.io/devcontainers/features/git:1": {},
    "ghcr.io/devcontainers/features/github-cli:1": {},
    "ghcr.io/devcontainers/features/node:1": { "version": "22" }
  },

  "customizations": {
    "vscode": {
      "extensions": [
        "ms-vscode.vscode-typescript-next",
        "esbenp.prettier-vscode",
        "dbaeumer.vscode-eslint",
        "eamodio.gitlens"
      ],
      "settings": {
        "editor.formatOnSave": true,
        "editor.defaultFormatter": "esbenp.prettier-vscode"
      }
    }
  },

  "postCreateCommand": "npm install",
  "postStartCommand": "",

  "forwardPorts": [3000, 5432],

  "remoteEnv": {
    "NODE_ENV": "development"
  }
}
```

---

## Running Claude Code in a Dev Container (Windows)

Your repo has `Script/run_devcontainer_claude_code.ps1` for this.

```powershell
# From the project directory
.\Script\run_devcontainer_claude_code.ps1
```

This launches Claude Code inside the dev container with full filesystem access to the project.

---

## Manual Dev Container Usage

```bash
# With VS Code: Ctrl+Shift+P → "Dev Containers: Open Folder in Container"

# With CLI:
devcontainer up --workspace-folder .
devcontainer exec --workspace-folder . bash
```

---

## Dockerfile for Dev Container

```dockerfile
FROM mcr.microsoft.com/devcontainers/typescript-node:22

# Install additional tools
RUN apt-get update && apt-get install -y \
    jq \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Install global npm packages
RUN npm install -g tsx ts-node

# Set working directory
WORKDIR /workspace
```

---

## Why Use Dev Containers

| Without Dev Containers | With Dev Containers |
|-----------------------|-------------------|
| "Works on my machine" | Same environment everywhere |
| Manual setup docs | `devcontainer.json` is the docs |
| Version conflicts | Pinned versions per project |
| Polluted global env | Isolated per project |
| Onboarding takes hours | Clone → Open in Container |

---

## Claude Code + Dev Containers on the Web

When running Claude Code on the web (code.claude.com), sessions run in an ephemeral container:
- Fresh clone each session
- Container reclaimed after inactivity
- Commit and push before session ends — local changes don't persist
- Your `.devcontainer/` config is used for setup
