# Project Guidelines

## Overview

Telegram bot that delivers Counter-Strike 2 news, updates, and external announcements by crawling the Steam Web API. Built with `python-telegram-bot`, `aiosqlite`, `httpx`, `bbcode`, and `beautifulsoup4`.

## Code Style

- Python 3.14 (runtime & Docker); use 3.14 syntax
- Always include `from __future__ import annotations` as the first import
- One import per line, sorted by ruff (stdlib → third-party → local)
- Linting and formatting via `ruff`, type checking via `mypy`, all configured in `pyproject.toml`; line length is not a lint error
- Use type hints on all function signatures and return types
- Naming: `PascalCase` classes, `snake_case` functions/methods, `UPPER_SNAKE_CASE` constants/enum values
- Prefix private attributes with a single underscore (`_attribute`), expose via `@property`
- Define interfaces as `typing.Protocol` (e.g., `ChatRepository`, `Parser`, `Sendable`, `Clock`); use an abstract base class only when implementations share code (e.g., `Extractor`)
- Prefer module-level functions over `@staticmethod`

## Design Principles

- **SOLID**: Follow Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, and Dependency Inversion principles
- **Layered architecture**: Separate data layer (`db/`, `dto/`, `crawler.py`), business logic (`feed.py`, `parser/`, `content/`), and presentation (`bot/`, `msg/`). Keep layers decoupled — business logic must not depend on bot framework specifics.
- **Readability over cleverness**: Prefer clear, well-named public methods over deeply nested private helpers. Minimize private functions — extract logic into dedicated classes or modules instead.
- **Testability**: Design classes and functions so they can be tested in isolation. Inject dependencies rather than hard-coding them. Every new feature or bug fix should include corresponding tests.
- **Security**: Validate and sanitize all external inputs (user commands, API responses). Never log or expose secrets. Follow OWASP best practices for input handling.

## Architecture

- **`main.py`** — Entry point and composition root: `create_bot()` chooses every concrete dependency
- **`cs2posts/settings.py`** — Frozen `Settings` dataclass, validated from environment variables / `.env` by `Settings.from_env()`
- **`cs2posts/bot/`** — Command handlers (`cs2.py`), crawl-and-broadcast (`notifier.py`), delivery to chats (`messenger.py`), startup (`bootstrap.py`), options menu, spam protection, backups, heartbeat (presentation layer)
- **`cs2posts/crawler.py`** — Async Steam API client (data access layer)
- **`cs2posts/feed.py`** — `PostFeed`: parses the API response and selects posts by type: NEWS, UPDATE, EXTERNAL (business logic layer)
- **`cs2posts/db/`** — Repository protocols (`repository.py`) and their SQLite implementations using raw SQL via `aiosqlite`, no ORM (data access layer)
- **`cs2posts/dto/`** — Data transfer objects (`Post`, `Chat`), built with `from_dict()` (data layer)
- **`cs2posts/msg/`** — Telegram message construction and sending (presentation layer)
- **`cs2posts/parser/`** — BBCode/HTML to Telegram HTML conversion pipeline (business logic layer)
- **`cs2posts/content/`** — Rich content extraction: text, images, carousels, video, YouTube (business logic layer)
- **`cs2posts/http.py`** — Shared pooled client for blocking HTTP calls
- **`cs2posts/healthcheck.py`** — Container health check; fails when the bot's heartbeat file goes stale

Key patterns:
- Create messages with `await create_message(post)`; a new post type is registered in `MESSAGE_BY_POST_TYPE` in `cs2posts/msg/factory.py`
- Apply `@spam_protected` to command handlers
- Keep the event loop free: I/O is `async/await`, and blocking calls go through `asyncio.to_thread()`
- Long messages (>4096 chars) are split at newline boundaries by `split_text()`
- Raise the exceptions in `cs2posts/exceptions.py` for expected failures
- Use timezone-aware UTC datetimes; inject a `Clock` where logic depends on the current time

## Build and Test

[uv](https://docs.astral.sh/uv/) manages the environment. `make help` lists every target.

```bash
make sync        # Install dependencies (runtime + dev)
make test        # Run tests
make test-cov    # Run tests with coverage
make lint        # ruff lint + format check
make format      # Apply ruff fixes and formatting
make typecheck   # mypy
make pre-commit  # Run all pre-commit hooks
make run         # Run bot locally (requires .env with TELEGRAM_TOKEN)
```

To change dependencies, edit `pyproject.toml` and run `make lock`.

## Conventions

- Tests live in `tests/`, mirroring the package layout, using `pytest` + `pytest-asyncio` in strict mode: mark async tests with `@pytest.mark.asyncio` and async fixtures with `@pytest_asyncio.fixture`.
- Reuse the fixtures in `tests/conftest.py` (`make_post`, `make_chat`, `settings`, `clock`) and the test doubles in `tests/fakes.py` before adding mocks.
- Tests cannot reach the network. Use the `http_response` fixture for URL checks, or `httpx.MockTransport` for the crawler.
- CI runs the pre-commit hooks, the tests, and a Docker image build on GitHub Actions — see `.github/workflows/ci.yml`.
