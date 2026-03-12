_**Note:** This information can also be found in PDF format within the project's code repository from the following directory: `docs/API_Documentation.pdf`._
## Overview

The Green FinTech Banking-as-a-Service (BaaS) API provides asynchronous, high-performance endpoints for corporate ESG tracking and Sustainability-Linked Loan (SLL) simulations. This documentation serves as your comprehensive reference for integrating our SLL calculation engine into your financial workflows.

**Base URL:** `http://localhost:8080/api/v1`

**Content Type:** `application/json` (unless requesting binary files)

#### 🚀 Getting Started & Interactive Docs

Because this system is built on an API-first methodology using FastAPI, the codebase automatically maintains a live, interactive OpenAPI (Swagger) documentation page.

* **Interactive UI:** Navigate to `http://localhost:8080/docs` while the server is running to test endpoints directly in your browser.
* **Authentication & Rate Limiting:** For this deployment and local simulation environment, authentication (OAuth2) and rate-limiting have been bypassed to facilitate unhindered testing and review.

#### ⚠️ Standard Error Format

Unless otherwise specified, all client (4xx) and server (5xx) errors return FastAPI's standard JSON error schema:

```json
{
  "detail": "Human-readable error message explaining the failure."
}

```

Validation errors for missing or incorrectly typed fields will return an HTTP `422 Unprocessable Entity` containing an array of specific field-level validation failures.

---

## 1. Corporate Entity Management (CRUD)

This collection of endpoints establishes the foundational master-data spine of the platform, enabling you to manage the corporate entities applying for green financing.

### Create Company

**`POST /companies/`**

Ingests a new company by verifying its UK Companies House ID against the live OpenCorporates API. 
This ensures all entities in the BaaS represent legally verified entities.

* **Request Example:**
```bash
curl -X POST "http://localhost:8080/api/v1/companies/" \
     -H "Content-Type: application/json" \
     -d '{"company_number": "00445790"}'

```


* **Expected Outputs:**
* **`201 Created` (Success):**
```json
{
  "id": 1,
  "companies_house_id": "00445790",
  "name": "TESCO PLC",
  "business_sector": "Retail",
  "location": "Welwyn Garden City",
  "opencorporates_url": "https://opencorporates.com/companies/gb/00445790"
}

```


* **`400 Bad Request`:** `{"detail": "Invalid payload or OpenCorporates ID not found"}` (e.g., registry ID does not exist).
* **`422 Unprocessable Entity`:** Missing the `company_number` key or payload format is invalid.
* **`500 Internal Server Error`:** External API failure, rate-limiting from OpenCorporates, or database transaction error.


* **Side Effects:** Proactively invalidates paginated cache lists (`companies:list:*`) and CSV exports.

### List Companies

**`GET /companies/`**

Retrieves a paginated list of all registered corporate entities. This endpoint utilises a Cache-Aside Redis pattern (60-second TTL) to ensure rapid retrieval of large directory lists without burdening the database.

* **Query Parameters:** * `skip` (int, default: 0, min: 0): Pagination offset.
* `limit` (int, default: 20, min: 1, max: 100): Pagination limit.


* **Expected Outputs:**
* **`200 OK` (Success):**
```json
[
  {
    "id": 1,
    "companies_house_id": "00445790",
    "name": "TESCO PLC",
    "business_sector": "Retail",
    "location": "Welwyn Garden City",
    "opencorporates_url": "https://opencorporates.com/companies/gb/00445790"
  }
]

```


* **`422 Unprocessable Entity`:** The `skip` or `limit` parameters fall outside the allowed numeric bounds.



### Get Company

**`GET /companies/{company_id}`**

Retrieves a specific company by its internal primary key.

* **Expected Outputs:**
* **`200 OK` (Success):** Returns the requested `Company` JSON object.
* **`404 Not Found`:** `{"detail": "Company not found"}` (The specified company ID does not exist in the database).
* **`422 Unprocessable Entity`:** The `company_id` path parameter is not a valid integer.



### Update Company

**`PATCH /companies/{company_id}`**

Updates specific attributes of an existing corporate entity (e.g., correcting an industry sector or location). This is a partial update; only include the fields you wish to change.

* **Request Example:**
```json
{
  "business_sector": "Advanced Retail Logistics"
}

```


* **Expected Outputs:**
* **`200 OK` (Success):** Returns the fully updated `Company` JSON object.
* **`400 Bad Request`:** Invalid update parameters provided (e.g., attempting to update an immutable field).
* **`404 Not Found`:** `{"detail": "Company not found"}`.


* **Side Effects:** Proactively invalidates all related Redis cache keys (`company:{id}`, `companies:list:*`, `companies:csv`) to prevent data drift.

### Delete Company

**`DELETE /companies/{company_id}`**

Hard-deletes a company from the system.

