# Troubleshooting

Common issues and solutions when using pydantic-settings-export.

## Import Errors

### Settings Not Found

```
ImportError: Module "your_app.settings" not found
```

**Solutions:**

1. Check your Python path:
   ```bash
   export PYTHONPATH="${PYTHONPATH}:$(pwd)"
   ```

2. Verify import string format:
   ```bash
   # Correct format
   pydantic-settings-export your_app.settings:Settings

   # Wrong formats
   pydantic-settings-export your_app/settings.py:Settings  # Don't use file paths
   pydantic-settings-export your_app.settings.Settings     # Missing colon
   ```

3. Check file structure:
   ```
   your_app/
   ├── __init__.py
   └── settings.py  # Must be a module
   ```

### Generator Not Found

See [available generators](Generators#generators) for a list of built-in generators.

```
ValueError: Generator "html" not found
```

**Solutions:**

1. List available generators:
   ```bash
   pydantic-settings-export --help-generators
   ```

2. Install optional dependencies:
   ```bash
   pip install pydantic-settings-export[email,regions]
   ```

## Configuration Issues

### pyproject.toml Not Found

```
FileNotFoundError: Config file not found: ./pyproject.toml
```

**Solutions:**

1. Create the file:
   ```toml
   [tool.pydantic_settings_export]
   project_dir = "."
   ```

2. Specify a custom location:
   ```bash
   pydantic-settings-export -c /path/to/config.toml
   ```

### Invalid Configuration

```
ValidationError: 1 validation error for PSESettings
```

**Solutions:**

1. Check paths are correct:
   ```toml
   [[tool.pydantic_settings_export.generators.markdown]]
   paths = ["docs/settings.md"]  # Must be relative to project_dir
   ```

2. Verify settings format:
   ```toml
   default_settings = [
       "app.settings:Settings"  # Use module:class format
   ]
   ```

## Output Issues

### No Files Generated

```
No files generated.
```

**Solutions:**

1. Check generator configuration:
   ```toml
   [[tool.pydantic_settings_export.generators.markdown]]
   enabled = true
   paths = ["docs/settings.md"]
   ```

2. Verify output directories exist:
   ```bash
   mkdir -p docs/
   ```

3. Check file permissions:
   ```bash
   chmod 755 docs/
   ```

### Missing Documentation

Settings appear without descriptions or examples.

**Solutions:**

1. Add proper docstrings:
   ```python
   from pydantic import Field
   from pydantic_settings import BaseSettings
   
   
   class Settings(BaseSettings):
       """Application settings."""

       debug: bool = Field(
           False,
           description="Enable debug mode",
           examples=[True, False],
       )
   ```

2. Use Field with metadata:
   ```python
   from pydantic import Field
   from pydantic_settings import BaseSettings
   class Settings(BaseSettings):
       api_key: str = Field(
           ...,
           description="API key for external service",
           examples=["sk_test_123"],
       )
   ```

## Environment Variables

### Variables Not Loading

```
MissingSettingsError: Required values not found
```

**Solutions:**

1. Check the `.env` file format:
   ```bash
   # .env
   APP_DEBUG=true
   APP_API_KEY=sk_test_123
   ```

2. Load environment file:
   ```bash
   pydantic-settings-export --env-file .env
   ```

3. Verify variable names:
   ```python
   from pydantic_settings import BaseSettings
   
   class Settings(BaseSettings):
       class Config:
           env_prefix = "APP_"  # Variables must match the prefix
   ```

## Debug Mode

For detailed error information:

```bash
export PYDANTIC_SETTINGS_EXPORT_DEBUG=1
pydantic-settings-export ...
```

## Getting Help

Still having issues?

1. Check [documentation](https://github.com/jag-k/pydantic-settings-export/wiki)
2. Search for [existing issues](https://github.com/jag-k/pydantic-settings-export/issues)
3. Ask in [discussions](https://github.com/jag-k/pydantic-settings-export/discussions)

## Related Topics

- [CLI Documentation](CLI)
- [Configuration Guide](Configuration)
