# Integration Guide

This page covers ways to keep generated configuration docs current outside a manual CLI run.

## pre-commit Hook

Use the published hook from this repository:

```yaml
repos:
  - repo: https://github.com/jag-k/pydantic-settings-export
    rev: v1.0.0
    hooks:
      - id: pydantic-settings-export
        files: ^app/settings\.py$
        additional_dependencies:
          - pydantic-settings-export[email,regions,toml]
```

When settings imports depend on your project environment, configure venv discovery:

```toml
[tool.pydantic_settings_export]
venv = "auto"
```

`"auto"` checks `./venv`, `./.venv`, uv, then Poetry.

### Local Hook for This Repository

This repository uses `prek.toml` and runs the exporter through uv:

```toml
[[repos]]
repo = "local"
hooks = [
    {
        id = "pydantic-settings-export",
        name = "pydantic-settings-export",
        entry = "uv",
        args = [
            "run",
            "pydantic-settings-export"
        ],
        language = "unsupported",
        files = '\.py$',
        pass_filenames = false,
        verbose = true
    }
]
```

## GitHub Actions

Fail CI if generated files are stale:

```yaml
name: Settings docs
on:
  pull_request:
  push:
    branches: [main]

jobs:
  settings-docs:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v5
      - run: uv sync --all-extras --dev
      - run: uv run pydantic-settings-export
      - run: git diff --exit-code
```

Commit generated files automatically only if that matches your repository policy.

## Build Systems

### uv

```bash
uv add --dev "pydantic-settings-export[email,regions,toml]"
uv run pydantic-settings-export
```

### pip

```txt
# requirements-dev.txt
pydantic-settings-export[email,regions,toml]
```

```bash
python -m pip install -r requirements-dev.txt
pydantic-settings-export
```

### Poetry

```toml
[tool.poetry.group.dev.dependencies]
pydantic-settings-export = { version = "^1.0.0", extras = ["email", "regions", "toml"] }
```

## IDE Tasks

### VS Code

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Update settings docs",
      "type": "shell",
      "command": "pydantic-settings-export",
      "group": "build",
      "problemMatcher": []
    }
  ]
}
```

### PyCharm

Create an External Tool:

- Program: `pydantic-settings-export`
- Arguments: empty, or a settings import string such as `app.settings:Settings`
- Working directory: `$ProjectFileDir$`

## Makefile

```makefile
.PHONY: settings-docs check-settings-docs

settings-docs:
	pydantic-settings-export

check-settings-docs: settings-docs
	git diff --exit-code
```

## Docker

```dockerfile
FROM python:3.12-slim AS docs
WORKDIR /app
COPY . .
RUN pip install "pydantic-settings-export[email,regions,toml]"
RUN pydantic-settings-export
```

## Related Topics

- [CLI](CLI)
- [Configuration](Configuration)
- [Troubleshooting](Troubleshooting)
