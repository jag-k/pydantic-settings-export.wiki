# Command Line Interface

The CLI commands are `pydantic-settings-export` and `pse`. They are interchangeable.

## Basic Usage

```bash
# Use default_settings and generator blocks from pyproject.toml
pydantic-settings-export

# Export one settings class
pydantic-settings-export your_app.settings:Settings

# Auto-discover BaseSettings subclasses in a module
pydantic-settings-export your_app.settings

# Load environment values before settings are imported
pydantic-settings-export --env-file .env.dev -- your_app.settings:Settings

# Use a different config file
pydantic-settings-export --config-file config/export.toml
```

## Options

| Option                                             | Purpose                                                                                     |
|----------------------------------------------------|---------------------------------------------------------------------------------------------|
| `--help`, `-h`                                     | Show CLI help.                                                                              |
| `--version`, `-v`                                  | Show package version.                                                                       |
| `--help-generators`, `-G`                          | Print generated documentation for generator config models.                                  |
| `--project-dir PATH`, `-d PATH`                    | Directory added to `sys.path` before importing settings. Defaults to the current directory. |
| `--config-file PATH`, `-c PATH`                    | TOML config file. Defaults to `./pyproject.toml`.                                           |
| `--env-file FILE [FILE ...]`, `-e FILE [FILE ...]` | Load one or more `.env` files before importing settings.                                    |
| `--venv VENV`                                      | Override venv discovery. Use `auto`, `uv`, `poetry`, a venv path, or `""` to disable.       |
| `--generator [NAME ...]`, `-g [NAME ...]`          | Select generator config models for `--help-generators`. Defaults to all built-ins.          |

Settings arguments come last and replace `default_settings` for that run.

## Generator Config Help

Built-in generator names are:

- `markdown`
- `dotenv`
- `simple`
- `toml`

Use one `--generator` flag with one or more names when inspecting generator config:

```bash
pydantic-settings-export --generator markdown dotenv -- --help-generators
```

The `--` separator is useful because `--generator` accepts multiple values. It makes the boundary between generator names
and the next CLI flag explicit.

Custom generator config help can be selected with an import string:

```bash
pydantic-settings-export --generator my_package.generators:HTMLGenerator -- --help-generators
```

Normal generation is controlled by configured generator blocks in `pyproject.toml`; each block must have `paths` and be
enabled.

## Runtime Output

The CLI prints resolved settings and changed files:

```text
Loaded settings (2):

  - my_app.settings:AppSettings
  - my_app.kafka:KafkaSettings

Generated files (2):
- docs/settings.md
- .env.example
```

`No files generated.` means either no generator has configured paths, no settings were resolved, all generators are
disabled, or the existing output files already match the generated content.

## Environment Variables

Global settings can be provided via environment variables with the `PYDANTIC_SETTINGS_EXPORT__` prefix:

```bash
export PYDANTIC_SETTINGS_EXPORT__PROJECT_DIR="/path/to/project"
export PYDANTIC_SETTINGS_EXPORT__VENV="uv"
export PYDANTIC_SETTINGS_EXPORT__RESPECT_EXCLUDE=true
```

For the complete generated reference, see [Configuration](Configuration).

## Related Topics

- [Getting Started](Getting-Started)
- [Configuration](Configuration)
- [Generators](Generators)
- [Troubleshooting](Troubleshooting)
