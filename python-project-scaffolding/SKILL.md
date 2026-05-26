---
name: python-project-scaffolding
description: Scaffolds Python projects from scratch. Use when creating a new Python project, initializing a package with uv, setting up CI/CD, or bootstrapping a project that needs testing, linting, and documentation infrastructure from day one.
---

# Python Project Scaffolding

## Overview

Bootstrap a Python project end-to-end using a Q&A-driven workflow: confirm the project name, create the remote repository, initialize the environment with uv, add dev tooling (ruff, mypy, pytest), refine features through Q&A, scaffold tests and CI, implement code, wire up a CLI, and deploy documentation with mkdocs.

## When to Use

- Creating a brand-new Python project or package
- Forking an existing project into a new standalone package
- Bootstrapping a project that needs CI, testing, linting, and docs from day zero
- Any time you need a reproducible project scaffold with uv, ruff, mypy, and pytest

**When NOT to use:** Adding features to an existing project that already has its scaffolding in place.

## The Scaffolding Phases

```
┌──────────────────────────────────────────────────┐
│                                                  │
│  Init ──→ Tooling ──→ Q&A ──→ Test/CI ──→ Code  │
│    │                              │         │    │
│    └──────────────────────────────┴──── CLI ─┘   │
│                                    │             │
│                              Docs + Deploy        │
│                                                  │
└──────────────────────────────────────────────────┘
```

## Phase 1: Init

### 1.1 Confirm Project Name

Ask the user to confirm the project name. The name will be used for:

- The Python package name (underscores replace hyphens)
- The GitHub repository name
- The CLI entry point

### 1.2 Create GitHub Repository

```bash
gh repo create <name> --public --description "<description>" --clone=false
```

- Do NOT include README or License (these are added later)
- Use `--clone=false` so the existing local directory is used
- If the local directory already exists, initialize git and add the remote:

```bash
git init
git remote add origin https://github.com/<user>/<name>.git
```

### 1.3 Set Up pre-commit

```bash
uv tool install pre-commit
```

Create `.pre-commit-config.yaml` with:

- Basic hooks: trailing-whitespace, end-of-file-fixer, check-yaml, check-toml, check-added-large-files
- Ruff: lint and format (use `astral-sh/ruff-pre-commit`)
- mypy: local hook with `entry: uv run mypy`

## Phase 2: Tooling

### 2.1 Initialize with uv

```bash
uv init --package --no-readme
```

This creates `pyproject.toml`, `src/<package>/`, and `.python-version`.

### 2.2 Add Core Dependencies

```bash
uv add <core-dependency>
# If the project needs documentation scaffolding:
uv add mkdocs-template mkdocs-material
```

### 2.3 Add Dev Tooling

```bash
uv add --dev ruff mypy pytest
```

### 2.4 Configure Tools in pyproject.toml

```toml
[tool.ruff]
target-version = "py310"
line-length = 100
exclude = [".venv", ".git", "__pycache__", "build", "dist"]

[tool.ruff.lint]
select = ["E", "W", "F", "I", "B", "C4", "UP"]

[tool.mypy]
python_version = "3.10"
strict = true
show_error_codes = true

[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "-v --tb=short"
```

## Phase 3: Q&A and Feature Design

Use structured Q&A to refine the project's scope:

- **Configuration presets** — what template configurations are needed?
- **Theme/palette** — what visual customization options?
- **Deployment target** — GitHub Pages, Netlify, self-hosted?

Document the answers in `README.md` before writing any implementation code.

## Phase 4: Tests and CI

### 4.1 Test Skeleton

Create `tests/__init__.py` and `tests/test_<module>.py`:

```python
from __future__ import annotations

import pytest
from click.testing import CliRunner

from my_package.cli import main


@pytest.fixture
def runner() -> CliRunner:
    return CliRunner()


def test_main_help(runner: CliRunner) -> None:
    result = runner.invoke(main, ["--help"])
    assert result.exit_code == 0
```

Write tests BEFORE implementation (TDD principle). Tests define the expected behavior.

### 4.2 CI Workflow

Create `.github/workflows/ci.yml` with three jobs:

- **lint**: ruff check + ruff format --check
- **typecheck**: mypy src tests
- **test**: pytest on matrix of Python versions (3.10, 3.11, 3.12, 3.13)

