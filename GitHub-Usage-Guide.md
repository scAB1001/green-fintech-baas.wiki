This document outlines the standard operating procedures for connecting to, branching, and contributing to the Green FinTech BaaS repository. Adhering to these standards ensures a clean history, automated semantic versioning, and secure code.

## 1. Initial Setup & Authentication

### Connect to the Repository

Clone the repository using SSH (recommended for secure, password-less authentication):

```bash
git clone git@github.com:scAB1001/green-fintech-baas.git
cd green-fintech-baas

```

### Git Configuration (One-Time Setup)

Ensure your commits are properly attributed to you and optimise your local Git environment for speed and safety. Run these commands in your terminal:

**1. Identity Setup**
```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
git config --global init.defaultBranch main

```

**2. Quality of Life & Automation**
These settings remove friction from daily Git operations:

```bash
# Automatically create remote branches when pushing a new local branch
git config --global push.autoSetupRemote true

# Prevent merge commits when pulling remote changes into your local branch
git config --global pull.rebase true

# Remember how you resolved previous merge conflicts and auto-resolve them in the future
git config --global rerere.enabled true

```

**3. Speed Aliases**
We recommend setting up these industry-standard shorthand aliases to speed up terminal workflow:

```bash
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.st status

```

*Usage Example: Instead of typing `git checkout -b feature/new-endpoint`, you can now just type `git co -b feature/new-endpoint`.*

### 🔒 Crucial: Install Git Hooks

Before you make your first commit, you **must** install the local pre-commit hooks. This ensures your code is formatted (Ruff/Black) and scanned for secrets (GitGuardian) before it is allowed to be pushed.

```bash
# Using our custom CLI wrapper
./exec.sh init
# OR manually:
uv run pre-commit install

```

---

## 2. Project Standards

### Branching Convention (Git Flow)

**This project strictly enforces a modified form of *Feature Branching* known as Git Flow.** All daily engineering work must be done on isolated feature branches. These branches are based off of the `develop` branch, which serves as our active integration trunk. The `main` branch is strictly reserved for production releases.

Do **not** push directly to `main` or `develop`.

**Workflow:** `feature/xxx` -> opens PR into -> `develop` -> opens PR into -> `main`.

**Branch Naming Format:** `<type>/<issue-number>/<short-description>`

* `feat/12/esg-metrics-ingestion`
* `fix/34/asyncpg-timeout`
* `docs/45/update-wiki-architecture`

### 🏗️ Conventional Commits

**This project strictly enforces _Conventional Commits_.** Our automated CI/CD pipeline (`release.yaml`) reads your commit history to automatically determine the next semantic version number (e.g., `v1.0.1` vs `v1.1.0`) and generate the `CHANGELOG.md`.

**Format:** `<type>: <brief description>`

**Allowed Types:**

* `feat:` A new feature (Triggers a MINOR version bump, e.g., `1.0.0` -> `1.1.0`).
* `fix:` A bug fix (Triggers a PATCH version bump, e.g., `1.0.0` -> `1.0.1`).
* `docs:` Documentation only changes (No release triggered).
* `chore:` Routine tasks, dependency updates, or pipeline tweaks.
* `refactor:` Code changes that neither fix a bug nor add a feature.
* `test:` Adding missing tests or correcting existing ones.

**Examples:**

* ❌ *Bad:* `Added the pdf endpoint`
* ✅ *Good:* `feat: implement dynamic PDF quote generation for green loans`
* ❌ *Bad:* `fixed database bug`
* ✅ *Good:* `fix: resolve async session memory leak during bulk CSV export`

If you make a mistake on your most recent local commit, fix it using:

```bash
git commit --amend

```

### Pull Requests (PRs)

* **Write Small PRs:** Aim to create small, focused PRs that fulfill a single purpose. They are faster to review and leave less room for bugs.
* **Provide Context:** In the PR description, explain *why* the change was made, link to relevant issues, and highlight any specific areas you want reviewers to check.
* **Pass CI/CD:** A PR cannot be merged unless the GitHub Actions verification pipeline (Pytest, Codecov, GitGuardian) passes successfully.

---

## 3. Merge vs. Rebase

When integrating updates from `main` into your feature branch, you have two options.

### Merge (`git merge main`)

Takes changes from `main` and integrates them into your branch, creating a new "merge commit".

