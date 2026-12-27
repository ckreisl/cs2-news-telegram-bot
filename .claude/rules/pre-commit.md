---
paths:
  - "**/*.py"
  - "pyproject.toml"
  - ".pre-commit-config.yaml"
---

# Code that passes the pre-commit hooks

`.pre-commit-config.yaml` lists the hooks; ruff and mypy settings live in `pyproject.toml`.

- Start every Python file with `from __future__ import annotations`, and write one import per line. Ruff enforces both.
- Annotate every parameter and return type in `cs2posts/`, `main.py` and `save.py`; mypy rejects untyped definitions there.
- Pass logging values as arguments: `logger.info("Sent %s", post_id)`.
- Use `pathlib` for filesystem paths.
- Fix the cause of a finding. When a suppression is unavoidable, name the code (`# noqa: B008`, `# type: ignore[arg-type]`) and say why in a comment.
- Leave whitespace in `*.json` as it is; the whitespace hooks exclude JSON.
- Keep ruff and mypy at the same version in `.pre-commit-config.yaml` (`rev`) and `pyproject.toml` (`dev` group), so the hooks and `make lint` / `make typecheck` agree.
