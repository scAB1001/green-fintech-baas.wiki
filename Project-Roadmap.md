This page outlines the chronological Software Development Life Cycle (SDLC) of the Green FinTech BaaS API. By mapping the project from bare-metal repository configuration up to complex algorithmic endpoints, it demonstrates the progressive layering of our cutting-edge technology stack.

---

### Phase 1: Repository Initialization & Dependency Management

The project began by establishing a strict, enterprise-grade version control environment.

* **Version Control:** Adopted a [Git feature branch workflow](https://about.gitlab.com/topics/version-control/version-control-best-practices/) and enforced [Semantic Versioning](https://semver.org/) alongside [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) to maintain a pristine history.
* **Package Management:** For the [Python 3.12](https://docs.python.org/3.12/) runtime, we discarded traditional package managers in favor of Astral’s [uv](https://github.com/astral-sh/uv), guaranteeing deterministic, millisecond-resolution dependency locking.

### Phase 2: "Shift-Left" Security & CI/CD Tooling

Before writing any business logic, we locked down the codebase quality to ensure bugs were caught before compilation.

* **Linting & Formatting:** Configured [pre-commit](https://pre-commit.com/) hooks to automatically run [Ruff](https://docs.astral.sh/ruff/) (linting), [Mypy](https://mypy.readthedocs.io/en/stable/) (static typing), [Black](https://black.readthedocs.io/en/stable/guides/introducing_black_to_your_project.html), and [isort](https://pycqa.github.io/isort/) on every commit.
* **Pipeline Security:** Integrated [GitGuardian](https://docs.gitguardian.com/) for automated secret scanning and [Dependabot](https://docs.github.com/en/code-security/tutorials/secure-your-dependencies/dependabot-quickstart-guide) for vulnerability patching, orchestrated entirely via [GitHub Actions](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows).

### Phase 3: Infrastructure-as-Code & Orchestration

To guarantee environmental parity across all developer machines, we containerised the backing services.

* **Containerization:** Utilised [Docker Compose](https://docs.docker.com/compose/) to establish isolated instances of [PostgreSQL 18](https://hub.docker.com/_/postgres/) and [Redis](https://redis.io/docs/latest/develop/).
* **Orchestration:** Abstracted complex Docker and environment commands via a suite of custom, interactive [Bash orchestrator scripts](https://docs.csc.fi/support/tutorials/env-guide/linux-bash-scripts/) (`exec.sh` and `scripts/*.sh`).

### Phase 4: Database Design, Migrations & Seeding

With the infrastructure running, we modeled the core data entities.

* **ORM Modeling:** Designed Domain-Driven Design (DDD) entities using [SQLAlchemy 2.0](https://docs.sqlalchemy.org/en/20/) with the [asyncpg](https://magicstack.github.io/asyncpg/current/) driver for non-blocking database I/O.
* **State Management:** Utilised [Alembic](https://alembic.sqlalchemy.org/en/latest/) to generate strict, version-controlled SQL schema migrations.
* **Data Ingestion:** Engineered an asynchronous seeding script utilizing [Pandas](https://pandas.pydata.org/docs/) to ingest public [UK Government GHG statistics](https://www.gov.uk/government/statistics/uk-local-authority-and-regional-greenhouse-gas-emissions-statistics-2005-to-2023) into our static reference dictionary.

### Phase 5: Core API Development & Business Logic

This phase focused on building the unified REST architecture and the mathematical execution engine.

* **Web Framework:** Constructed the API using [FastAPI](https://fastapi.tiangolo.com/), leveraging [Pydantic](https://docs.pydantic.dev/latest/) for strict network boundary validation, served via [Uvicorn](https://www.uvicorn.org/).
* **External Integrations:** Integrated the live [OpenCorporates REST API](https://www.google.com/search?q=https://opencorporates.com/info/api) for corporate entity verification.
* **Data Processing:** Implemented the algorithmic ESG Margin Ratchet math engine and utilised [ReportLab](https://docs.reportlab.com/) for dynamic PDF formal quote generation.
* **Caching Tier:** Optimised CPU-heavy endpoints by implementing a Cache-Aside pattern via Redis.

### Phase 6: Automated Quality Assurance & Testing

We built a dual-layer testing strategy to achieve mathematical certainty of our logic.

* **Test Suite:** Utilised [Pytest](https://docs.pytest.org/) for unit testing, mocking external integrations to guarantee speed.
* **Ephemeral Databases:** Utilised [pytest-docker](https://pypi.org/project/pytest-docker/) to spawn blank, isolated database containers specifically for integration testing.
* **Coverage & Manual Checks:** Achieved 100% branch coverage (monitored via [Codecov](https://docs.codecov.com/docs/)), and conducted manual exploratory testing using [Postman](https://www.postman.com/) and the auto-generated [OpenAPI 3.1 Swagger UI](https://spec.openapis.org/oas/v3.1.0).

### Phase 7: Deployment & AI-Assisted Evaluation

In the final phase, we prepared the system for remote execution and deployment.

* **Artifact Publishing:** Automated the release pipeline to publish immutable Docker artifacts to the [GitHub Container Registry (GHCR)](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry).
* **Hosting Evaluation:** Explored remote execution options via [Railway](https://docs.railway.com/quick-start) and Model Context Protocol (MCP) integrations.
* **AI Analysis:** Throughout the cycle, Generative AI models were critically evaluated based on [AI Model Analyses](https://artificialanalysis.ai/models) and utilised for architectural brainstorming and complex debugging.

---

## 🌊 The SDLC Visualised

```mermaid
graph TD
    subgraph Phase 1: Init & Deps
        A[Git Repository Setup] --> B[Branching & Commit Standards]
        B --> C[Python 3.12 & UV Lockfile]
    end

    subgraph Phase 2: Security & CI/CD
        C --> D[Pre-commit Hooks: Ruff, Mypy, Black]
        D --> E[GitHub Actions, Dependabot & GitGuardian]
    end

    subgraph Phase 3: Infrastructure
        E --> F[Docker Compose: Postgres & Redis]
        F --> G[Bash Orchestration Scripts]
    end

    subgraph Phase 4: Data Layer
        G --> H[SQLAlchemy 2.0 ORM Modeling]
        H --> I[Alembic Migrations]
        I --> J[Pandas DB Seeding: UK Gov Data]
    end

    subgraph Phase 5: API & Business Logic
        J --> K[FastAPI & Pydantic Boundaries]
        K --> L[OpenCorporates Integration]
        L --> M[ESG Math Engine]
        M --> N[ReportLab PDF & Redis Caching]
    end

    subgraph Phase 6: Testing & QA
        N --> O[Pytest Unit & Integration Suite]
        O --> P[Pytest-Docker Ephemeral DBs]
        P --> Q[100% Codecov & Swagger/Postman Checks]
    end

    subgraph Phase 7: Deployment
        Q --> R[GHCR Artifact Release]
        R --> S[MCP / Public Hosting Eval]
    end

```
