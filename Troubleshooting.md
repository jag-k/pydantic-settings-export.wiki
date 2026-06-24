# Troubleshooting

## Import Errors

### Module Not Found

```text
ImportError: Module "your_app.settings" not found
```

Check:

- `--project-dir` points at the project root.
- The settings module is importable as Python, not passed as a file path.
- The package has `__init__.py` files where needed.

Correct:

```bash
pydantic-settings-export your_app.settings:Settings
pydantic-settings-export your_app.settings
```

Wrong:

```bash
pydantic-settings-export your_app/settings.py:Settings
pydantic-settings-export your_app.settings.Settings
```

### Project Dependencies Are Missing

This is common in pre-commit hooks or global CLI installs. Configure venv discovery:

```toml
[tool.pydantic_settings_export]
project_dir = "."
venv = "auto"
```

Or override it once:

```bash
pydantic-settings-export --venv uv app.settings:Settings
pydantic-settings-export --venv .venv app.settings:Settings
pydantic-settings-export --venv "" app.settings:Settings
```

### Required Settings Values Are Missing

If your module creates a settings instance at import time, required values must exist before import:

```bash
pydantic-settings-export --env-file .env -- app.settings:settings
```

Prefer exporting settings classes when possible:

```bash
pydantic-settings-export app.settings:Settings
```

## Generator Errors

### TOML Generator Is Not Available

Install the TOML extra:

```bash
pip install "pydantic-settings-export[toml]"
```

### Markdown Region Replacement Fails

`region = "..."` requires the `regions` extra and an existing file that contains the target region:

```bash
pip install "pydantic-settings-export[regions]"
```

If the file does not exist, create it first. Region mode updates existing files; it does not create a new file from
scratch.

### Custom Generator Not Found

List generator config docs:

```bash
pydantic-settings-export --help-generators
```

Show custom generator config help by import string:

```bash
pydantic-settings-export --generator my_package.generators:HTMLGenerator -- --help-generators
```

## Configuration Issues

### No Settings Were Resolved

Running without CLI settings requires `default_settings`:

```toml
[tool.pydantic_settings_export]
default_settings = ["app.settings:Settings"]
```

If you use a plain module path, the module must define `BaseSettings` subclasses directly in that module.

### Invalid Generator Block Shape

Use repeated array-of-table blocks:

```toml
[[tool.pydantic_settings_export.generators.markdown]]
paths = ["docs/settings.md"]
```

Do not use the deprecated old single-table shape:

```toml
[tool.pydantic_settings_export.markdown]
paths = ["docs/settings.md"]
```

### Relative Paths Are Not Where You Expected

Generator `paths` are resolved from `root_dir`. If `root_dir` is not set, it follows `project_dir`.

```toml
[tool.pydantic_settings_export]
project_dir = "."
root_dir = "."
```

## Output Issues

### No Files Generated

```text
No files generated.
```

Common reasons:

- no settings were resolved;
- selected generator blocks have empty `paths`;
- generator blocks are `enabled = false`;
- the output files already match the generated content;
- a generator failed during initialization and emitted a warning.

### Missing Descriptions or Examples

Use `Field(...)` metadata:

```python
from pydantic import Field
from pydantic_settings import BaseSettings


class Settings(BaseSettings):
    """Application settings."""

    debug: bool = Field(False, description="Enable debug mode.", examples=[True])
    api_key: str = Field(..., description="API key for external service.")
```

### Env Names Have Unexpected Case

Env generators uppercase names by default. Disable it per generator:

```toml
[[tool.pydantic_settings_export.generators.dotenv]]
paths = [".env.example"]
to_upper_case = false
```

If the settings model has `case_sensitive=True`, names are kept as-is regardless of `to_upper_case`.

## Getting Help

1. Check [CLI](CLI) and [Generators](Generators).
2. Search [existing issues](https://github.com/jag-k/pydantic-settings-export/issues).
3. Ask in [discussions](https://github.com/jag-k/pydantic-settings-export/discussions).
