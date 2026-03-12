# Site Architecture & System Design

This wiki page provides a comprehensive deep-dive into the architectural decisions, design patterns, and structural layout of the Green FinTech Banking-as-a-Service (BaaS) platform.

The system is engineered around **Domain-Driven Design (DDD)** principles and the **Separation of Concerns (SoC)**, ensuring that HTTP routing, core business logic, and database persistence are strictly isolated. This modularity guarantees that the platform remains highly testable, scalable, and resilient.

---

## 🗺️ High-Level System Architecture

The BaaS platform operates as a containerised backend utilizing a highly asynchronous, non-blocking I/O model.

```mermaid
graph TD
    Client([Client / Swagger UI]) -->|HTTP REST + X-API-Key| Auth{API Gateway / Auth}
    Auth -->|Valid Key| API[FastAPI Entrypoint]
    Auth -->|Invalid Key| 401([401 Unauthorized])
    
    subgraph Containerized Infrastructure
    subgraph Containerized Infrastructure
        API -->|Cache-Aside | Cache[(Redis Cache)]
        API -->|Async Session| DB[(PostgreSQL 18)]

        subgraph Application Core
            API -->|Delegates| Services[Service Layer]
            Services -.->|ORM Models| DB

            subgraph Service Modules
                Services --> CompanySvc[Company Service]
                Services --> ESG_Svc[ESG Metric Service]
                Services --> MathEngine[Loan Math Engine]
                Services --> PDFSvc[ReportLab Generator]
            end
        end
    end

    CompanySvc -->|Live Entity Verification| External[OpenCorporates API]
    MathEngine -.->|Static Baselines| MacroData[UK Gov Emissions & Grid Data]

```

---

## 🏗️ Architectural Layers

The codebase within `src/app/` is strictly divided into functional layers to prevent "spaghetti code" and tightly coupled logic.

### 1. The Presentation / Network Layer (`src/app/api/`)

This layer is solely responsible for handling incoming HTTP requests, enforcing network boundaries, and returning HTTP responses.

* **FastAPI Routers:** Files like `v1/endpoints/companies.py` define the endpoints. They do *not* contain mathematical logic or complex database queries.
* **Pydantic Schemas (`src/app/schemas/`):** Act as the strict boundary between the outside world and the internal system. They validate incoming JSON payloads and serialize outgoing SQLAlchemy models, preventing SQL injection and data malformation.

### 2. The Service / Business Logic Layer (`src/app/services/`)

This is the "brain" of the application. The HTTP routers delegate all complex tasks to these dedicated service classes.

* **`loan_simulation_service.py`:** Executes the core mathematical Margin Ratchet calculation.
* **`opencorporates_service.py`:** Manages the external HTTP requests to the OpenCorporates REST API, handling timeouts and fallback logic.
* **`pdf_service.py`:** Operates entirely independently of the database to format and render binary PDF streams.

### 3. The Data Access Layer (`src/app/models/` & `src/app/database/`)

This layer handles all state persistence.

* **SQLAlchemy 2.0 ORM:** Files in `models/` map Python classes directly to PostgreSQL tables.
* **Asyncpg:** The system uses the asynchronous `asyncpg` driver to ensure the FastAPI event loop is never blocked while waiting for disk I/O.

### 4. The Caching Tier (`src/app/core/redis.py`)

To achieve sub-10ms response times for heavy computational endpoints (like PDF rendering or bulk CSV exports), the system implements a **Cache-Aside Pattern**.

* Read-heavy endpoints check Redis first. If a "Cache Miss" occurs, the system queries PostgreSQL, computes the result, stores it in Redis, and returns the response.
* Write-heavy endpoints (POST, PATCH, DELETE) automatically trigger targeted Cache Invalidations (e.g., purging `companies:list:*`) to prevent stale data.

---

## 📂 Annotated Directory Structure

The repository is organized to separate infrastructure tooling from application logic and testing suites.

```text
📦 green-fintech-baas
 ┣ 📂 .github/           # CI/CD Workflows (Testing, Security, Releases)
 ┣ 📂 alembic/           # Database migration engine (Schema state management)
 ┃ ┗ 📂 versions/        # Version-controlled SQL deltas
 ┣ 📂 data/              # Static seed datasets (UK Gov / OWID CSV and Excel files)
 ┣ 📂 out/               # Local artifact generation directory (PDFs, CSVs)
 ┣ 📂 scripts/           # Decomposed DevOps orchestration shell scripts
 ┃ ┣ 📜 api-helper.sh    # FastAPI container and CRUD demo logic
 ┃ ┣ 📜 pg-helper.sh     # Postgres, seeding, and Alembic lifecycle
 ┃ ┣ 📜 rd-helper.sh     # Redis cache inspection and flushing
 ┃ ┗ 📜 seed_db.py       # Asynchronous database population script
 ┣ 📂 src/
 ┃ ┗ 📂 app/             # Core Application Codebase
 ┃   ┣ 📂 api/           # HTTP Routing, Endpoints, and Dependencies
 ┃   ┣ 📂 core/          # App-wide singletons (Config, Logger, Redis connection)
 ┃   ┣ 📂 database/      # SQLAlchemy session factories
 ┃   ┣ 📂 models/        # ORM Table Definitions
 ┃   ┣ 📂 schemas/       # Pydantic Input/Output Validation
 ┃   ┗ 📂 services/      # Isolated Business Logic & Math Engines
 ┣ 📂 tests/             # Pytest Suite
 ┃ ┣ 📂 docker/          # Ephemeral compose network for isolated test DBs
 ┃ ┣ 📂 fixtures/        # Static mock JSON payloads to ensure deterministic testing
 ┃ ┣ 📂 integration/     # End-to-End API Router and Service tests
 ┃ ┗ 📂 unit/            # Isolated logic tests (Math equations, Schema boundaries)
 ┣ 📜 compose.yaml       # Master local infrastructure network definition
 ┣ 📜 exec.sh            # The primary developer CLI entrypoint
 ┣ 📜 pyproject.toml     # Project metadata and tool configuration (Ruff, Pytest)
 ┗ 📜 uv.lock            # Deterministic Rust-based dependency lockfile

```

---

## ⚙️ DevOps & Automation Architecture

The platform relies on a "shift-left" automation strategy to catch bugs and formatting errors before code is ever executed.

1. **Pre-commit Hooks:** Enforced locally via `uv`. Before any commit is allowed, `ruff` strictly checks PEP-8 compliance and `mypy` enforces static type hints.
2. **Containerization (`Dockerfile`):** A multi-stage Docker build process ensures the final `green-fintech-api` image contains only the compiled Python runtime and necessary dependencies, discarding build tools to minimize the attack surface.
3. **Continuous Integration (`.github/workflows/`):**
* **`ci.yaml`:** Runs the full Pytest suite against a matrix of environments on every push.
* **`security.yaml`:** Scans for hardcoded secrets, outdated dependencies (via Dependabot), and known vulnerabilities.
* **`release.yaml`:** Automates semantic versioning and artifact generation upon merging to the main branch.