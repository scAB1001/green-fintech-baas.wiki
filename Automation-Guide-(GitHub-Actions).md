This repository leverages GitHub Actions to enforce code quality, maintain security guardrails, and completely automate the release and deployment lifecycles. Our pipelines are designed to fail fast, prevent secret leakage, and eliminate manual versioning overhead.

---

## 1. Continuous Integration (CI)

**File:** `.github/workflows/ci.yml`

The CI pipeline is the primary gatekeeper for code quality. It runs automatically on Pull Requests to `main`, pushes to feature branches, and on a daily schedule (9:00 AM UTC).

**Key Stages:**

* **Lint & Test:** Spins up an ephemeral PostgreSQL 18 service container. It uses `uv` to rapidly install dependencies and executes the complete `pytest` suite.
* **Coverage Reporting:** Generates a comprehensive coverage XML report and uploads it to Codecov.
* **Docker Dry-Run:** To ensure deployment stability, this stage executes a `docker build` but strictly prevents it from pushing to the registry. It verifies that the `Dockerfile` is syntactically correct and compiles successfully.
* **Artifact Consolidation:** Merges all test results, coverage files, and build outputs into a single downloadable artifact (`all-ci-results`) for easy debugging.

*Note: This workflow intelligently skips jobs triggered by `dependabot` to save runner minutes and prevent security context errors.*

---

## 2. Security & Secret Scanning

**File:** `.github/workflows/security.yml`

We utilise GitGuardian (`ggshield`) to prevent credentials, API keys, and sensitive tokens from being merged into our codebase.

* **Triggers:** Runs on all pushes and Pull Requests targeting `main` and `develop`.
* **Deep Scanning:** Checks out the code with `fetch-depth: 0`, allowing GitGuardian to scan the *entire commit history* of the push, not just the latest snapshot. This ensures a secret isn't accidentally hidden in a squashed or intermediate commit.
* **Dependabot Exclusion:** Safely skips scanning on automated Dependabot PRs, as GitHub restricts secret access to bots by default.

---

## 3. Automated Semantic Release

**File:** `.github/workflows/release.yml`

This workflow fully automates semantic versioning, changelog generation, and container deployment. It triggers exclusively when code is pushed/merged to the `main` branch.

**The Workflow Lifecycle:**

1. **Regression Testing:** Re-runs the full `pytest` suite to guarantee the `main` branch is stable before initiating a release.
2. **Version Calculation:** Parses recent commit messages using the Conventional Commits standard to determine the next semantic version (e.g., a `feat!` commit triggers a Major bump, `feat` triggers Minor, `fix` triggers Patch).
3. **Automated Pull Request:** Instead of forcefully pushing to a protected branch, the workflow dynamically updates `pyproject.toml`, `uv.lock`, and `CHANGELOG.md`, then opens a `chore: release vX.X.X` Pull Request for human review.
4. **Publishing (Post-Merge):** Once the release PR is merged, it tags the repository, creates a GitHub Release, and builds/pushes the production Docker image to the GitHub Container Registry (`ghcr.io`).

---

## 4. Dependency Management (Dependabot)

**File:** `.github/dependabot.yml`

To prevent technical debt and security vulnerabilities from outdated packages, Dependabot is configured to run on a **weekly schedule**.

It monitors and automatically opens PRs for:

* **Python Packages:** Managed via the `uv` ecosystem.
* **Docker:** Base images defined in our `Dockerfile`.
* **GitHub Actions:** The workflow actions used in our `.github/workflows/` directory.
* **Git Hooks:** The tools defined in our `.pre-commit-config.yaml`.

---

## 5. Required Repository Secrets

To execute these workflows successfully, repository administrators must configure the following in **Settings > Secrets and variables > Actions**:

* `CODECOV_TOKEN`: For uploading test coverage metrics.
* `GITGUARDIAN_TOKEN`: For executing the ggshield security scans.
* `GITHUB_TOKEN`: (Automatically provided by GitHub) Used with `pull-requests: write` and `packages: write` permissions to open release PRs and push Docker images.

### References

To learn more about the technologies and implementations, follow these links:
* For ggshield and the security scan - [Git Guardian](https://www.gitguardian.com/)
* For code coverage - [Code Cov](https://about.codecov.io/)
* For managing Docker images [GitHub Container Registry (GHCR)](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)
* For GitHub Configurations: 
* * [Personal Access Token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens), 
* * [Dependabot](https://docs.github.com/en/code-security/tutorials/secure-your-dependencies/dependabot-quickstart-guide) and 
* * [Actions](https://github.com/features/actions)