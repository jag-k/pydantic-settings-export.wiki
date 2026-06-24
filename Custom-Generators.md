# Custom Generators

Custom generators let you write a new output format while reusing the parser and configuration system.

## Generator Types

### Env Generators

Use `AbstractEnvGenerator` and `BaseEnvGeneratorSettings` for env-variable-centric output.

Rules:

- Use `field.env_names[0]` as the preferred raw env name.
- Use `apply_env_case()` before displaying env names.
- Show `is_env_only=True` fields because they represent nested settings as a single JSON env value.
- Recurse only into children where `child.env_accessible` is true.

### Structural Generators

Use `AbstractGenerator` and `BaseGeneratorSettings` for output that follows the Python object hierarchy.

Rules:

- Recurse into all `child_settings`.
- Skip `is_env_only=True` fields to avoid duplicate nested output.
- Use `format_types()` and `value_repr()` when rendering raw field metadata.

## Minimal Structural Generator

```python
from pydantic import Field

from pydantic_settings_export.generators import AbstractGenerator
from pydantic_settings_export.generators.abstract import BaseGeneratorSettings
from pydantic_settings_export.models import SettingsInfoModel, format_types, value_repr


class HTMLGeneratorSettings(BaseGeneratorSettings):
    """Configuration for the HTML generator."""

    include_css: bool = Field(True, description="Include default CSS.")


class HTMLGenerator(AbstractGenerator[HTMLGeneratorSettings]):
    """Generate HTML documentation."""

    name = "html"
    config = HTMLGeneratorSettings

    def generate_single(self, settings_info: SettingsInfoModel, level: int = 1) -> str:
        rows: list[str] = []

        for field in settings_info.fields:
            if field.is_env_only:
                continue

            types = " | ".join(format_types(field.types))
            default = "required" if field.is_required else value_repr(field.default)
            rows.append(
                "<tr>"
                f"<td>{field.name}</td>"
                f"<td>{types}</td>"
                f"<td>{default}</td>"
                f"<td>{field.description or ''}</td>"
                "</tr>"
            )

        children = "\n".join(self.generate_single(child, level + 1) for child in settings_info.child_settings)
        return (
            f"<section><h{level}>{settings_info.name}</h{level}>"
            f"<table>{''.join(rows)}</table>"
            f"{children}</section>"
        )
```

Because `HTMLGeneratorSettings` inherits `BaseGeneratorSettings`, it already supports `enabled`, `paths`, `settings`,
and `extend_settings`.

## Minimal Env Generator

```python
from pydantic import Field

from pydantic_settings_export.generators.abstract import AbstractEnvGenerator, BaseEnvGeneratorSettings
from pydantic_settings_export.models import SettingsInfoModel, value_repr


class ShellGeneratorSettings(BaseEnvGeneratorSettings):
    """Configuration for shell export output."""

    export_keyword: str = Field("export", description="Shell keyword.")


class ShellGenerator(AbstractEnvGenerator[ShellGeneratorSettings]):
    """Generate shell export statements."""

    name = "shell"
    config = ShellGeneratorSettings

    def generate_single(self, settings_info: SettingsInfoModel, level: int = 1) -> str:
        lines: list[str] = []
        cfg = self.generator_config

        for field in settings_info.fields:
            raw = field.env_names[0] if field.env_names else f"{settings_info.env_prefix}{field.name}"
            key = self.apply_env_case(raw, to_upper_case=cfg.to_upper_case, case_sensitive=settings_info.case_sensitive)

            if field.has_value:
                value = value_repr(field.value)
            elif field.is_required:
                value = ""
            else:
                value = value_repr(field.default)

            lines.append(f"{cfg.export_keyword} {key}={value}")

        for child in settings_info.child_settings:
            if child.env_accessible:
                lines.append(self.generate_single(child, level + 1))

        return "\n".join(line for line in lines if line)
```

## Programmatic Usage

```python
from pathlib import Path

from pydantic_settings_export import Exporter, PSESettings
from your_package.generators import HTMLGenerator, HTMLGeneratorSettings
from your_package.settings import AppSettings

pse_settings = PSESettings(project_dir=Path("."), root_dir=Path("."))
generator = HTMLGenerator(
    pse_settings,
    HTMLGeneratorSettings(paths=[Path("docs/settings.html")], include_css=True),
)

Exporter(pse_settings, [generator]).run_all(AppSettings)
```

## CLI Help

The CLI can import a custom generator to show its config model:

```bash
pydantic-settings-export --generator your_package.generators:HTMLGenerator -- --help-generators
```

Programmatic usage is the reliable path for running custom generators with custom configuration.

## Common Errors

### Name Conflict

```python
from pydantic_settings_export import AbstractGenerator


class MarkdownGenerator(AbstractGenerator):
    name = "markdown"
```

Generator names must be unique.

### Missing Config Class

```python
from pydantic_settings_export import AbstractGenerator


class BadGenerator(AbstractGenerator):
    name = "bad"
```

Concrete generators must define `config`.

### Wrong Config Base

```python
from pydantic_settings_export.generators.abstract import AbstractEnvGenerator, BaseGeneratorSettings


class BrokenGenerator(AbstractEnvGenerator):
    name = "broken"
    config = BaseGeneratorSettings
```

Env generators must use a config class inheriting `BaseEnvGeneratorSettings`.

## Related Topics

- [Generators](Generators)
- [Parsers](Parsers)