```yaml
name: CI
on:
  push:
    branches: [master, main]
  pull_request:
    branches: [master, main]
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ["3.10", "3.11", "3.12", "3.13"]
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v5
      - run: uv sync
      - run: uv run pytest
```

### 4.3 Verification Gate

After tests and CI are set up, verify everything passes:

```bash
uv run ruff check . && uv run ruff format --check . && uv run mypy src tests && uv run pytest
```

The project must be clean before moving to implementation.

## Phase 5: Implementation

### 5.1 Project Structure

```
src/<package>/
├── __init__.py       # Version export
├── cli.py            # Click CLI entry point
├── <module>/         # Feature modules
│   ├── __init__.py
│   └── <module>.py
└── deploy/
    ├── __init__.py
    └── <target>.py
```

### 5.2 CLI with Click

Wire up the program through a Click CLI:

```python
@click.group()
def main() -> None:
    """Project description."""

@main.command()
def subcommand() -> None:
    """Subcommand description."""
```

Map `[project.scripts]` in `pyproject.toml` to the CLI entry point.

## Phase 6: Documentation and Deployment

### 6.1 Scaffold Docs with mkdocs-template

Use `mkdocs-template` to generate the documentation site with a pre-configured palette and layout:

```bash
pip install mkdocs-template
mkdocs-template init docs --preset basic --palette rice --full-width --sidebar-collapsed
```

Available presets:

| Preset | Description |
|--------|-------------|
| `basic` | Minimal single-page docs |
| `project` | Full project docs with guides, reference, changelog |
| `api` | API reference documentation structure |

Preview the docs before committing:

```bash
cd docs && mkdocs serve
```

Or preview a palette and layout without creating a project:

```bash
mkdocs-template preview --palette rice
```

### 6.2 Customize Content

After scaffolding, populate the generated files:

- `docs/index.md` — landing page
- `docs/guide/` — usage guides
- `docs/changelog.md` — version history

The `mkdocs.yml` generated by `mkdocs-template` comes pre-configured with material theme, palette, layout options, and markdown extensions.

### 6.3 Docs Deployment Workflow

Create `.github/workflows/docs.yml` for automatic GitHub Pages deployment:

```yaml
name: docs
on:
  push:
    branches: [master, main]
permissions:
  contents: read
  pages: write
  id-token: write
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v5
      - run: uv sync
      - run: uv run mkdocs build
      - uses: actions/configure-pages@v4
      - uses: actions/upload-pages-artifact@v3
        with:
          path: site
      - uses: actions/deploy-pages@v4
```

## Development Makefile

```makefile
.PHONY: test lint typecheck check ci

test:
	uv run pytest

lint:
	uv run ruff check .
	uv run ruff format --check .

typecheck:
	uv run mypy src tests

check: lint typecheck test
```

## Phase Checklist

After completing all phases, verify:

- [ ] Project name confirmed and GitHub repo created
- [ ] pre-commit configured with ruff and mypy
- [ ] uv project initialized with core and dev dependencies
- [ ] ruff, mypy, pytest configured in pyproject.toml
- [ ] README.md captures feature scope from Q&A
- [ ] Test skeleton created and 10+ tests passing
- [ ] CI workflow (ruff + mypy + pytest matrix) present
- [ ] Source code implements the agreed features
- [ ] CLI tested end-to-end via Click's CliRunner
- [ ] Docs scaffolded with `mkdocs-template init` and content populated
- [ ] mkdocs site builds and serves without errors
- [ ] Docs auto-deploy workflow configured
- [ ] `make check` passes: lint + typecheck + test all green

## Verification

Run before considering the scaffold complete:

```bash
make check                    # ruff + mypy + pytest
uv run mkdocs build           # docs build cleanly
```

## Common Pitfalls

| Pitfall | Fix |
|---------|-----|
| Package name has a hyphen | uv auto-converts to underscores for the Python package |
| ROS PYTHONPATH interferes with pytest | Run `env -u PYTHONPATH uv run pytest` or use Makefile |
| pre-commit mypy hook version mismatch | Use `repo: local` with `entry: uv run mypy` |
| mkdocs theme not found | `uv add mkdocs-material` |
| Tests pass but CI fails | Ensure `astral-sh/setup-uv@v5` action is in the workflow |
