# AGENTS.md

## Project

Python playground for experimenting with OpenCode agent workflows.

## Commands

- **Lint:** `ruff check`
- **Format:** `ruff format`
- **Run scripts:** `python src/<file>.py`

## Conventions

- Filenames may use French spelling (e.g., `exemple.py` not `example.py`).
- Source code lives in `src/`.
- Python ≥3.10, ruff for linting and formatting.

## Environment

- `.env` sets `VIRTUAL_ENV=.venv` and `PYTHONPATH=.`
- `.venv/`, `.opencode/`, `.ruff_cache/` are gitignored.

## Workflow

- The user owns the project direction; agents should ask clarifying questions rather than assume intent.