* **Advantage:** Preserves complete history; safer for shared branches.
* **Disadvantage:** Can clutter history with back-and-forth merge commits.

### Rebase (`git rebase main`)

Rewrites your branch's history by moving its commits to the very tip of `main`.

* **Advantage:** Creates a beautifully clean, linear commit history.
* **Disadvantage:** Rewrites history. **Never rebase a branch that has already been pushed and shared with other developers.**

**Project Rule:** Use `merge` when working collaboratively on a branch. Use `rebase` only on your local, private feature branches before opening a PR.

### Solving Merge Conflicts

If you encounter a merge conflict, open the affected file in your IDE. Look for the conflict markers and manually choose which code to keep:

```text
<<<<<<< HEAD
    return {"status": "healthy"} # Code currently in your branch
=======
    return {"status": "ok", "db": "connected"} # Incoming code from main
>>>>>>> main

```

Delete the `<<<<`, `====`, and `>>>>` markers, save the file, `git add` it, and continue your merge/rebase.

---

## 4. Git Command Reference

| Command                    | Action                                                                    |
| -------------------------- | ------------------------------------------------------------------------- |
| `git add .`                | Stages all modified/new files for the next commit.                        |
| `git commit -m "..."`      | Commits staged changes with a conventional message.                       |
| `git push origin <branch>` | Pushes your local branch to the remote repository.                        |
| `git pull origin main`     | Updates your local repository with changes from the remote `main` branch. |
| `git branch -c <name>`     | Creates a new branch and instantly switches to it.                        |
| `git diff`                 | Shows specific line-by-line changes in your working directory.            |
| `git stash`                | Temporarily shelves uncommitted changes so you can switch branches.       |
| `git stash pop`            | Restores your shelved changes and removes them from the stash list.       |
| `git log --oneline`        | Views a clean, condensed history of project commits.                      |

## 5. Repository Governance & Settings

To ensure code quality, maintain a pristine Git history, and automate security, this repository is configured with strict governance rules. These settings enforce our CI/CD philosophy and protect our persistent branches.

### Branch Protection Rules (`main` & `develop`)

Direct pushes are mathematically blocked by GitHub for both our staging (`develop`) and production (`main`) branches. All changes must enter via a Pull Request that satisfies the following conditions:

* **Required Status Checks:** The PR cannot be merged unless the GitHub Actions `CI` workflow (Pytest coverage, Docker dry-run, and Ruff linting) passes successfully.
* **No Bypassing:** These rules apply to all administrators and repository owners to prevent accidental deployments of broken code.

### Pull Request & Merge Strategy

* **Squash Merging Exclusively:** Standard merge commits are disabled. We enforce **Squash Merging**. This takes all incremental commits from a feature branch and squashes them into a single, clean commit on the target branch.
* **Why Squash?** Our automated release pipeline (`release.yaml`) calculates semantic versions based on the commit history. Squashing ensures only finalised, Conventional Commits (e.g., `feat:`, `fix:`) enter the timeline, preventing versioning bloat.
* **Smart Auto-Deletion:** The repository is configured to automatically delete head branches upon a successful merge. However, because `develop` is shielded by a Branch Protection Rule, it becomes immortal. Feature branches evaporate cleanly into `develop`, but `develop` is never deleted when releasing to `main`.

### Automated Security & Dependabot

* **Dependabot Alerts & Updates:** Enabled to automatically scan our multiple ecosystems (`uv`, `docker`, `github-actions`, and `pre-commit`) for known CVEs (Common Vulnerabilities and Exposures). Dependabot will automatically open PRs to patch vulnerable dependencies.
* **Secret Protection:** Enabled natively via GitHub, and augmented by our custom GitGuardian workflow, to prevent the accidental exposure of API keys or database credentials.

### GitHub Actions (Secrets Management)

To maintain a zero-trust architecture, sensitive credentials are never hard-coded in the repository. They are managed strictly via **Repository Secrets** (injected dynamically at runtime):

* `CI_PG_PASSWORD`: Dummy password to provision the ephemeral CI database.
* `CODECOV_TOKEN`: Authenticates the CI runner to upload Pytest coverage reports.
* `GITGUARDIAN_TOKEN`: Authenticates the security workflow to scan commit histories for secrets.