# pydantic-settings-export Wiki

`pydantic-settings-export` generates documentation and example configuration files from `pydantic-settings`
`BaseSettings` models.

Use it when you want the configuration contract in code to stay in sync with:

- Markdown documentation
- `.env.example` files
- TOML example config files
- plain text output for custom workflows

## Start Here

- [Getting Started](Getting-Started) - install, configure, and run the exporter.
- [CLI](CLI) - command syntax, options, runtime output, and import formats.
- [Generators](Generators) - built-in output formats and generator options.
- [Configuration](Configuration) - generated reference for global CLI settings.

## Deeper References

- [Parsers](Parsers) - how settings models become `SettingsInfoModel` and `FieldInfoModel`.
- [Custom Generators](Custom-Generators) - implement your own generator.
- [Integration Guide](Integration-Guide) - pre-commit, CI, IDE, Makefile, and Docker examples.
- [Troubleshooting](Troubleshooting) - common import, venv, config, and output issues.

## Common Workflow

1. Add `default_settings` and generator blocks to `pyproject.toml`.
2. Run `pydantic-settings-export` or `pse`.
3. Commit the generated files with the settings change.
4. Add the pre-commit hook or CI check if the generated files must stay current.

## Support

- [Issue Tracker](https://github.com/jag-k/pydantic-settings-export/issues)
- [Discussions](https://github.com/jag-k/pydantic-settings-export/discussions)
- [PyPI](https://pypi.org/project/pydantic-settings-export/)
