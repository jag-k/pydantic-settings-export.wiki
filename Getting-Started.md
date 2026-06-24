# Getting Started

This guide shows the smallest useful setup: one settings model, one Markdown file, and one `.env.example`.

## Install

```bash
pip install pydantic-settings-export
```

Optional extras:

```bash
pip install "pydantic-settings-export[toml]"
pip install "pydantic-settings-export[email,regions,toml]"
```

For CLI-only usage:

```bash
pipx install pydantic-settings-export
uv tool install pydantic-settings-export
```

## Create a Settings Model

Use `BaseSettings` from `pydantic_settings`, not from `pydantic`.

```python
from pydantic import Field
from pydantic_settings import BaseSettings, SettingsConfigDict


class AppSettings(BaseSettings):
    """Application configuration."""

    model_config = SettingsConfigDict(env_prefix="APP_")

    debug: bool = Field(False, description="Enable debug mode.")
    api_key: str = Field(..., description="API key used by the application.")
    port: int = Field(8000, description="HTTP port.")
```

## Configure Outputs

Add exporter configuration to `pyproject.toml`:

```toml
[tool.pydantic_settings_export]
project_dir = "."
default_settings = ["your_app.settings:AppSettings"]

[[tool.pydantic_settings_export.generators.markdown]]
paths = ["docs/settings.md"]

[[tool.pydantic_settings_export.generators.dotenv]]
paths = [".env.example"]
```

Run:

```bash
pydantic-settings-export
```

The short alias is equivalent:

```bash
pse
```

## Import Formats

Pass a specific class or instance:

```bash
pydantic-settings-export your_app.settings:AppSettings
```

Pass a module and let the exporter discover all `BaseSettings` subclasses defined in that module:

```bash
pydantic-settings-export your_app.settings
```

Inspect selected generator configuration fields:

```bash
pydantic-settings-export --generator markdown dotenv -- --help-generators
```

To control which files are generated during a normal run, configure the corresponding generator blocks and `paths` in
`pyproject.toml`.

Load a `.env` file before importing settings:

```bash
pydantic-settings-export --env-file .env -- your_app.settings:AppSettings
```

## When Imports Need Project Dependencies

The CLI can add your project's virtual environment to `sys.path` before importing settings:

```toml
[tool.pydantic_settings_export]
venv = "auto"
```

`"auto"` checks `./venv`, `./.venv`, uv, then Poetry. You can also set `venv = "uv"`, `venv = "poetry"`, an
explicit path such as `".venv"`, or `null` to disable venv setup.

## Next Steps

- [CLI](CLI) for command options and runtime output.
- [Generators](Generators) for output-specific configuration.
- [Integration Guide](Integration-Guide) for pre-commit and CI.
- [Troubleshooting](Troubleshooting) for common import and configuration problems.
