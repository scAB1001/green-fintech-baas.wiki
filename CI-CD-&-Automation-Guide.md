This project utilizes GitHub Actions to enforce code quality, guarantee deterministic test execution, and automate the packaging of our Green FinTech BaaS application. Our automation philosophy is built on **fail-fast principles** and **environment parity**—ensuring that what passes in the pipeline behaves exactly the same way in production.

---

## 1. Continuous Integration (CI) Pipeline

The CI workflow acts as our gatekeeper. It is triggered on every push to the `main` branch and on all Pull Requests. It leverages `uv` for lightning-fast dependency resolution and spins up ephemeral PostgreSQL and Redis service containers to run our integration tests.

```yaml
# .github/workflows/ci.yml
name: Continuous Integration

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

jobs:
  lint-and-test:
    name: Lint & Run Test Suite
    runs-on: ubuntu-latest

    # Ephemeral service containers for integration testing
    services:
      postgres:
        image: postgres:18-alpine
        env:
          POSTGRES_USER: postgres
          POSTGRES_PASSWORD: postgres
          POSTGRES_DB: green_fintech_test
        ports:
          - 5433:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
          
      redis:
        image: redis:8-alpine
        ports:
          - 6379:6379
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    env:
      DATABASE_URL: postgresql+asyncpg://postgres:postgres@localhost:5433/green_fintech_test
      REDIS_URL: redis://localhost:6379
      ENVIRONMENT: testing

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Install uv
        uses: astral-sh/setup-uv@v2
        with:
          version: "latest"
          enable-cache: true
          cache-dependency-glob: "uv.lock"

      - name: Set up Python 3.12
        run: uv python install 3.12

      - name: Install Dependencies
        run: uv sync --frozen

      - name: Enforce Formatting & Linting (Ruff)
        run: |
          uv run ruff check .
          uv run ruff format --check .

      - name: Run Pytest Suite (Unit & Integration)
        run: uv run pytest -v --cov=src/app tests/

```

---

## 2. Continuous Delivery (CD) Pipeline

Once code is merged into `main` and tagged for release, the CD pipeline takes over. It executes our multi-stage Docker build and pushes the optimized, production-ready image to the GitHub Container Registry (GHCR).

```yaml
# .github/workflows/cd-publish.yml
name: Docker Build & Publish

on:
  release:
    types: [published]
  workflow_dispatch: # Allows manual triggering from the GitHub UI

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  build-and-push:
    name: Build & Push Image
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Log in to the Container registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract metadata (tags, labels) for Docker
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=semver,pattern={{version}}
            type=sha

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Build and push Docker image
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

```

---

## 3. Required GitHub Secrets & Variables

To ensure these workflows execute correctly, repository administrators must configure the following in **Settings > Secrets and variables > Actions**:

### Repository Secrets

* `OPENCORPORATES_API_KEY`: Required if your tests hit the live OpenCorporates API (though our mock fixtures via `fakeredis` and `httpx` should negate this need during standard CI).

### Repository Variables

* `ENVIRONMENT`: Set to `production` or `staging` depending on the deployment target.

---

## 4. Local Testing with `act`

You don't need to push a commit to test these workflows. Since we use standard Docker and Linux environments, you can run the GitHub Actions locally on your machine using [[nektos/act](https://github.com/nektos/act)](https://github.com/nektos/act).

```bash
# Run the lint-and-test job exactly as GitHub would
act -j lint-and-test

```

This guarantees you catch pipeline failures before cluttering the PR history.

---

Would you like me to generate that optimized `docker-entrypoint.sh` script to handle Alembic migrations automatically when your container boots?