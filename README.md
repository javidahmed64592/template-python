[![Python](https://img.shields.io/badge/Python-3.13-3776AB.svg?style=flat&logo=python&logoColor=ffd343)](https://docs.python.org/3.13/)
[![CI](https://img.shields.io/github/actions/workflow/status/javidahmed64592/template-python/ci.yml?branch=main&style=flat-square&label=CI&logo=github)](https://github.com/javidahmed64592/template-python/actions/workflows/ci.yml)
[![Build](https://img.shields.io/github/actions/workflow/status/javidahmed64592/template-python/build.yml?branch=main&style=flat-square&label=Build&logo=github)](https://github.com/javidahmed64592/template-python/actions/workflows/build.yml)
[![Docs](https://img.shields.io/github/actions/workflow/status/javidahmed64592/template-python/docs.yml?branch=main&style=flat-square&label=Docs&logo=github)](https://github.com/javidahmed64592/template-python/actions/workflows/docs.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

<!-- omit from toc -->
# Template Python Repository
This repository can be used as a template for a Python application.

<!-- omit from toc -->
## Table of Contents
- [Implementation Guide](#implementation-guide)
- [License](#license)

## Implementation Guide

Projects made from this template install it as a package, for its logging, documentation settings and CI commands. They don't keep their own copy of `template_python/`.

1. Select **Use this template** on GitHub, and clone the new repository.
2. Rename `template_python/` to your package's name, such as `my_project/`. Delete the modules in it and their tests in `tests/`, and keep an `__init__.py` with a docstring.
3. In `pyproject.toml`:
   - Change `name`, `version`, `description` and the `repository` and `documentation` links.
   - Replace `pydantic` and `pyhere` in `dependencies` with `"template-python @ git+https://github.com/javidahmed64592/template-python.git"`.
   - Replace the `dev` and `docs` lists with `template-python[dev]` and `template-python[docs]` from the same link.
   - Delete the `ci-*` commands from `[project.scripts]`. The CI uses the ones that come with `template-python`.
   - Change `template_python` to your package's name in `[tool.hatch.build]` and `[tool.coverage.run]`.
4. In `docs/source/index.rst`, change `template_python` under `autosummary` to your package's name. Leave `docs/source/conf.py` as it is: it reads your project's details from `pyproject.toml`.
5. Run `uv sync --all-extras` to make a new `uv.lock`. The version in it must match `pyproject.toml`, or CI fails.
6. Run `uv run -m pytest`, `uv run -m ty check .` and `uv run -m ruff check .` to check the changes. Coverage must stay at 95% or more.
7. Replace this README, and change the repository name in its badges.
8. Update `CLAUDE.md` and `docs/source/smg.rst` to describe your project.
9. On GitHub, select **Settings > Pages > Source: GitHub Actions** to publish the documentation.

To get changes to `template-python` later, run `uv lock --upgrade-package template-python`.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
