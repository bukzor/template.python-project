--- # workaround: anthropics/claude-code#13003
requires:
    - Skill(llm-kb)
git-caution: personal
---

# Claude Setup Instructions

This repository is both:

1. A copier template for creating Python projects
2. A working instance of itself (dogfooding) for development and testing

## Knowledge bases

Structured `.kb/` knowledge lives here (pattern: `Skill(llm-kb)`; validate edits
with `llm.kb-validate` before committing):

- `discourse.kb/` — the **descriptive** design record (what's true / what
  follows), per `Skill(llm-discourse-graph)`: architecture decisions and the
  reasoning behind them.
- `docs/dev/design/` + `docs/dev/technical-policy.kb/` — the **normative**
  design tower (goals, and the design rules that constrain them), per
  `Skill(llm-design-kb)`.

Each scope's own `CLAUDE.md` governs what belongs there.

## Quick Start

For template development:

```bash
# Load .envrc: .venv/bin on PATH, basedpyright selected
direnv allow

# Install development dependencies
uv sync

# Install pre-commit hooks
pre-commit install

# Test the setup
pre-commit run --all-files

# Run acceptance tests
./lib/ci/acceptance-test
```

## Development Commands

- **Format code**: `black .`
- **Type check**: `pyright`
- **Run pre-commit**: `pre-commit run`
- **Install package in dev mode**: `uv pip install -e .`

## Features Included

- ✅ **basedpyright** in `all` mode for type checking
- ✅ **Black** for code formatting
- ✅ **Pre-commit hooks** running the venv's tools, for consistent tooling
- ✅ **direnv** support with `.envrc`
- ✅ **Minimal gitignore** with only build products
- ✅ **Python 3.13+** requirement

## Template Development

The template source files live in `copier-template/`. Changes there will affect
newly generated projects. This repository's root files are a generated instance
for testing the template output (dogfooding).

To modify the template, edit files in `copier-template/` and test with:

```bash
./lib/ci/copier
```

## Pre-commit Hooks

The template includes local pre-commit hooks that run the tools in `.venv`, so
pre-commit and your shell always agree on versions:

- **black**: Auto-formats Python code
- **pyright**: Type checking (runs on whole repo for thorough checking)

Both hooks will run before every commit to maintain code quality.
