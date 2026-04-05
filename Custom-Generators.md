# Custom Generators

This guide explains how to create and use custom generators in pydantic-settings-export.

## Overview

Custom generators allow you to:

- Create new output formats
- Customize existing formats
- Add special processing
- Integrate with other tools

## Basic Structure

Every generator needs:

1. Configuration class
2. Generator implementation
3. Registration with the system

## Generator Types

There are two categories of generators. Understanding the difference is critical for correct output.

### Env generators — `AbstractEnvGenerator`

Inherit from `AbstractEnvGenerator` (which itself extends `AbstractGenerator`). Output is env-var–centric. Key rules:

- Use `field.env_names[0]` (pre-computed, without case normalization) as the raw env var name.
- Apply case normalization via `self.apply_env_case(name, to_upper_case=..., case_sensitive=settings_info.case_sensitive)` — inherited from `AbstractEnvGenerator`.
- Config must inherit `BaseEnvGeneratorSettings`, which provides the shared `to_upper_case` option.
- **Skip** `child_settings` where `child.env_accessible is False` — these children are not reachable via individual env vars. The parent's `fields` list already contains a synthetic `is_env_only=True` JSON field for them.
- **Show** `is_env_only=True` fields (they represent the JSON env var for the whole nested model).

### Structural generators _(unofficial term)_

> **Note:** "Structural generator" is an _unofficial_ shorthand — there is no `AbstractStructuredGenerator` base class. It simply describes generators that follow the Python object hierarchy rather than the flat env-var list.

Inherit directly from `AbstractGenerator`. Config inherits `BaseGeneratorSettings`. Key rules:

- Always recurse into **all** `child_settings`, regardless of `env_accessible`.
- **Skip** `is_env_only=True` fields — they are synthetic and would duplicate child_settings content.

---

### Minimal Example

Below is a **structural** generator (follows object hierarchy, no env-var casing logic):

```python
from pathlib import Path
from pydantic import Field
from pydantic_settings_export.generators import AbstractGenerator
from pydantic_settings_export.generators.abstract import BaseGeneratorSettings
from pydantic_settings_export.models import SettingsInfoModel


class HTMLGeneratorSettings(BaseGeneratorSettings):
    """Configuration for HTML generator."""
    paths: list[Path] = Field(default_factory=list, description="Output file paths")
    include_css: bool = Field(True, description="Include default CSS")


class HTMLGenerator(AbstractGenerator[HTMLGeneratorSettings]):
    """Generate HTML documentation (structural generator)."""
    name = "html"  # Unique identifier
    config = HTMLGeneratorSettings

    def generate_single(self, settings_info: SettingsInfoModel, level: int = 1) -> str:
        result = ["<html><body>", f"<h{level}>{settings_info.name}</h{level}>"]

        if settings_info.docs:
            result.append(f"<p>{settings_info.docs}</p>")

        result.append("<table>")
        for field in settings_info.fields:
            # Structural generators skip synthetic JSON env fields
            if field.is_env_only:
                continue
            result.append(
                f"<tr>"
                f"<td>{field.name}</td>"
                f"<td>{' | '.join(field.types)}</td>"
                f"<td>{field.default or 'required'}</td>"
                f"</tr>"
            )
        result.append("</table>")

        # Recurse into ALL child_settings regardless of env_accessible
        for child in settings_info.child_settings:
            result.append(self.generate_single(child, level=level + 1))

        result.append("</body></html>")
        return "\n".join(result)
```