* **Expected Outputs:**
* **`204 No Content` (Success):** Empty response body indicating successful deletion.
* **`404 Not Found`:** `{"detail": "Company not found"}`.


* **Side Effects:** Cascades dynamically to delete all associated `EnvironmentalMetrics` and `LoanSimulations` to maintain strict referential integrity. Purges all associated Redis cache keys, including generated PDFs.

---

## 2. ESG Metrics Management

To calculate an accurate SLL quote, the system requires primary environmental data from the borrower.

### Add Yearly Metrics

**`POST /companies/{company_id}/metrics`**

Submits actual audited yearly environmental performance data for a company. The system strictly enforces a business rule of one metric report per calendar year to prevent duplicate data points.

* **Request Example:**
```bash
curl -X POST "http://localhost:8080/api/v1/companies/1/metrics" \
     -H "Content-Type: application/json" \
     -d '{
           "reporting_year": 2024,
           "energy_consumption_mwh": 4500.5,
           "carbon_emissions_tco2e": 250.0,
           "water_usage_m3": 500.0,
           "waste_generated_tonnes": 120.5
         }'

```


* **Expected Outputs:**
* **`201 Created` (Success):**
```json
{
  "id": 1,
  "company_id": 1,
  "reporting_year": 2024,
  "energy_consumption_mwh": 4500.5,
  "carbon_emissions_tco2e": 250.0,
  "water_usage_m3": 500.0,
  "waste_generated_tonnes": 120.5,
  "created_at": "2026-03-12T10:00:00Z"
}

```


* **`404 Not Found`:** `{"detail": "Company not found"}` (The parent entity does not exist).
* **`409 Conflict`:** `{"detail": "Metrics for this reporting year already exist"}`.
* **`422 Unprocessable Entity`:** Data types do not match the expected schema (e.g., string passed instead of float).



### List Company Metrics

**`GET /companies/{company_id}/metrics`**

Retrieves the historical ESG performance data for a specific company, serving as a time-series ledger of their environmental impact.

* **Expected Outputs:**
* **`200 OK` (Success):** Returns an array of `EnvironmentalMetric` JSON objects. Returns an empty array `[]` if the company exists but has no metrics logged.
* **`404 Not Found`:** `{"detail": "Company not found"}` (The parent entity does not exist).



---

## 3. Green Loan Simulation Engine

This is the core computational domain of the API. It leverages proprietary algorithms to cross-reference primary company metrics against UK regional/national baselines.

### Generate Loan Quote

**`POST /companies/{company_id}/simulate-loan`**

Executes the Margin Ratchet algorithm to dynamically calculate an ESG-adjusted interest rate. The algorithmic engine analyses the company's submitted metrics against macro-environmental proxies to determine their ultimate ESG risk score and associated financial discount.

* **Request Example:**
```json
{
  "loan_amount": 2500000,
  "term_months": 60
}

```


* **Expected Outputs:**
* **`201 Created` (Success):**
```json
{
  "id": 1,
  "company_id": 1,
  "loan_amount": 2500000.0,
  "term_months": 60,
  "base_rate": 5.50,
  "esg_score": 78.4,
  "applied_rate": 4.95,
  "margin_discount": 0.55,
  "created_at": "2026-03-12T14:30:00Z"
}

```


* **`404 Not Found`:** `{"detail": "Company not found"}`.
* **`422 Unprocessable Entity`:** Invalid loan parameters (e.g., negative loan amount or zero terms).
* **`500 Internal Server Error`:** `{"detail": "Failed to generate the loan simulation due to an internal calculation error"}` (Math engine or database failure).



### Download PDF Quote

**`GET /companies/{company_id}/simulate-loan/{simulation_id}/pdf`**

Generates a dynamic, fully-formatted PDF formal quote for the generated SLL simulation. This is intended to be presented to the corporate client.

* **Expected Outputs:**
* **`200 OK` (Success):** A binary file stream (`application/pdf`) prompting a file download named `green_loan_quote_{companies_house_id}.pdf`.
* **`404 Not Found`:** `{"detail": "Company or Simulation not found"}`.


* **Performance Note:** PDF rendering is CPU-intensive. The API encodes the generated binary to Base64 and caches it in Redis for 24 hours. Subsequent requests bypass generation and return the cached file in `< 10ms`.

---

## 4. Bulk Data Operations

### Export Directory to CSV

**`GET /companies/export/csv`**

Generates a bulk CSV export of all registered corporate entities, suitable for offline data science processing or master-data backups.

* **Expected Outputs:**
* **`200 OK` (Success):** A file download (`text/csv`) named `companies_export.csv` containing headers: `ID, Company Number, Name, Sector, Location`.


* **Performance Note:** The raw CSV string is cached in Redis for 1 hour to guarantee instant downloads even as the directory scales to thousands of entities. The cache is actively purged whenever a company is created, updated, or deleted.
