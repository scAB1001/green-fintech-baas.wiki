## Overview

This guide outlines the standard operating procedure for configuring the local development environment for the Green FinTech BaaS API.

The pipeline relies heavily on deterministic package management, ephemeral Docker containers for stateful services(PostgreSQL, Redis), and a custom bash orchestrator(`exec.sh`) to abstract infrastructure complexity. This approach guarantees parity between local development, CI/CD pipelines, and production deployments.

---

# Phase 1: Prerequisites & System https://www.google.com/search?q=Requirements

This platform is engineered for modern, containerised workflows. Ensure your local machine meets the following requirements.

# Certified Local Environment

The container configurations and bash orchestration scripts have been natively compiled and verified against the following specification:

* **OS: ** Linux Mint 22.3 (Ubuntu 24.04 base) | Kernel 6.17.0 x86_64
* **Compute: ** AMD Ryzen 5 7520U(Quad Core, Boost 4.3GHz) | 32.0 GB Physical RAM
* **Compiler/Runtime: ** GCC v13.3.0 | Python 3.12

# Required Tooling

Ensure the following system-level dependencies are installed and configured in your system PATH:

1. ** Python 3.12: ** The core runtime for the FastAPI application.
2. ** Git: ** For version control repository management.
3. ** Docker & Docker Compose: ** Utilised to spin up isolated database and caching layers without polluting the host OS.
4. ** uv(Astral): ** Our primary package manager. It replaces traditional tools like `pip` and `poetry`. Written in Rust, `uv` reads the provided `uv.lock` file to resolve and install the exact Python dependency tree deterministically in milliseconds.
* *Installation: * `curl - LsSf https: // astral.sh/uv/install.sh | sh`


5. ** IDE: ** Visual Studio Code(VS Code) or any modern IDE with Python type-checking support.

---

# Phase 2: External Dependencies & Licensing

To actively ingest live corporate data, the BaaS engine requires external API access.

# OpenCorporates API

As an academic project, you qualify for the OpenCorporates ** Public Benefit ** tier.

1. Create an account at OpenCorporates.
2. Submit the[[Public Benefit Projects Form](https: // opencorporates.atlassian.net/servicedesk/customer/portal/4/group/16/create/36)](https: // opencorporates.atlassian.net/servicedesk/customer/portal/4/group/16/create/36) using your university email address.
3. ** Rate Limits: ** This tier permits up to 10, 000 calls per day and 50, 000 calls per month.
4. ** Legal Attribution: ** OpenCorporates data is provided under strict open-data licenses. Explicit attribution is legally required for published projects. Review the [[API Terms of Service](https: // opencorporates.com/legal-information/self-service-api-terms-of-service /)](https: // opencorporates.com/legal-information/self-service-api-terms-of-service /) and [[General Terms of Use](https: // opencorporates.com/terms-of-use-2/)](https: // opencorporates.com/terms-of-use-2/).

# UK Government Emissions Data

The algorithmic simulation engine requires a regional baseline dataset.

1. Navigate to the[[UK local authority greenhouse gas emissions statistics](https: // www.gov.uk/government/statistics/uk-local-authority-and -regional-greenhouse-gas-emissions-statistics-2005-to-2023)](https: // www.gov.uk/government/statistics/uk-local-authority-and -regional-greenhouse-gas-emissions-statistics-2005-to-2023).
2. Download the Excel Spreadsheet and place it in your local data directory. Ensure the target sheet containing * Table 1.1: Local authority territorial greenhouse gas emissions estimates * is named correctly(e.g., `1_1`) so the `seed_db.py` script can parse it.

---

# Phase 3: Workspace Initialization

**1. Clone the Repository**

```bash
git clone https: // github.com/scAB1001/green-fintech-baas.git
cd green-fintech-baas

```

**2. Make Orchestration Scripts Executable**
The project decomposes complex Docker and database tasks into modular bash scripts located in the `scripts/` directory. Grant them execution permissions:

```bash
chmod + x ./exec.sh scripts/common.sh scripts/pg-helper.sh scripts/rd-helper.sh scripts/api-helper.sh

```

**3. Environment Configuration**
Create the hidden `.env` file from the provided template. The orchestrator and Docker Compose rely on these exact variables to route network traffic.

```bash
cp .env.example .env

```

Populate `.env` with your newly acquired API key:

```ini
# .env
ENVIRONMENT = development
PROJECT_NAME = "Green FinTech BaaS Simulator"
VERSION = "1.3.0"

# Database Configuration (Mapped to compose.yaml)
POSTGRES_USER = postgres
POSTGRES_PASSWORD = postgres
POSTGRES_DB = green_fintech
POSTGRES_PORT = 5432
POSTGRES_INITDB_ARGS = --auth = scram-sha-256
DATABASE_URL = postgresql+asyncpg: // postgres: postgres@localhost: 5432/green_fintech

# Redis Configuration
REDIS_PASSWORD = dev_password
REDIS_URL = redis: // : dev_password@localhost: 6379

# External APIs
OPENCORPORATES_API_KEY = your_development_key_here

```

**4. Synchronise Dependencies via UV**
Instead of manually creating virtual environments, use the orchestrator to trigger `uv`. This command reads `uv.lock`, installs all dependencies(including dev groups like `pytest` and `ruff`), and configures the `pre-commit` Git hooks.

```bash
./exec.sh init

```

---

# Phase 4: Booting the Infrastructure

The project supports two primary modes of operation.

# Option A: The Full Docker Stack (Recommended)

This approach containerises the entire architecture(API, Database, Cache) into an isolated Docker network.

```bash
./exec.sh stack

```

**What happens under the hood: **

1. Evaluates `compose.yaml` to build the `green-fintech-api` multi-stage Dockerfile.
2. Spins up `green-fintech-db` (PostgreSQL) and `green-fintech-cache` (Redis).
3. The script interactively prompts you to run Alembic schema migrations and execute `seed_db.py` to populate the database with mock OpenCorporates and UK Gov data.
4. The API becomes available at `http: // localhost: 8080`.

# Option B: Hybrid Local Development (For active coding)

To maximise debugging capabilities and utilise Uvicorn's hot-reloading, run the database and cache in Docker, but execute the FastAPI server natively on your host machine.

```bash
# 1. Spin up only the backing services
./exec.sh db-up
./exec.sh rd-up

# 2. Run the API locally (Hot-reloading enabled)
./exec.sh run

```

The API becomes available at `http://localhost:8000`.

---

## Phase 5: Testing & Quality Assurance

The `exec.sh` orchestrator abstracts the complexity of running linting pipelines and test suites.

**Code Quality (Linting & Formatting)**
Executes Ruff (for PEP-8 formatting and static analysis), Mypy (for strict type checking), and triggers all Pre-commit hooks.

```bash
./exec.sh lint

```

**Automated Testing**
Executes the Pytest suite. The script provides an interactive prompt to run standard tests or generate a comprehensive HTML coverage report.

```bash
./exec.sh test

```

**https://www.google.com/search?q=Architecture Diagnostics (E2E)**
Proves the integrity of the network layer by pinging PostgreSQL, establishing a Redis connection, and running an automated CRUD lifecycle demonstration against the live API.

```bash
./exec.sh e2e

```
