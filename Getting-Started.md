# Getting Started

This guide will help you get up and running with pydantic-settings-export quickly.

## Installation

Choose your preferred installation method:

```bash
# Using pip
pip install pydantic-settings-export

# Using pipx (recommended for CLI usage)
pipx install pydantic-settings-export

# Using uv
uv tool install pydantic-settings-export
```

## Basic Usage

1. **Create Your Settings Model**

   ```python
   from pydantic import BaseSettings

   class AppSettings(BaseSettings):
       """Application settings."""

       debug: bool = False
       api_key: str
       port: int = 8000

       class Config:
           env_prefix = "APP_"
   ```

2. **Configure Output**

   Create or update your `pyproject.toml`:

   ```toml
   # pyproject.toml
   [tool.pydantic_settings_export]
   project_dir = "."
   default_settings = ["your_app.settings:AppSettings"]

   [[tool.pydantic_settings_export.generators.markdown]]
   paths = ["docs/settings.md"]

   [[tool.pydantic_settings_export.generators.dotenv]]
   paths = [".env.example"]
   ```

3. **Generate Documentation**

   ```bash
   # Import a specific class
   pydantic-settings-export your_app.settings:AppSettings

   # Import an entire module (auto-discovers all BaseSettings subclasses)
   pydantic-settings-export your_app.settings

   # Generate specific formats
   pydantic-settings-export --generator markdown your_app.settings:AppSettings
   ```

   > **Tip:** `pse` is a shorter alias for `pydantic-settings-export` and can be used interchangeably:
   >
   > ```bash
   > pse your_app.settings:AppSettings
   > ```

## Next Steps

- Learn about [Configuration](Configuration) options
- Explore available [Generators](Generators)
- Check out [CLI Usage](CLI) for more commands
- Read more about [Integration Guide](Integration-Guide) for CI/CD, pre-commit, and other tools

## Common Issues

1. **Import Errors**
   - Ensure your Python path includes your modules
   - Check the import string format: `module:ClassName` for a specific class or bare `module` for auto-discovery
   - Verify file paths

2. **Configuration Issues**
   - Validate pyproject.toml syntax
   - Check file permissions
   - Verify directory structure

## Getting Help

- Check [Troubleshooting](Troubleshooting) guide
- Search for [existing issues](https://github.com/jag-k/pydantic-settings-export/issues)
- Start a [discussion](https://github.com/jag-k/pydantic-settings-export/discussions)
