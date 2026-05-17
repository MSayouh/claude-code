---
tags: [resource, snippets, python]
---

# Python Snippets

> Copy-paste ready. Tested patterns.

---

## Environment & Config

### Load env with validation
```python
import os
from dotenv import load_dotenv

load_dotenv()

def require_env(name: str) -> str:
    value = os.environ.get(name)
    if not value:
        raise EnvironmentError(f"Required env var '{name}' is not set")
    return value

# Fail fast at startup
API_KEY = require_env("ANTHROPIC_API_KEY")
GITHUB_TOKEN = require_env("GITHUB_TOKEN")
MODEL = os.getenv("MODEL", "claude-sonnet-4-6")
```

---

## Async HTTP

### aiohttp session wrapper
```python
import aiohttp
import asyncio
from typing import Any

async def fetch_json(url: str, headers: dict[str, str] | None = None) -> Any:
    async with aiohttp.ClientSession() as session:
        async with session.get(url, headers=headers) as response:
            response.raise_for_status()
            return await response.json()

async def post_json(url: str, data: dict, headers: dict | None = None) -> Any:
    async with aiohttp.ClientSession() as session:
        async with session.post(url, json=data, headers=headers) as response:
            response.raise_for_status()
            return await response.json()
```

### Run parallel requests
```python
async def fetch_all(urls: list[str], token: str) -> list[Any]:
    headers = {"Authorization": f"Bearer {token}"}
    tasks = [fetch_json(url, headers) for url in urls]
    return await asyncio.gather(*tasks)

# Usage
results = asyncio.run(fetch_all(urls, token))
```

---

## Retry with Backoff

```python
import asyncio
import time
from functools import wraps
from typing import Callable, TypeVar

T = TypeVar("T")

def retry(max_attempts: int = 4, base_delay: float = 2.0):
    def decorator(fn: Callable[..., T]) -> Callable[..., T]:
        @wraps(fn)
        async def wrapper(*args, **kwargs) -> T:
            for attempt in range(1, max_attempts + 1):
                try:
                    return await fn(*args, **kwargs)
                except Exception as e:
                    if attempt == max_attempts:
                        raise
                    delay = base_delay * (2 ** (attempt - 1))
                    print(f"Attempt {attempt} failed: {e}. Retrying in {delay}s...")
                    await asyncio.sleep(delay)
            raise RuntimeError("unreachable")
        return wrapper
    return decorator

@retry(max_attempts=4, base_delay=2.0)
async def unstable_api_call() -> dict:
    ...
```

---

## File Utilities

### Read / write JSON safely
```python
import json
from pathlib import Path
from typing import Any

def read_json(path: str | Path) -> Any | None:
    try:
        return json.loads(Path(path).read_text())
    except (FileNotFoundError, json.JSONDecodeError):
        return None

def write_json(path: str | Path, data: Any, indent: int = 2) -> None:
    p = Path(path)
    p.parent.mkdir(parents=True, exist_ok=True)
    p.write_text(json.dumps(data, indent=indent))
```

### Walk directory
```python
from pathlib import Path

def walk_files(root: str | Path, pattern: str = "*") -> list[Path]:
    return list(Path(root).rglob(pattern))

# Usage
ts_files = walk_files("./src", "*.ts")
```

---

## CLI Scripts

### Argument parsing
```python
import argparse

def parse_args():
    parser = argparse.ArgumentParser(description="My CLI tool")
    parser.add_argument("--owner", required=True, help="GitHub owner")
    parser.add_argument("--repo", required=True, help="GitHub repo")
    parser.add_argument("--dry-run", action="store_true", help="Don't make changes")
    parser.add_argument("--limit", type=int, default=100)
    return parser.parse_args()

args = parse_args()
print(f"Owner: {args.owner}, dry_run: {args.dry_run}")
```

### Shell command execution
```python
import subprocess

def run(command: list[str], check: bool = True) -> subprocess.CompletedProcess:
    return subprocess.run(
        command,
        capture_output=True,
        text=True,
        check=check  # Raises CalledProcessError on non-zero exit
    )

# Usage
result = run(["git", "log", "--oneline", "-10"])
print(result.stdout)

current_branch = run(["git", "rev-parse", "--abbrev-ref", "HEAD"]).stdout.strip()
```

---

## GitHub API (matching repo scripts pattern)

```python
import os
import aiohttp
from typing import Any

GITHUB_TOKEN = os.environ["GITHUB_TOKEN"]
BASE_URL = "https://api.github.com"

async def github_get(path: str) -> Any:
    url = f"{BASE_URL}{path}"
    headers = {
        "Authorization": f"Bearer {GITHUB_TOKEN}",
        "Accept": "application/vnd.github+json",
        "X-GitHub-Api-Version": "2022-11-28"
    }
    async with aiohttp.ClientSession() as session:
        async with session.get(url, headers=headers) as resp:
            resp.raise_for_status()
            return await resp.json()

async def github_post(path: str, data: dict) -> Any:
    url = f"{BASE_URL}{path}"
    headers = {
        "Authorization": f"Bearer {GITHUB_TOKEN}",
        "Accept": "application/vnd.github+json",
        "X-GitHub-Api-Version": "2022-11-28"
    }
    async with aiohttp.ClientSession() as session:
        async with session.post(url, json=data, headers=headers) as resp:
            resp.raise_for_status()
            return await resp.json()

# Usage
issues = await github_get("/repos/msayouh/claude-code/issues")
```

---

## Claude API (Anthropic)

```python
import anthropic

client = anthropic.Anthropic()

def ask_claude(prompt: str, system: str = "") -> str:
    kwargs = {
        "model": "claude-sonnet-4-6",
        "max_tokens": 4096,
        "messages": [{"role": "user", "content": prompt}]
    }
    if system:
        kwargs["system"] = system

    message = client.messages.create(**kwargs)
    return message.content[0].text

# Usage
answer = ask_claude("What is the capital of France?")
```

---

## Dataclasses & Validation

```python
from dataclasses import dataclass, field
from datetime import datetime

@dataclass
class Issue:
    id: int
    title: str
    state: str
    created_at: datetime
    labels: list[str] = field(default_factory=list)
    assignee: str | None = None

    @classmethod
    def from_dict(cls, data: dict) -> "Issue":
        return cls(
            id=data["number"],
            title=data["title"],
            state=data["state"],
            created_at=datetime.fromisoformat(data["created_at"].replace("Z", "+00:00")),
            labels=[l["name"] for l in data.get("labels", [])],
            assignee=data.get("assignee", {}).get("login") if data.get("assignee") else None
        )
```
