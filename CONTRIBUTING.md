# Contributing to ModelBridge

Thank you for considering a contribution.

## Before you start

- Search existing issues and pull requests before opening a new one.
- For a substantial change, open an issue first to discuss the design.
- Keep pull requests focused and explain the problem they solve.
- Do not include real API keys, tokens, or other secrets.

## Local setup

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -e ".[dev]"
```

## Quality checks

Before submitting a pull request, run:

```powershell
pytest
ruff check .
```

Add or update tests for behavior changes. Tests should use mocks or local fixtures rather than requiring paid API access.

## Pull requests

Include:
- A clear description of the change and its motivation.
- Tests and documentation for new behavior.
- Any compatibility impact or known limitation.

By contributing, you agree that your contributions are provided under the project's MIT License.
