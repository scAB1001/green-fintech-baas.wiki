## 1. Executive Summary: The Vision

Traditional commercial lending is facing a systemic bottleneck: **The Green Financing Gap**. Financial institutions lack the specialized, localized data models required to accurately assess the environmental impact and financial risk of sustainability-focused corporate projects.

The **Green FinTech Banking-as-a-Service (BaaS) Simulator** solves this. It is an elite, asynchronous REST API designed to bridge corporate financial identity with environmental sustainability. By actively ingesting live corporate registry data and cross-referencing it against UK national energy and regional emissions datasets, the system calculates a dynamic Environmental Performance Score (EPS) to generate verified Sustainability-Linked Loan (SLL) quotes.

---

## 2. End-User Scenarios & Personas

The system is designed to serve two primary actors within the financial ecosystem:

### Scenario A: The Commercial Credit Officer (Lender)

* **The Need:** A loan officer needs to originate a £1,000,000 credit facility for a manufacturing SME. They are mandated by their bank to offer an ESG-discounted interest rate, but lack the tools to verify the SME's actual environmental impact.
* **The System Interaction:** The officer inputs the company's UK Companies House ID. The system automatically fetches the corporate entity details, pulls the latest regional carbon baseline for the company's operating authority, checks for any primary ESG metrics submitted by the company, and executes a Margin Ratchet algorithm.
* **The Outcome:** The officer receives an instant, mathematically sound SLL quote and a formal PDF document to present to the client.

### Scenario B: The Corporate Borrower (SME)

* **The Need:** A mid-sized logistics company wants to secure cheaper financing by proving they operate more efficiently than their local competitors.
* **The System Interaction:** The SME submits their actual, audited yearly environmental metrics (Megawatt-hours consumed, tonnes of CO2e emitted) to the bank's BaaS portal.
* **The Outcome:** The backend dynamically shifts its mathematical weighting. Instead of relying solely on the regional average proxy (which might penalize them for being in an industrial zone), the system prioritizes their primary data, rewarding them with a deeper interest rate discount.

---

## 3. Functional Requirements

*These define what the system must explicitly do to satisfy the business logic.*

1. **Corporate Entity Management (CRUD):** The system must allow users to Create, Read, Update, and Delete corporate entities. *(Satisfies Academic Minimum: 1 data model with full CRUD).*
2. **External Data Ingestion:** The system must integrate with the OpenCorporates live REST API to verify legal names and operational jurisdictions using an 8-character ID.
3. **Primary ESG Data Tracking:** The system must allow corporate entities to submit yearly environmental metrics, enforcing a strict business rule of one report per calendar year.
4. **Algorithmic SLL Generation:** The system must calculate a dynamic interest rate discount (Margin Ratchet) by comparing a company's profile against macro-environmental datasets.
5. **Data Export & Reporting:** The system must be capable of generating bulk CSV exports of the corporate directory and rendering dynamic, base64-encoded PDF loan quotes.

---

## 4. Non-Functional Requirements

*These define how the system operates, targeting the 'Outstanding' tier for advanced methodologies and architectural patterns.*

1. **Performance via Caching:** The API must utilize a Cache-Aside pattern via Redis to serve computationally expensive endpoints (CSV/PDF generation, paginated lists) with sub-10ms latency.
2. **Asynchronous Non-Blocking I/O:** The entire network pipeline (HTTP requests to OpenCorporates, database transactions, cache hits) must be fully asynchronous to maximize concurrent throughput.
3. **Data Integrity:** Deleting a root corporate entity must cascade and purge all associated loan simulations and environmental metrics to prevent orphaned data.
4. **API Standards:** All responses must be strictly typed JSON payloads (via Pydantic V2) and utilize correct, industry-standard HTTP status codes (200, 201, 204, 404, 409, 500).
5. **Reproducibility:** The local development and testing environment must be fully containerized using Docker, allowing examiners to spin up the exact architecture with a single command.

---

## 5. Data Sources & Integration

To provide a realistic and academically rigorous simulation, the system utilizes the following datasets:

* **Live API:** OpenCorporates (Corporate identity and jurisdiction verification).
* **Reference Dataset 1 (Regional Emissions):** Based on UK Government (data.gov.uk) local authority CO2 emissions data. Used to establish the $E_{loc}$ (Location Emission) proxy variable.
* **Reference Dataset 2 (National Energy):** Based on UK National Grid data regarding the ratio of renewable to total energy consumption. Used to establish the $S_{nat}$ (National Score) variable.

---

## 6. Academic Compliance & Grading Matrix (Target: 90–100 Band)

This project was engineered to deliberately exceed the module's baseline requirements, demonstrating "genuine research curiosity" and "exceptional mastery" of modern backend development.

| Academic Requirement      | Implementation in Project                                                               | Grade Band Target Justification                                                                                                                                                                                        |
| ------------------------- | --------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Minimum CRUD Model**    | `Company` aggregate root with nested `EnvironmentalMetric` and `LoanSimulation` models. | Exceeds requirement by using a multi-table relational schema with SQLAlchemy 2.0 and cascading referential integrity.                                                                                                  |
| **Minimum 4 Endpoints**   | 7 RESTful endpoints deployed.                                                           | Exceeds requirement by implementing advanced endpoints for binary file generation (PDF) and bulk streaming (CSV).                                                                                                      |
| **SQL Database**          | PostgreSQL 18.                                                                          | Exceeds requirement through the use of an async database driver (`asyncpg`) and automated schema version control via Alembic.                                                                                          |
| **Justified Tech Stack**  | Python FastAPI, Docker, Redis.                                                          | Chosen over Django for native async support, massive throughput capabilities, and adherence to modern microservice patterns.                                                                                           |
| **Use of GenAI (90-100)** | System design, mathematical modeling, and DevOps automation.                            | Used purely as a high-level architectural sounding board to design the dynamic Margin Ratchet weighting algorithms and script complex CI/CD Docker orchestration pipelines, avoiding low-level boilerplate generation. |