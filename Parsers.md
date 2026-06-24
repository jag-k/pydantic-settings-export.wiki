# Parsers

The parser turns `BaseSettings` classes or instances into generator-neutral metadata.

Generators consume two main models:

- `SettingsInfoModel` for a settings class or nested settings object.
- `FieldInfoModel` for each field.

## SettingsInfoModel

Important fields:

```python
class SettingsInfoModel:
    name: str
    docs: str
    field_name: str
    env_prefix: str
    fields: list[FieldInfoModel]
    child_settings: list[SettingsInfoModel]
    env_accessible: bool
    case_sensitive: bool
```

Notes:

- `env_prefix` is stored with raw casing. Env generators decide whether to uppercase it.
- `field_name` is empty for the root model and set for nested models.
- `child_settings` contains nested `BaseModel` or `BaseSettings` fields.
- `env_accessible=False` means a nested model cannot be expanded into individual env vars because no nested delimiter is
  available.
- `case_sensitive` comes from Pydantic settings config.

## FieldInfoModel

Important fields:

```python
class FieldInfoModel:
    name: str
    types: list[Any]
    is_required: bool
    default: Any
    value: Any
    description: str | None
    examples: list[Any]
    aliases: list[str]
    env_names: list[str]
    deprecated: bool
    env_accessible: bool
    is_env_only: bool
```

Notes:

- `types`, `default`, `value`, and `examples` are raw Python or JSON-serialisable values, not preformatted strings.
- Use `format_types()` before displaying `types`.
- Use `value_repr()` before displaying defaults, examples, or values.
- `value` is meaningful when the exporter was given a settings instance.
- `has_value` is true only when an instance value exists and differs from the default.
- `env_names` are precomputed raw env names. Case normalization belongs in env generators.
- `is_env_only=True` marks a synthetic JSON field for a nested model that cannot be expanded into individual env vars.

## Type and Value Formatting

Use the helpers from `pydantic_settings_export.models`:

```python
from pydantic_settings_export.models import format_types, value_repr

type_text = " | ".join(format_types(field.types))
default_text = "required" if field.is_required else value_repr(field.default)
```

Common type output:

| Python type         | Display             |
|---------------------|---------------------|
| `str`               | `string`            |
| `int`               | `integer`           |
| `float`             | `number`            |
| `bool`              | `boolean`           |
| `list[str]`         | `array`             |
| `dict[str, int]`    | `object`            |
| `str \| int`        | `string \| integer` |
| `Literal["a", "b"]` | `"a" \| "b"`        |

## Env Name Rules

- Pydantic aliases and validation aliases are collected in `aliases`.
- Computed env names are stored in `env_names`.
- Env generators should use `AbstractEnvGenerator.apply_env_case()`.
- When `case_sensitive=True`, env generators must keep names as-is.
- When `case_sensitive=False`, env generators may uppercase names when their `to_upper_case` config is true.

## Nested Settings

Nested models always appear in `child_settings`.

For env generators:

- recurse only into child settings where `child.env_accessible` is true;
- show `is_env_only=True` fields, because they represent the whole nested object as one JSON env value.

For structural generators:

- recurse into all `child_settings`;
- skip `is_env_only=True` fields to avoid duplicate output.

## Usage Example

```python
from pydantic_settings_export.models import SettingsInfoModel, format_types, value_repr
from your_app.settings import AppSettings

settings_info = SettingsInfoModel.from_settings_model(AppSettings)

print(f"Settings name: {settings_info.name}")
print(f"Environment prefix: {settings_info.env_prefix}")

for field in settings_info.fields:
    types = " | ".join(format_types(field.types))
    default = "required" if field.is_required else value_repr(field.default)
    print(f"{field.name}: {types}, default={default}")
```

## Related Topics

- [Generators](Generators)
- [Custom Generators](Custom-Generators)
