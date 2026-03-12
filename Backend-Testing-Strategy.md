This wiki page outlines the comprehensive testing methodology for the Green FinTech BaaS API. The strategy guarantees the mathematical accuracy of the ESG loan engine, the structural integrity of the PostgreSQL schema, and the exact compliance of all REST API boundaries.

The test suite is powered by **Pytest** and relies heavily on environment isolation to ensure tests are deterministic, repeatable, and fast.

---

## 🏗️ Test Directory Architecture

The `tests/` directory is strictly partitioned to separate isolated logic validation from heavy, I/O-bound database testing.

```text
tests/
├── conftest.py          # Global Pytest fixtures (DB sessions, test clients, mock engines)
├── docker/              # Ephemeral compose network & SQL initialization for integration testing
├── fixtures/            # Static JSON payloads (e.g., mock OpenCorporates API responses)
├── integration/         # Tests requiring a live database, cache, or API router
└── unit/                # Pure logic tests (Math, Schema Boundaries, Mocked APIs)

```

---

## 🧩 Unit Testing Strategy (`tests/unit/`)

Unit tests are designed to execute in milliseconds. They strictly forbid live database connections or actual HTTP network calls.

* **Scope:** Mathematical algorithms, Pydantic schema validation boundaries, and isolated service functions.
* **Mocking:** External services (like the OpenCorporates API) are intercepted using `unittest.mock` or `httpx` mock transports. We load static JSON responses from `tests/fixtures/` to guarantee deterministic inputs.
* **Key Targets:**
* `loan_math_test.py`: Asserts that the Margin Ratchet formulas produce the exact required ESG discounts.
* `schema_validation_test.py`: Proves that invalid data types (e.g., negative loan amounts) are caught by Pydantic before reaching the controllers.
* `pdf_service_test.py`: Verifies the ReportLab generator successfully renders binary streams without relying on a live database entity.


---

## 🔗 Integration Testing Strategy (`tests/integration/`)

Integration tests validate that the individual layers of the application (FastAPI Routers -> Services -> SQLAlchemy -> PostgreSQL/Redis) communicate flawlessly.

* **Scope:** Database CRUD operations, cascading delete constraints, caching mechanisms, and HTTP endpoint status codes.
* **Ephemeral Infrastructure:** We utilise `pytest-docker` and the configurations in `tests/docker/` to spin up a blank, isolated PostgreSQL and Redis container specifically for the test session. This ensures tests never pollute local development data.
* **Database Rollbacks:** Tests utilise nested SQLAlchemy transactions. After a test completes, the transaction is rolled back, instantly resetting the database state for the next test without needing to drop and recreate tables.
* **Key Targets:**
* `company_crud_test.py`: Asserts that creating, updating, and hard-deleting entities behaves exactly as expected, including testing the composite unique constraints.
* `api_endpoint_tests/`: Utilises the `FastAPI.testclient` to fire simulated HTTP requests at the routing layer, verifying correct 200, 201, 404, and 422 JSON responses.


---

## 🧪 Fixtures and State Management (`conftest.py`)

To keep test files incredibly clean and DRY (Don't Repeat Yourself), all state setup is centralised in `conftest.py`.

* **`db_session`:** Yields a rollback-enabled asynchronous SQLAlchemy session.
* **`api_client`:** Yields a configured FastAPI `TestClient` that automatically overrides the dependency injection (e.g., replacing the production DB session with the test DB session).
* **`mock_cache`:** Yields a `fakeredis` instance to test Cache-Aside logic without requiring a live Redis container for unit tests.

---

## 🚀 Execution & Automation

The test suite is fully integrated into the local `exec.sh` orchestrator and the GitHub Actions CI/CD pipeline.

**Run the Standard Suite:**

```bash
./exec.sh test

```

**Generate an HTML Coverage Report:**

When prompted by the orchestrator, select "Yes" for coverage. This executes `pytest --cov=src --cov-report=html` and automatically opens a visual line-by-line coverage breakdown in your browser.
When prompted by the orchestrator, select "Yes" for running a given subset of marked test (with pytest markers) or for specifying the files themselves.

*Target:* Maintain **100% Branch Coverage** across all business logic and service layers.
