---
tags: [area/engineering, reference, python]
---

# Python

> Secondary language for agents, automation, and data scripts.

---

## Setup

```bash
# Create virtual environment
python -m venv .venv
source .venv/bin/activate      # macOS/Linux
.venv\Scripts\activate         # Windows

# Install dependencies
pip install -r requirements.txt

# Or with uv (faster, recommended)
pip install uv
uv venv
uv pip install anthropic pydantic python-dotenv
```

---

## Project Structure

```
my-project/
├── src/
│   ├── __init__.py
│   ├── main.py
│   └── utils.py
├── tests/
│   └── test_main.py
├── .env
├── .env.example
├── requirements.txt
├── pyproject.toml
└── README.md
```

---

## Type Hints (use always)

```python
from typing import Optional, Union, Literal, TypedDict
from collections.abc import Callable, Generator

def greet(name: str, times: int = 1) -> str:
    return f"Hello, {name}! " * times

def process(value: str | None) -> str:  # Python 3.10+ union syntax
    if value is None:
        return ""
    return value.strip()

# TypedDict for structured dicts
class Config(TypedDict):
    api_key: str
    model: str
    max_tokens: int

# Generic functions
from typing import TypeVar
T = TypeVar("T")

def first(items: list[T]) -> T | None:
    return items[0] if items else None
```

---

## Pydantic Models (validation + serialization)

```python
from pydantic import BaseModel, Field, EmailStr, field_validator
from datetime import datetime

class User(BaseModel):
    id: str
    email: EmailStr
    role: Literal["user", "admin"] = "user"
    created_at: datetime = Field(default_factory=datetime.utcnow)

    @field_validator("id")
    @classmethod
    def id_must_be_uuid(cls, v: str) -> str:
        import uuid
        uuid.UUID(v)  # Raises ValueError if invalid
        return v

# Usage
user = User(id="...", email="msayouh@example.com")
user_dict = user.model_dump()
user_json = user.model_dump_json()
user2 = User.model_validate(raw_dict)  # From dict
```

---

## Error Handling

```python
# Custom exceptions
class AppError(Exception):
    def __init__(self, message: str, code: str):
        super().__init__(message)
        self.code = code

class NotFoundError(AppError):
    pass

class ValidationError(AppError):
    pass

# Context managers for cleanup
from contextlib import contextmanager

@contextmanager
def managed_resource():
    resource = acquire_resource()
    try:
        yield resource
    finally:
        resource.cleanup()

# Use result pattern for expected failures
from dataclasses import dataclass
from typing import Generic

@dataclass
class Ok(Generic[T]):
    value: T

@dataclass
class Err:
    message: str

Result = Ok[T] | Err
```

---

## Async Python

```python
import asyncio
import aiohttp

async def fetch_url(session: aiohttp.ClientSession, url: str) -> str:
    async with session.get(url) as response:
        return await response.text()

async def fetch_all(urls: list[str]) -> list[str]:
    async with aiohttp.ClientSession() as session:
        tasks = [fetch_url(session, url) for url in urls]
        return await asyncio.gather(*tasks)

# Run
results = asyncio.run(fetch_all(["https://...", "https://..."]))
```

---

## Environment Variables

```python
import os
from dotenv import load_dotenv

load_dotenv()  # Loads .env file

API_KEY = os.environ["ANTHROPIC_API_KEY"]  # Raises if missing — good!
DEBUG = os.getenv("DEBUG", "false").lower() == "true"  # With default
```

---

## Subprocess (safe patterns)

```python
import subprocess

# ✅ Safe — list of args, no shell
result = subprocess.run(
    ["git", "log", "--oneline", "-10"],
    capture_output=True,
    text=True,
    check=True  # Raises CalledProcessError if non-zero exit
)
print(result.stdout)

# ✅ Safe with input
result = subprocess.run(
    ["cat"],
    input="hello world",
    capture_output=True,
    text=True
)

# ❌ Avoid shell=True with user input (injection risk)
# subprocess.run(f"git log {user_input}", shell=True)  # Never do this
```

---

## Python in Claude Code Context

```python
#!/usr/bin/env python3
"""Script for Claude Code automation."""

import sys
import os
import json
from pathlib import Path

def main() -> int:
    """Return 0 for success, 1 for failure (hook convention)."""
    # Read Claude Code hook environment
    tool_name = os.environ.get("CLAUDE_TOOL_NAME", "")
    tool_input_raw = os.environ.get("CLAUDE_TOOL_INPUT", "{}")

    try:
        tool_input = json.loads(tool_input_raw)
    except json.JSONDecodeError:
        print("Invalid tool input JSON", file=sys.stderr)
        return 1

    # Your logic here
    print(f"Tool: {tool_name}, Input: {tool_input}")
    return 0

if __name__ == "__main__":
    sys.exit(main())
```
