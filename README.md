# Python Project Templates

A collection of minimal, production-ready Python project starters. Each
template is an independent, self-contained repository — copy the contents of
the relevant subdirectory into a new repository root and start building.

## Available templates

| Template | Description | Framework |
|---|---|---|
| [`api/`](./api/) | Async HTTP REST API | FastAPI 0.115, Python 3.13 |
| [`library/`](./library/) | Publishable PyPI package | hatchling + uv |

## What every template shares

Both templates use the same conventions so patterns learned in one apply to
the other:

| Concern | Choice |
|---|---|
| Language | Python 3.13 |
| Package manager | uv (replaces pip, virtualenv, pip-tools) |
| Dev environment | devenv (Nix-based, reproducible) |
| Git hooks | `ripsecrets` + `no-commit-to-branch` + format/lint/strlint (pre-commit) + typecheck/test (pre-push) |
| Formatting | ruff format |
| Linting | ruff check + complexipy |
| Type checking | basedpyright |
| Structural linting | ast-grep (org-wide rules via `quality-gate`) |
| Tests | pytest + pytest-cov |
| CI | GitHub Actions → `prefeitura-rio/actions/quality-gate@master` |

## CI pipeline structure

Every template ships an identical `.github/workflows/quality-gate.yaml` with five jobs:

```
format ──┐
lint   ──┤
strlint──┼──> test
typecheck┘
```

The four checks run in parallel. `test` runs only after all four pass. This
keeps feedback fast: a formatting error does not block linting, and tests only
run on code that has already passed static analysis.

Each job runs these tools, and the devenv task of the same name (`app:<job>`)
runs the same ones locally:

| Job | Runs |
|---|---|
| `format` | ruff format (check only) |
| `lint` | ruff check, complexipy (cognitive complexity, at most 15 per function) |
| `strlint` | ast-grep |
| `typecheck` | basedpyright |
| `test` | pytest with coverage |

The git hooks run the same tasks: `format`, `lint` and `strlint` before each
commit, `typecheck` and `test` before each push.

The `api/` template additionally ships `.github/workflows/sast.yaml` — security
scanning (opengrep, grype/SBOM, checkov, SonarQube) via the org reusable
workflow `prefeitura-rio/actions/.github/workflows/sast.yml`. See
[api/README.md](./api/README.md) for the required secrets and variables.

## Combining templates in one repository

If this template is placed under a subdirectory of a larger repository, its
nested `.github/workflows/` directory is not executed by GitHub. Define one
workflow at the repository root and call
`prefeitura-rio/actions/.github/workflows/quality-gate.yml@master` with an
explicit project name and `working-directory` for each project. Project names
are arbitrary; `api` and `library` are conventions, not an allowlist.
Because one Git repository has one effective hook set, combined repositories
must also define one root devenv configuration with project-qualified tasks;
nested template devenv shells must not compete to install hooks.

## How to use a template

Copy the desired template subdirectory into a new, empty repository and run its
bootstrap script. For example:

```bash
cp -r python-projects-template/api/. my-new-api/
cd my-new-api
bash scripts/bootstrap.sh
```

The script prompts for the project name, derives Python package names where
needed, performs the renames and substitutions, installs the development
environment, and trusts the project automatically. Open a **new terminal** after
the script finishes.

Follow the template-specific README for verification commands.

## Template-specific docs

Each template contains its own `README.md` with detailed usage instructions,
stack choices, and testing guidance:

- [api/README.md](./api/README.md)
- [library/README.md](./library/README.md)
