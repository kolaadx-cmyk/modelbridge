# ModelBridge

**One consistent Python interface for multiple AI providers.**

ModelBridge is an open-source Python toolkit for integrating AI model providers behind a small, predictable API. The project is being developed in public, with an emphasis on clear abstractions, testability, reliable error handling, and beginner-friendly documentation.

> **Project status:** Early development. The public API is not yet stable and provider integrations are not yet implemented.

## Goals

- Provide a small, provider-neutral interface for text generation.
- Keep provider-specific code isolated behind adapters.
- Normalize responses and errors.
- Add retries, streaming, fallback routing, and usage reporting incrementally.
- Make testing possible without live provider credentials.

## Planned providers

- OpenAI
- Anthropic
- Google Gemini

Provider support will be added only when each adapter has tests and documented behavior.

## Development

Python 3.10 or newer is required.

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## Quick start

The public API is under construction. A working usage example will be added when the first client implementation is ready.

## Project principles

1. **No hidden magic:** configuration and provider behavior should be explicit.
2. **Safe by default:** API keys belong in environment variables or a secret manager, never in source control.
3. **Testable:** unit tests should not require paid API access.
4. **Honest compatibility:** supported provider features and limitations will be documented.
5. **Welcoming contributions:** issues and pull requests should have clear guidance.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for the development workflow and contribution guidelines. Please read our [Code of Conduct](CODE_OF_CONDUCT.md) before participating.

## Security

Please do not report security vulnerabilities in public issues. See [SECURITY.md](SECURITY.md).

## License

ModelBridge is released under the MIT License. See [LICENSE](LICENSE).
