# Template Python

A GitHub template for Python projects, and a small package that projects made from it install.
[python-template-server](https://github.com/javidahmed64592/python-template-server) and the apps built on it use its logging, documentation settings and CI commands from `main`, so **changes here reach them the next time their lock files are updated.**

## Layout

- `template_python/logging_setup.py` - Console and rotating file logging
- `template_python/models.py` - `SphinxConfig`, which each project's `docs/source/conf.py` uses
- `template_python/workflows.py` - Reads the name and version from `pyproject.toml` and `uv.lock`
- `template_python/constants.py` - Logging format and Sphinx settings
- `docs/` - Sphinx documentation, published to GitHub Pages

The `ci-pyproject-version`, `ci-pyproject-name` and `ci-uv-lock-version` commands are called by [actions-template-python](https://github.com/javidahmed64592/actions-template-python). Renaming them breaks CI in every project.

## Commands

```sh
uv sync --all-extras             # Install dependencies
uv run -m pytest                 # Run tests with coverage (minimum 95%)
uv run -m ty check .             # Type checking
uv run -m ruff check .           # Linting
uv run -m ruff format .          # Formatting
uv run bandit -r template_python/  # Security check
uv run pip-audit                 # Check dependencies for known vulnerabilities
```

## Conventions

- Use `uv` for everything, never `pip`.
- Docstrings on everything, including modules and tests, with `:param type name:` fields. Type hints everywhere.
- Tool settings are all in `pyproject.toml`. Copy changes to the projects made from this template, which have their own copies.
- The version must match in `pyproject.toml` and `uv.lock`.
