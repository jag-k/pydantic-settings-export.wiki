# Generators

Generators turn parsed settings metadata into files. Built-in generators are configured with repeated TOML blocks under
`[tool.pydantic_settings_export.generators]`.

## Common Fields

Every generator block inherits these fields:

| Field             | Type         | Default | Purpose                                                                    |
|-------------------|--------------|---------|----------------------------------------------------------------------------|
| `enabled`         | `bool`       | `true`  | Disable one configured block without deleting it.                          |
| `paths`           | `list[Path]` | `[]`    | Output files. Relative paths are resolved from `root_dir`.                 |
| `settings`        | `list[str]`  | `[]`    | Replace global `default_settings` for this block.                          |
| `extend_settings` | `list[str]`  | `[]`    | Add settings to global `default_settings`. Ignored when `settings` is set. |

Example:

```toml
[tool.pydantic_settings_export]
default_settings = ["app.settings:AppSettings"]

[[tool.pydantic_settings_export.generators.markdown]]
paths = ["docs/app-settings.md"]

[[tool.pydantic_settings_export.generators.markdown]]
paths = ["docs/worker-settings.md"]
settings = ["app.worker:WorkerSettings"]

[[tool.pydantic_settings_export.generators.dotenv]]
paths = [".env.example"]
extend_settings = ["app.worker:WorkerSettings"]
```

## Generator Categories

### Env Generators

`markdown` and `dotenv` output environment-variable-centric documentation. They:

- use `field.env_names` as the source for env var names;
- apply `to_upper_case` unless the settings model has `case_sensitive=True`;
- skip non-env-expandable child settings and represent them as one JSON env field.

### Structural Generators

`simple` and `toml` follow the Python object hierarchy. They:

- recurse into all nested settings;
- skip synthetic `is_env_only=True` fields that exist only for env generators.

"Structural generator" is documentation shorthand, not a separate base class.

## Markdown

Keyword: `markdown`

Creates Markdown tables with env names, types, defaults, descriptions, and examples.

```toml
[[tool.pydantic_settings_export.generators.markdown]]
paths = ["docs/settings.md"]
file_prefix = "# Application Settings\n\n"
table_headers = ["Name", "Type", "Default", "Description", "Example"]
table_only = false
to_upper_case = true
```

Use region replacement to update a named region in an existing Markdown file:

```toml
[[tool.pydantic_settings_export.generators.markdown]]
paths = ["README.md"]
region = "settings"
table_only = true
```

`region` requires the `regions` extra:

```bash
pip install "pydantic-settings-export[regions]"
```

Options:

| Field           | Default               | Purpose                                                                |
|-----------------|-----------------------|------------------------------------------------------------------------|
| `file_prefix`   | configuration heading | Text placed before generated Markdown.                                 |
| `table_headers` | all columns           | Reorder or remove `Name`, `Type`, `Default`, `Description`, `Example`. |
| `table_only`    | `false`               | Generate one combined table instead of per-settings sections.          |
| `region`        | `false`               | Replace a named region in an existing file.                            |
| `to_upper_case` | `true`                | Uppercase env names unless `case_sensitive=True`.                      |

## dotenv

Keyword: `dotenv`

Creates `.env.example` style files. Required variables are emitted as empty assignments; variables with defaults are
commented with their default values.

```toml
[[tool.pydantic_settings_export.generators.dotenv]]
paths = [".env.example"]
mode = "all"
split_by_group = true
add_examples = true
to_upper_case = true
```

Options:

| Field            | Default | Purpose                                               |
|------------------|---------|-------------------------------------------------------|
| `mode`           | `"all"` | Use `"all"`, `"only-optional"`, or `"only-required"`. |
| `split_by_group` | `true`  | Add section headers for settings classes.             |
| `add_examples`   | `true`  | Add `Field(examples=...)` values as inline comments.  |
| `to_upper_case`  | `true`  | Uppercase env names unless `case_sensitive=True`.     |

## Simple

Keyword: `simple`

Creates compact plain text documentation.

```toml
[[tool.pydantic_settings_export.generators.simple]]
paths = ["docs/settings.txt"]
```

The simple generator only uses the common generator fields.

## TOML

Keyword: `toml`

Requires the `toml` extra:

```bash
pip install "pydantic-settings-export[toml]"
```

Creates structured TOML examples with comments.

```toml
[[tool.pydantic_settings_export.generators.toml]]
paths = ["config.example.toml"]
mode = "all"
comment_defaults = true
show_header = true
show_types = true
show_description = true
show_default = true
show_examples = true
section_depth = 2
prefix = "tool.my_app"
```

Options:

| Field              | Default | Purpose                                                                 |
|--------------------|---------|-------------------------------------------------------------------------|
| `mode`             | `"all"` | Use `"all"`, `"only-optional"`, or `"only-required"`.                   |
| `comment_defaults` | `true`  | Comment out fields with defaults. Required fields are always commented. |
| `show_header`      | `true`  | Include settings class name and docstring comments.                     |
| `show_types`       | `true`  | Include type comments.                                                  |
| `show_description` | `true`  | Include field descriptions.                                             |
| `show_default`     | `true`  | Include default comments.                                               |
| `show_examples`    | `true`  | Include example comments.                                               |
| `section_depth`    | `null`  | Control when nested settings become TOML sections vs dotted keys.       |
| `prefix`           | `null`  | Put generated keys under a dotted prefix such as `tool.my_app`.         |

## Related Topics

- [Configuration](Configuration)
- [Custom Generators](Custom-Generators)
- [Parsers](Parsers)
