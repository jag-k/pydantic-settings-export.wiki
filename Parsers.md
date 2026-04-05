# Parsers

This document describes the parsing system in pydantic-settings-export.

## Overview

The parsing system is the foundation of pydantic-settings-export, responsible for:

1. **Model Analysis**
   - Extracts metadata from Pydantic models
   - Preserves type information
   - Maintains documentation
   - Handle inheritance

2. **Type Management**
   - Converts Python types to human-readable formats
   - Handles complex types (Union, Optional, etc)
   - Supports custom types
   - Preserves type constraints

3. **Environment Integration**
   - Processes environment variables
   - Handles prefixes and aliases
   - Supports nested configurations
   - Maintains variable hierarchy

4. **Documentation Processing**
   - Extracts docstrings and comments
   - Preserves formatting
   - Handles multi-line descriptions
   - Supports Markdown in documentation

## Core Components

### SettingsInfoModel

The central model that represents parsed settings:

```python
class SettingsInfoModel:
    name: str              # Settings class name
    docs: str              # Class documentation
    env_prefix: str        # Accumulated env prefix, raw (e.g. "APP_db__").
                           # Case normalization is applied by generators, not stored here.
    field_name: str        # Python field name in the parent model (empty for root)
    fields: list[FieldInfoModel]          # Direct fields of this model
    child_settings: list[SettingsInfoModel]  # Nested sub-models (always present)
    env_accessible: bool   # False when no env_nested_delimiter is set for this child.
                           # Env generators skip expanding it; structural generators ignore this.
    case_sensitive: bool   # Propagated from model_config. When False, generators should
                           # uppercase env names (via apply_env_case). When True, names are
                           # kept as-is regardless of to_upper_case.
```

### FieldInfoModel

Represents individual setting fields:

```python
class FieldInfoModel:
    name: str              # Python field name
    types: list[str]       # Human-readable types (see Type Parsing table)
    default: str | None    # Default value as JSON string; None = required
    value: str | None      # Actual value from a settings instance (JSON)
    description: str | None
    examples: list[str]
    aliases: list[str]     # Raw aliases (from validation_alias / alias)
    env_names: list[str]   # Pre-computed env var names (prefix + alias, raw casing).
                           # Primary name first. Empty when env_accessible=False.
                           # Case normalization is the responsibility of generators
                           # via apply_env_case(name, to_upper_case, case_sensitive).
    deprecated: bool
    env_accessible: bool   # False inside a child with no env_nested_delimiter.
    is_env_only: bool      # True for synthetic JSON fields that represent a non-expandable
                           # nested model. Structural generators (TOML, simple) skip these.
```

#### Key properties

| Property      | Description                                        |
| ------------- | -------------------------------------------------- |
| `full_name`   | Display name: `aliases[0]` if present, else `name` |
| `is_required` | `True` when `default is None`                      |
| `has_value`   | `True` when instance value differs from default    |

## Type Parsing

The system automatically converts Python types to human-readable formats:

| Python Type       | Parsed Format              |
| ----------------- | -------------------------- |
| str               | "string"                   |
| int               | "integer"                  |
| float             | "number"                   |
| bool              | "boolean"                  |
| list[str]         | "array of strings"         |
| dict[str, int]    | "map of string to integer" |
| Union[str, int]   | "string \| integer"        |
| Literal["a", "b"] | "'a' \| 'b'"               |

See how these types are used in different output formats in [Generators](Generators#available-generators).

## Special Features

### Environment Variables

- Respects Pydantic's `env_prefix` setting
- Handles nested delimiters
- Supports multiple aliases
- `env_names` stores raw (non-normalized) names; case normalization is applied by generators
- `case_sensitive` (from `model_config`) is propagated to `SettingsInfoModel` so generators can decide whether to uppercase names

### Nested Settings

- Nested `BaseModel`/`BaseSettings` always appear in `child_settings` (for structural generators\*)
- When `env_nested_delimiter` is set: child fields get proper `env_names`; `env_accessible=True`
- When `env_nested_delimiter` is **not** set: child has `env_accessible=False`; fields have `env_names=[]`;
  a synthetic `is_env_only=True` JSON field is added to the parent's `fields` list for env generators
- Child `BaseSettings` never overrides the parent's `nested_delimiter`

> \* "Structural generator" is an _unofficial_ shorthand for generators that follow the Python object hierarchy (TOML, simple). See [Generators](Generators#generator-categories) for details.

### Documentation

- Extracts docstrings
- Removes form feed characters
- Handles multi-line descriptions
- Preserves formatting

### Default Values

- Handles complex default types
- Supports default factories
- Path normalization
- Special handling for collections

## Usage Example

```python
from pydantic_settings_export.models import SettingsInfoModel
from your_app.settings import AppSettings

# Parse settings model
settings_info = SettingsInfoModel.from_settings_model(
    AppSettings,
    global_settings=None,   # Optional PSESettings instance
    # prefix/nested_delimiter/case_sensitive are read from model_config automatically;
    # pass them explicitly only when you need to override.
)

# Access parsed information
print(f"Settings name: {settings_info.name}")
print(f"Environment prefix: {settings_info.env_prefix}")

for field in settings_info.fields:
    print(f"\nField: {field.name}")
    print(f"Type: {' | '.join(field.types)}")
    print(f"Default: {field.default}")
    print(f"Description: {field.description}")
```

## Best Practices

1. **Type Hints**
   - Always use explicit type annotations
   - Prefer specific types to Any
   - Use appropriate container types

2. **Documentation**
   - Provide clear field descriptions
   - Include meaningful examples
   - Document deprecated fields

3. **Environment Variables**
   - Use consistent naming conventions
   - Set appropriate prefixes
   - Consider alias needs

4. **Nested Settings**
   - Structure logically
   - Maintain clear hierarchy
   - Use meaningful prefixes

## Related Topics

- [Configuration](Configuration)
- [Generators](Generators)
