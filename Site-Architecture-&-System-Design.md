The Green FinTech BaaS Simulator is built on a modern, asynchronous Python stack (`FastAPI`, `SQLAlchemy 2.0`, `asyncpg`). It strictly adheres to a **Separation of Concerns** philosophy, utilizing a layered architecture to isolate network I/O, business logic, and database persistence.

---

## 1. High-Level Component Architecture

The system is divided into four primary logical layers:

1. **Presentation / API Layer (`routers`)**: Handles HTTP requests, enforces payload constraints via Pydantic, and routes valid data to the Service Layer.
2. **Business Logic / Service Layer (`services`)**: The core brain. It executes the mathematical ESG calculations (Margin Ratchets, EPS), orchestrates external API calls, and manages database transactions.
3. **Data Access Layer (`models` & `database`)**: SQLAlchemy ORM models mapping Python objects directly to PostgreSQL tables.
4. **External Integrations**: Third-party APIs (OpenCorporates) used for entity verification and data enrichment.

---

## 2. Directory Structure

The project follows a standard `src/` layout to prevent import bleed and ensure clear packaging.

```text
green-fintech-baas/
├── alembic/                # Database migration scripts (schema version control)
├── src/
│   └── app/
│       ├── api/            # FastAPI Routers (v1 endpoints)
│       ├── core/           # App-wide settings, logger, and security configs
│       ├── database/       # Async engine, session makers, and base classes
│       ├── models/         # SQLAlchemy 2.0 ORM Entities (PostgreSQL schema)
│       ├── schemas/        # Pydantic V2 Models (Data Transfer Objects)
│       ├── services/       # Business logic and external API clients
│       └── main.py         # Application factory and ASGI entry point
├── tests/                  # Pytest suite (unit, integration, and fixtures)
├── compose.yml      # Local development infrastructure
├── Dockerfile              # Multi-stage build for production API
└── pyproject.toml          # `uv` dependency and project metadata

```

---

## 3. Core Domain Entities

The domain is structured around a central aggregate root (`Company`), surrounded by transactional and reference data.

* **`Company`**: The root aggregate. Uniquely identified by its UK Companies House ID. All SLLs and metrics tie back to this entity.
* **`LoanSimulation`**: Transactional records storing the exact financial parameters, ESG scores, and calculated interest rates at the time a quote is generated.
* **`EnvironmentalMetric`**: Yearly corporate ESG reports (Energy, Water, Waste, Carbon) tied to a specific company.
* **Reference Datasets**: `RegionalEmission` and `NationalEnergy` exist independently of the core aggregate. They act as read-only baseline dictionaries queried during the simulation math to calculate the Environmental Performance Score (EPS).

---

## 4. Data Flow Example: Generating a Loan Quote

To understand how the layers interact, here is the lifecycle of a `POST /api/v1/companies/{id}/simulate-loan` request:

1. **Ingestion (`api/v1/endpoints/companies.py`)**:
FastAPI receives the payload. `LoanSimulationCreate` (Pydantic) validates that the loan amount is $>0$ and the term is $\le360$ months.
2. **Orchestration (`services/loan_simulation_service.py`)**:
The router passes validated data to the `LoanSimulationService`.
3. **Data Aggregation**:
The service queries the `Company` DB record. It then queries the `RegionalEmission` and `NationalEnergy` tables to fetch the UK baselines relevant to that specific company's location and year.
4. **Mathematical Execution**:
The pure `@staticmethod calculate_green_rate` executes the Margin Ratchet formula using the aggregated data to determine the ESG discount.
5. **Persistence (`models/loan_simulation.py`)**:
The service instantiates a `LoanSimulation` ORM object, commits it to PostgreSQL via the `AsyncSession`, and returns the materialized object.
6. **Serialization (`schemas/loan_simulation_schema.py`)**:
The router takes the ORM object, validates it against `LoanSimulationResponse`, and serializes it into the final JSON HTTP response.

---

## 5. Infrastructure & Tooling

* **Dependency Management**: `uv` handles lightning-fast, reproducible builds via `uv.lock`.
* **Database Migrations**: `alembic` tracks changes to the SQLAlchemy models and applies them to the PostgreSQL container.
* **Containerization**: `docker-compose` spins up the network, PostgreSQL, and Redis (used for queueing or caching integrations) to mirror production locally.
* **Testing**: The `pytest` suite heavily utilizes `fakeredis` and `pytest-asyncio` alongside ephemeral database containers to ensure complete testing isolation without network dependencies.
