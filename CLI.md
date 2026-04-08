# Command Line Interface

The command-line interface for pydantic-settings-export provides a powerful way to generate documentation from your settings models.

The tool is available under two commands: `pydantic-settings-export` and the shorter alias **`pse`**. They are fully interchangeable.

## Quick Start

```bash
# Import a specific class
pydantic-settings-export your_app.settings:Settings

# Import an entire module (auto-discovers all BaseSettings subclasses)
pydantic-settings-export your_app.settings

# Multiple generators
pydantic-settings-export --generator markdown --generator dotenv your_app.settings:Settings

# With environment variables
# Useful when you have required environment variables and you also created an instance of settings in your code
pydantic-settings-export --env-file .env.dev your_app.settings:Settings
```

## Command Options

### Core Options

```bash
# Show help
pydantic-settings-export --help

# Show version
pydantic-settings-export --version

# Show generator documentation
pydantic-settings-export --help-generators
```

### Configuration

```bash
# Project directory
--project-dir PATH, -d PATH     # Default: current directory

# Config file
--config-file PATH, -c PATH     # Default: ./pyproject.toml

# Environment files
--env-file FILE [FILE ...], -e FILE [FILE ...]

# Generators
--generator [NAME ...], -g [NAME ...]  # Default: all built-in generators
```

See [Generators](Generators) for available options.

## Pre-commit Integration

The tool can be used as a pre-commit hook to automatically update documentation:

```yaml
# .pre-commit-config.yaml
repos:
  - repo: local
    hooks:
      - id: pydantic-settings-export
        name: pydantic-settings-export
        entry: pydantic-settings-export
        language: python
        files: \.py$
        pass_filenames: false
        additional_dependencies:
          - pydantic-settings-export[email,regions]
```

## Environment Variables

Configuration can be set via environment variables:

```bash
# Project configuration
PYDANTIC_SETTINGS_EXPORT__PROJECT_DIR="/path/to/project"
PYDANTIC_SETTINGS_EXPORT__RESPECT_EXCLUDE=true

# Generator options
PYDANTIC_SETTINGS_EXPORT__GENERATORS__MARKDOWN__PATHS=["docs/settings.md"]
PYDANTIC_SETTINGS_EXPORT__GENERATORS__DOTENV__PATHS=[".env.example"]
```

## Common Use Cases

### Development Setup

```bash
# Generate both docs and .env example
pydantic-settings-export \
  --generator markdown \
  --generator dotenv \
  app.settings:Settings
```

### Documentation Only

```bash
# Generate markdown docs
pydantic-settings-export \
  --generator markdown \
  app.settings:Settings
```

### Multiple Settings

```bash
# Document multiple settings classes
pydantic-settings-export \
  app.settings:AppSettings \
  app.auth:AuthSettings

# Import entire modules — all BaseSettings subclasses are discovered automatically
pydantic-settings-export app.settings app.auth
```

## Troubleshooting

### Common Issues

1. **Import Errors**
   - Ensure Python path includes your modules
   - Check import string format: `module:ClassName` for a specific class or bare `module` for auto-discovery
   - Verify file paths are correct

2. **Generator Errors**
   - Check generator configuration
   - Verify output directories exist
   - Check file permissions

3. **Environment Variables**
   - Verify .env file format
   - Check variable names
   - Ensure proper quoting

### Debug Output

Enable debug logging:

```bash
export PYDANTIC_SETTINGS_EXPORT_DEBUG=1
pydantic-settings-export ...  # replace ... with your command
```

For more debugging tips, see [Troubleshooting](Troubleshooting#debug-mode).

## Runtime Output

At the start of each run the tool prints a summary of the resolved settings:

```text
Loaded settings (2):

  - my_app.settings:AppSettings
  - my_app.kafka:KafkaProducerSettings

Generated files (2):
- docs/AppSettings.md
- docs/KafkaProducer.md
```

This reflects the **full flattened list** — module imports are expanded before display.

## Related Topics

- [Configuration](Configuration)
- [Generators](Generators)
- [Best Practices](GeneratorBestPractices)
