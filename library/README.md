# Python Library Template

A minimal, production-ready Python library starter for packages published to
PyPI. Copy the contents of this directory into a new repository root and start
building.

## Stack

| Concern | Choice |
|---|---|
| Language | Python 3.13 |
| Package manager | uv |
| Build backend | hatchling (PEP 517-compliant) |
| Dev environment | devenv (Nix-based, reproducible) |
| Git hooks | `ripsecrets` + `no-commit-to-branch` + format/lint/strlint (pre-commit) + typecheck/test (pre-push) |
| Formatting | ruff format |
| Linting | ruff check + complexipy |
| Type checking | basedpyright |
| Tests | pytest + pytest-cov |
| CI | GitHub Actions → `prefeitura-rio/actions/quality-gate@master` |

## Project structure

```
src/my_library/
├── __init__.py   # Re-exports the public API surface
└── example.py    # Placeholder: replace with actual code
tests/
└── test_example.py
```

The source code lives under `src/my_library/` (the "src layout"). This
prevents Python from accidentally importing from the project root rather than
the installed package, which avoids subtle import bugs during testing.

## How to use

Copy this directory into a new, empty repository and run the bootstrap script:

```bash
cp -r python-projects-template/library/. my-library/
cd my-library
bash scripts/bootstrap.sh
```

The script prompts for the project name, derives the Python package name, renames
`src/my_library/`, rewrites the `my_library` imports in `src/` and `tests/`,
updates the Hatch package path, project metadata, and the `uv.lock` project
entry, installs the development environment, and trusts the project
automatically. Open a **new terminal** after the script finishes.

Verify everything works:

```bash
devenv tasks run app:test
devenv tasks run app:lint:check
devenv tasks run app:format:check
```

## Running quality checks locally

Each devenv task runs the same tools as the CI job of the same name. Run them
with `devenv tasks run`:

```bash
devenv tasks run app:format           # ruff format .
devenv tasks run app:format:check     # ruff format --check .
devenv tasks run app:lint             # ruff check --fix + complexipy
devenv tasks run app:lint:check       # ruff check + complexipy
devenv tasks run app:strlint           # ast-grep scan
devenv tasks run app:typecheck         # basedpyright
devenv tasks run app:test              # pytest
```

## Publishing to PyPI

Build a distribution:
```bash
uv build
```

This produces `dist/my_library-0.1.0.tar.gz` and
`dist/my_library-0.1.0-py3-none-any.whl`.

Publish:
```bash
uv publish
```

You will be prompted for your PyPI token. Set `UV_PUBLISH_TOKEN` to skip the
prompt in CI.

## Adding dependencies

Runtime dependency (shipped with the library):
```bash
uv add requests
```

Development-only dependency (not published to PyPI):
```bash
uv add --group dev pytest-mock
```

## CI pipeline

Five jobs run on every push and pull request to `main`:

```
format ──┐
lint   ──┤
strlint──┼──> test
typecheck┘
```

`format`, `lint`, `strlint`, and `typecheck` run in parallel. `test` runs
only after all four pass. `format` runs ruff format, `lint` runs ruff check and
complexipy, `strlint` runs ast-grep, `typecheck` runs basedpyright and `test`
runs pytest with coverage.

`complexipy` fails a function whose cognitive complexity is above 15. The git
hooks run the same tasks: `format`, `lint` and `strlint` before each commit,
`typecheck` and `test` before each push.
