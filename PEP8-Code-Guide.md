This project strictly adheres to PEP8 standards to ensure the codebase remains readable, maintainable, and uniform.

To prevent style debates during Code Review, we utilise a suite of deterministic, automated linters (`ruff`, `isort`, `mypy`) orchestrated by `pre-commit`. **If your code does not pass these automated checks, you will not be able to commit it to the repository.**

---

## 1. Automated Quality Gates (Pre-Commit)

Before a commit is finalised, our `pre-commit` hooks automatically inspect your code. You must install these hooks locally (`uv run pre-commit install`) before contributing.

### The Linting Stack

1. **Ruff (`ruff-pre-commit`):** An extremely fast Python linter written in Rust. It replaces Flake8 and automatically fixes standard PEP8 violations (line length, unused imports, bad spacing). We enforce a strict **88-character line length limit** (`line-length = 88`).
2. **Import Sorting (`isort`):** Automatically organises your imports. Standard library imports go first, followed by third-party packages, and finally our first-party `app` modules (`known-first-party = ["app"]`).
3. **Static Type Checking (`mypy`):** Ensures all functions have correct type hints. We run Mypy in `--strict` mode to mathematically prove our data structures before runtime.
4. **Security (`ggshield`):** GitGuardian actively scans your staged files for hard-coded secrets, passwords, or API keys.
5. **Formatting Fixers:** Automatically trims trailing white-space, ensures files end in a single new-line, and validates JSON/YAML syntax.

*Note: You can run these checks manually at any time using `./exec.sh check` or `uv run pre-commit run --all-files`.*

---

## 2. Naming Conventions

While our linters catch most issues, developers must adhere to the following semantic naming conventions:

| Construct             | Convention                 | Example                      |
| --------------------- | -------------------------- | ---------------------------- |
| **Packages/Modules**  | Short, lowercase           | `import database`            |
| **Classes**           | CamelCase                  | `class GreenLoanSimulator:`  |
| **Functions/Methods** | lowercase_with_underscores | `def calculate_esg_score():` |
| **Variables**         | lowercase_with_underscores | `company_id = 1`             |
| **Constants**         | UPPERCASE_WITH_UNDERSCORES | `MAX_LOAN_AMOUNT = 1000000`  |

---

## 3. Type Hinting (Strict Enforcement)

Because FastAPI relies heavily on Pydantic for data validation, **type hints are mandatory** across the entire codebase. Mypy will fail your commit if you omit them (`--check-untyped-defs`).

```python
# ❌ Bad (Will fail Mypy)
def calculate_discount(base_rate, eps_score):
    return base_rate - (eps_score / 100)

# ✅ Good
def calculate_discount(base_rate: float, eps_score: float) -> float:
    return base_rate - (eps_score / 100)

```

---

## 4. Documentation & Doc-strings

We utilise the **Google Doc-string Convention** (`convention = "google"` in `pyproject.toml`). Doc-strings are required for all public functions, classes, and modules to ensure our automatically generated API documentation remains highly descriptive.

### Function Docstrings

Must include a brief description, `Args:`, and `Returns:`.

```python
def ingest_environmental_metrics(company_id: int, payload: dict) -> bool:
    """
    Ingests yearly environmental metrics and updates the cache.

    Args:
        company_id (int): The OpenCorporates unique identifier.
        payload (dict): The JSON payload containing emissions data.

    Returns:
        bool: True if ingestion was successful and cache was invalidated.
    """
    pass

```

### Class Doc-strings (Pydantic / SQLAlchemy)

Must describe the entity and its primary attributes.

```python
class Company(Base):
    """
    SQLAlchemy ORM model representing a corporate entity.

    Attributes:
        id (int): Primary key.
        registration_number (str): The official Companies House ID.
        energy_consumption (float): Annual consumption in MWh.
    """
    __tablename__ = "companies"

```

---

## 5. Bypassing Linters (Use Judiciously)

Occasionally, you may need to intentionally violate a linting rule (e.g., a specific SQLAlchemy model configuration). You can tell Ruff or Mypy to ignore a specific line using an inline comment:

```python
from typing import Any # type: ignore  <- Silences Mypy

def complex_math():
    x = 1 + 1  # noqa: E501 <- Silences Ruff for Line Too Long

```

*Note: Do not abuse these suppressions. Excessive `# noqa` tags will be flagged during PR Review.*
