This guide outlines the standard operating procedure for configuring a local development environment. The pipeline relies on ephemeral Docker containers for stateful services (PostgreSQL, Redis) while running the FastAPI application natively to maximize debugging capabilities and fully utilize local multi-core compute resources.

## Prerequisites

Ensure your machine has the following system-level dependencies installed. For Debian-based distributions (like Ubuntu 24.04 or Linux Mint), standard repository packages are sufficient.

1. **Git**: Version control.
2. **Docker & Docker Compose**: For local infrastructure.
3. **uv**: The ultra-fast Python package installer and resolver written in Rust.

```bash
# Install system dependencies (Debian/Ubuntu/Mint)
sudo apt update && sudo apt install -y git curl netcat-openbsd libpq-dev

# Install uv globally
curl -LsSf https://astral.sh/uv/install.sh | sh

```

---

## Step 1: Clone the Repository

Clone the project and navigate into the root directory.

```bash
git clone https://github.com/your-org/green-fintech-baas.git
cd green-fintech-baas

```

---

## Step 2: Environment Configuration

The application requires specific environment variables to connect to the database, cache, and external APIs. Create a local `.env` file from the provided template.

```bash
cp .env.example .env

```

Ensure your `.env` contains at least the following baseline configurations:

```ini
# .env
ENVIRONMENT=development
PROJECT_NAME="Green FinTech BaaS Simulator"
VERSION="1.3.0"

# Database Configuration (Matches docker-compose.yml)
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_DB=green_fintech
POSTGRES_PORT=5432
POSTGRES_INITDB_ARGS=--auth=scram-sha-256
DATABASE_URL=postgresql+asyncpg://postgres:postgres@localhost:5432/green_fintech

# Redis Configuration
REDIS_PASSWORD=dev_password
REDIS_URL=redis://:dev_password@localhost:6379

# External APIs
OPENCORPORATES_API_KEY=your_development_key_here  # Optional for local dev unless bypassing cache

```

---

## Step 3: Install Dependencies

We use `uv` for deterministic, lightning-fast dependency management. This command automatically creates a virtual environment (`.venv`) and synchronizes it with `uv.lock`.

```bash
# Sync dependencies (including dev tools like pytest, ruff, black)
uv sync

```

---

## Step 4: Boot Local Infrastructure

Spin up the PostgreSQL and Redis containers in detached mode. The configured health checks ensure the services are fully ready to accept connections before you proceed.

```bash
docker compose up -d postgres redis

```

Verify the containers are healthy:

```bash
docker ps

```

---

## Step 5: Database Migrations

With the database running, apply the Alembic migrations to construct the target schema (Companies, Metrics, Loan Simulations).

```bash
# Execute Alembic migrations up to the latest revision
uv run alembic upgrade head

```

---

## Step 6: Start the Application

Launch the FastAPI application in development mode. This enables hot-reloading on code changes.

```bash
uv run fastapi dev src/app/main.py --port 8000

```

The API will now be available at:

* **Interactive OpenAPI Docs (Swagger)**: http://localhost:8000/docs
* **ReDoc**: http://localhost:8000/redoc
* **Health Check**: http://localhost:8000/health

---

## Step 7: Running the Test Suite

The test suite is highly isolated. Unit tests execute against `fakeredis` and SQLite (or mocked sessions), while integration tests utilize `pytest-docker` to spin up ephemeral Postgres instances dynamically.

```bash
# Run the entire test suite with coverage reporting
uv run pytest -v --cov=src/app tests/

# Run specific integration tests
uv run pytest -v tests/integration/company_service_test.py

```

---

## Code Quality & Linting

Before pushing code, ensure it adheres to the project's formatting constraints using `ruff`.

```bash
# Format code
uv run ruff format .

# Run linter and apply safe fixes
uv run ruff check --fix .

```
