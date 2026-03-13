This guide details the testing architecture for the Green FinTech BaaS platform. Our testing philosophy relies on **environment isolation** and **deterministic execution**. By leveraging `pytest`, `pytest-asyncio`, and `pytest-docker`, we ensure that tests run in milliseconds without polluting local development databases, while still providing 100% branch coverage confidence.

---
## 📂 Test Directory Architecture

The `tests/` directory is strictly partitioned to separate pure logic validation from heavy, I/O-bound database testing.

* **`tests/conftest.py`:** The heart of the testing suite. Contains global fixtures, database transaction managers, dependency overrides, and the authenticated `httpx.AsyncClient`.
* **`tests/docker/`:** Contains the `compose.yaml` and `init-test-db.sql` files used exclusively by `pytest-docker` to spin up ephemeral PostgreSQL instances for integration testing.
* **`tests/fixtures/`:** Static JSON files (e.g., `opencorporates_tesco.json`, `metrics.json`) used to deterministically mock external API responses and seed the test database.
* **`tests/unit/`:** Lightning-fast tests that execute in isolation. These test mathematical algorithms, Pydantic boundaries, and standalone services by aggressively mocking external dependencies and the database.
* **`tests/integration/`:** End-to-end service and router tests. These require the ephemeral Docker database and test the full CRUD lifecycle, database constraints, caching logic, and HTTP endpoint responses.

---

## ⚙️ The Engine Room: `conftest.py`

To keep individual test files DRY (Don't Repeat Yourself), complex state management is handled automatically by Pytest fixtures.

### 1. Ephemeral Databases (`pytest-docker`)

When integration tests run, Pytest automatically boots a temporary PostgreSQL container via the `docker_compose_file` fixture. The `test_db_url` fixture actively polls the container until PostgreSQL is responsive before allowing tests to proceed.

### 2. Transactional Rollbacks (`db_session`)

To prevent tests from mutating each other's state, the `db_session` fixture uses a "Scope-Fixing" engine.

* It opens a database connection and begins a transaction.
* The test runs and executes its assertions.
* The fixture then forces a `transaction.rollback()`, instantly reverting the database to a pristine state for the next test without needing to drop and recreate tables.

### 3. Authenticated ASGI Client (`async_client`)

We bypass the need for a live Uvicorn server during testing by using `ASGITransport`. This bridges HTTP requests directly to the FastAPI app instance.

* **Security Injection:** The client automatically injects the `X-API-Key` header into every request, allowing tests to bypass the security perimeter unless explicitly testing authentication failures.
* **Cache Mocking:** It automatically overrides the `get_redis_client` dependency with an `AsyncMock`, simulating cache misses by default so database logic is thoroughly tested.

---

## 🏷️ Test Categories (Markers)

We use custom Pytest markers (defined in `pyproject.toml`) to categorise tests. This allows developers to run specific subsets of the suite depending on what they are working on.

* `@pytest.mark.unit`: Fast tests with no external dependencies or live databases.
* `@pytest.mark.integration`: Slower tests that require the Docker test database.
* `@pytest.mark.crud`: Tests verifying SQLAlchemy state mutations and constraints.
* `@pytest.mark.api`: Tests targeting FastAPI routing, HTTP status codes, and JSON responses.
* `@pytest.mark.auth`: Tests specifically verifying the `X-API-Key` security perimeter.

---

## 🚀 Execution Guide

The `exec.sh` orchestrator abstracts the complexity of running the test suite, generating coverage reports, and cleaning up orphaned containers.

### Option A: Interactive E2E Testing (Recommended)

This runs the full suite and interactively asks if you want to generate an HTML branch coverage report.

```bash
./exec.sh test

```

* **What happens:** It ensures conflicting ports are free, wipes any lingering test containers, runs the suite, and (if selected) opens a line-by-line coverage breakdown in your browser (`htmlcov/index.html`).

### Option B: Targeted Execution via `uv`

For rapid feedback during active development, you can bypass the orchestrator and use `uv` directly to run specific markers.

**Run only unit tests (Lightning fast):**

```bash
uv run pytest -m unit

```

**Run only authentication tests:**

```bash
uv run pytest -m auth

```

**Run tests matching a specific string:**

```bash
uv run pytest -k "simulate_loan"

```