See [Parsers](Parsers#settingsinfomodel) for field details.

### Env Generator Example

For **env generators** use `AbstractEnvGenerator` and `BaseEnvGeneratorSettings`. You get `to_upper_case` and `apply_env_case` for free:

```python
from pathlib import Path
from pydantic import Field
from pydantic_settings_export.generators.abstract import (
    AbstractEnvGenerator,
    BaseEnvGeneratorSettings,
)
from pydantic_settings_export.models import FieldInfoModel, SettingsInfoModel


class ShellGeneratorSettings(BaseEnvGeneratorSettings):
    """Config for shell export generator."""
    paths: list[Path] = Field(default_factory=list)
    export_keyword: str = Field("export", description="Shell keyword (export / set)")


class ShellGenerator(AbstractEnvGenerator[ShellGeneratorSettings]):
    """Generates shell export statements: export KEY=value."""
    name = "shell"
    config = ShellGeneratorSettings

    def generate_single(self, settings_info: SettingsInfoModel, level: int = 1) -> str:
        lines: list[str] = []
        cfg = self.generator_config
        for field in settings_info.fields:
            if field.is_env_only:
                continue  # structural: skip synthetic JSON fields
            raw = field.env_names[0] if field.env_names else f"{settings_info.env_prefix}{field.name}"
            key = self.apply_env_case(raw, to_upper_case=cfg.to_upper_case, case_sensitive=settings_info.case_sensitive)
            val = field.value or field.default or ""
            lines.append(f"{cfg.export_keyword} {key}={val}")
        for child in settings_info.child_settings:
            if not child.env_accessible:
                continue  # env generator: skip non-expandable children
            lines.append(self.generate_single(child, level=level + 1))
        return "\n".join(lines)
```

### Configuration Options

Add flexible configuration (structural example):

```python
from pathlib import Path
from typing import Literal

from pydantic import Field
from pydantic_settings_export.generators.abstract import BaseGeneratorSettings


class AdvancedGeneratorSettings(BaseGeneratorSettings):
    paths: list[Path] = Field(default_factory=list)
    template: str = Field(
        "default.html",
        description="HTML template to use"
    )
    css_framework: Literal["bootstrap", "tailwind", "none"] = "none"
    minify: bool = False
```

## Integration

### Using Your Generator

```python
from pydantic_settings_export import Exporter, PSESettings
from your_package.generators import HTMLGenerator

pse_settings = PSESettings()
exporter = Exporter(
    pse_settings,
    generators=[
        HTMLGenerator(
            pse_settings,
            HTMLGenerator.config(
                paths=["docs/settings.md.html"],
                include_css=True
            )
        )
    ]
)
```

### Configuration

```toml
# pyproject.toml
[tool.pydantic_settings_export.generators.html]
paths = ["docs/settings.md.html"]
include_css = true
template = "custom.html"
```

## Best Practices

1. **Naming**
   - Use clear, unique generator names
   - Follow naming conventions
   - Document name conflicts

2. **Configuration**
   - Provide sensible defaults
   - Validate inputs
   - Document options clearly

3. **Output**
   - Handle all edge cases
   - Escape special characters
   - Format consistently

4. **Testing**
   - Test with various inputs
   - Verify output format
   - Check error handling

## Common Issues

1. **Name Conflicts**

   ```python
   from pydantic_settings_export import AbstractGenerator

   # Already exists
   class MarkdownGenerator(AbstractGenerator):
       name = "markdown"  # Will raise ValueError because a generator with this name already exists
       ...
   ```

2. **Missing Configuration**

   ```python
   from pydantic_settings_export import AbstractGenerator

   # Incomplete
   class BadGenerator(AbstractGenerator):
       name = "bad"
       # Missing config class! Will raise ValueError at class definition time.
       ...
   ```

3. **Wrong config base for env generator**

   ```python
   from pydantic_settings_export.generators.abstract import (
       AbstractEnvGenerator,
       BaseGeneratorSettings,  # wrong — should be BaseEnvGeneratorSettings
   )

   class BrokenEnvGen(AbstractEnvGenerator):
       name = "broken"
       config = BaseGeneratorSettings  # Will raise ValueError at class definition time.
       ...
   ```

## Related Topics

- [Generators Overview](Generators)
- [Configuration](Configuration)
