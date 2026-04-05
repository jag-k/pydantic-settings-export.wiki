# Generators

This document describes all available generators and their configuration options in pydantic-settings-export.

## Overview

Generators are the core components responsible for creating documentation from your Pydantic settings. Each generator:

- Has a unique name and purpose
- Implements specific formatting rules
- Handles nested settings gracefully
- Supports custom configuration
- Produces consistent output

The generator system is extensible, allowing you to create custom generators for your specific needs.

## Generator Categories

Generators fall into two categories based on what they output.

### Env Generators

`MarkdownGenerator` and `DotEnvGenerator` are **env generators** — they inherit from `AbstractEnvGenerator` and output env-variable-centric documentation. They share common behaviour:

- Use `field.env_names` as the authoritative env var name (pre-computed, without case normalization).
- Apply case via `apply_env_case()` based on their `to_upper_case` config option and the settings model's `case_sensitive` flag.
- Skip `child_settings` where `child.env_accessible is False`; instead show the synthetic `is_env_only=True` JSON field in the parent's `fields`.

### Structural Generators _(unofficial term)_

> **Note:** "Structural generator" is an _unofficial_ shorthand — there is no `AbstractStructuredGenerator` base class in the codebase. It simply refers to generators that follow the Python object hierarchy rather than the flat env-var list.

`SimpleGenerator` and `TomlGenerator` (and any future YAML/JSON generators) are structural generators. They:

- Always recurse into **all** `child_settings`, regardless of `env_accessible`.
- Skip `is_env_only=True` fields (synthetic JSON env fields would duplicate child content).

## Common Configuration Fields

Every generator block inherits these fields from `BaseGeneratorSettings`:

| Field             | Type           | Default | Description                                                                      |
| ----------------- | -------------- | ------- | -------------------------------------------------------------------------------- |
| `paths`           | `list[Path]`   | `[]`    | Output file paths (relative to `root_dir` or absolute).                          |
| `enabled`         | `boolean`      | `true`  | Enable or disable this generator block entirely.                                 |
| `settings`        | `list[string]` | `[]`    | **Override** `default_settings` for this block — only these are exported.        |
| `extend_settings` | `list[string]` | `[]`    | **Append** to `default_settings` for this block. Ignored when `settings` is set. |

See [Per-Generator Settings](Configuration#per-generator-settings) for full details and examples.

## Available Generators

### Markdown Generator _(env generator)_

The Markdown generator creates formatted documentation with tables and sections.

**Keyword**: `markdown`  
**Class**: `MarkdownGenerator` or `pydantic_settings_export.generators.MarkdownGenerator`

#### Features

- Customizable table headers
- Support for nested settings
- Environment variable prefixes
- Optional region-based content insertion
- Markdown formatting with headers and sections

#### Configuration

```toml
[[tool.pydantic_settings_export.generators.markdown]]
# Output file paths
paths = [
    "docs/settings.md",
    "wiki/configuration"
]

# Document formatting
table_headers = ["Name", "Type", "Default", "Description"]  # Optional headers
table_only = false     # Generate full documentation with headers
file_prefix = "# Application Settings\n\n"  # Optional prefix text

# Case options (env generator behaviour)
to_upper_case = true   # Uppercase env var names in output.
                       # Ignored when settings model has case_sensitive = true.
region = false         # Region for content insertion (requires 'regions' extra)
```

### DotEnv Generator _(env generator)_

The DotEnv generator creates `.env` example files with environment variables.

**Keyword**: `dotenv`  
**Class**: `DotEnvGenerator` or `pydantic_settings_export.generators.DotEnvGenerator`

#### Features

- Multiple export modes
- Optional grouping by settings class
- Example value inclusion
- Support for aliases
- Comment-based documentation

#### Configuration

```toml
[[tool.pydantic_settings_export.generators.dotenv]]
# Output file paths
paths = [
    ".env.example",
    ".env.sample"
]

# Generation options
split_by_group = true   # Group variables by settings class
add_examples = true     # Include example values
mode = "all"           # Export mode: "all", "only-optional", or "only-required"
to_upper_case = true    # Uppercase env var names in output.
                        # Ignored when settings model has case_sensitive = true.
```

### Simple Generator _(structural)_

The Simple generator creates plain text documentation with basic formatting.

**Keyword**: `simple`  
**Class**: `SimpleGenerator` or `pydantic_settings_export.generators.SimpleGenerator`

#### Features

- Basic text formatting
- Section headers with underlines
- Field descriptions
- Default values
- Example inclusion

#### Configuration

```toml
[[tool.pydantic_settings_export.generators.simple]]
# Output file paths
paths = [
    "docs/simple-settings.txt"
]

# The Simple generator has minimal configuration
enabled = true  # Enable/disable generation
```

### TOML Generator _(structural)_

The TOML generator creates TOML configuration examples with comments and type information.

**Keyword**: `toml`  
**Class**: `TomlGenerator` or `pydantic_settings_export.generators.TomlGenerator`

#### Features

- Commented-out default values
- Type annotations in comments
- Field descriptions as comments
- Optional prefix for custom sections (e.g. `pyproject.toml`)

#### Configuration

```toml
[[tool.pydantic_settings_export.generators.toml]]
paths = ["config.example.toml"]
comment_defaults = true  # Comment out fields that have default values
show_header = true        # Include section header comments
show_types = true         # Include type annotations in comments
show_description = true   # Include field descriptions in comments
```

## Best Practices

1. **File Organization**
   - Use consistent file paths
   - Group related settings files
   - Use descriptive file names

2. **Configuration**
   - Keep configuration in pyproject.toml
   - Use environment variables for sensitive values
   - Document generator options

3. **Generation**
   - Test output with different settings types
   - Validate generated documentation
   - Keep formatting consistent

For common issues and solutions, see [Troubleshooting](Troubleshooting).

## Related Topics

- [Custom Generators](Custom-Generators)
- [Configuration](Configuration)
- [Parsers](Parsers)
