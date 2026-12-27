---
name: pre-commit
description: Run this repo's pre-commit hooks and fix what they report. Use before committing or finishing a code change, when a hook or the CI lint step fails, or when adding or upgrading a hook.
---

# Pre-commit

## Run and fix

1. Stage any new files that belong to the change with `git add <file>`. `--all-files` covers only files git tracks, so an unstaged new file is skipped silently.
2. Run `make pre-commit`. For one hook, run `uv run pre-commit run <hook-id> --all-files`.
3. Fix what failed:
   - **Files were modified by this hook** (`ruff-check`, `ruff-format`, `end-of-file-fixer`, `trailing-whitespace`): the fix is already applied. Review it with `git diff`.
   - **ruff-check** with remaining findings: `uv run ruff rule <CODE>` explains a rule.
   - **mypy**: correct the types. `make typecheck` reruns it, and also covers `tests/fakes.py`, which the hook skips.
   - **actionlint**, **check-yaml**: edit the reported workflow or YAML file.
4. Repeat from step 2 until every hook reports `Passed` or `Skipped` in a single run. Then run `make test` if any Python changed.

Commit with the hooks enabled. If a hook cannot pass, report its output to the user rather than using `--no-verify`.

If hooks do not run on `git commit`, install them with `uv run pre-commit install`.

## Change the hook config

- **Upgrade ruff or mypy**: set the same version in `rev` in `.pre-commit-config.yaml` and in the `dev` group of `pyproject.toml`, then run `make lock`.
- **Change ruff or mypy settings**: edit `pyproject.toml`, which the hooks and `make` targets share.
- **New typed runtime dependency**: add it to the mypy hook's `additional_dependencies`. The hook runs in an isolated environment, and `ignore_missing_imports` turns a missing package into `Any` without an error.

Finish by running the steps above, since a config change can surface findings in untouched files.
