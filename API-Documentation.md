## Overview

The Green FinTech Banking-as-a-Service (BaaS) API provides asynchronous, high-performance endpoints for corporate ESG tracking and Sustainability-Linked Loan (SLL) simulations.

**Base URL:** `http://localhost:8080/api/v1/`
**Content Type:** `application/json` (unless requesting binary files)

---

## 1. Corporate Entity Management (CRUD)

### Create Company

**`POST /companies/`**
Ingests a new company by verifying its UK Companies House ID against the OpenCorporates API.

* **Request Body:** `{"company_number": "string"}`
* **Success (201):** Returns the instantiated `Company` object.
* **Side Effects:** Invalidates paginated cache lists and CSV exports.

### List Companies

**`GET /companies/`**
Retrieves a paginated list of all registered corporate entities.

* **Query Parameters:** `skip` (default: 0), `limit` (default: 20, max: 100)
* **Success (200):** Returns a list of `Company` objects.
* **Performance:** Fully cached in Redis (60-second TTL).

### Get Company

**`GET /companies/{company_id}`**
Retrieves a specific company by its internal primary key.

* **Success (200):** Returns the `Company` object.
* **Error (404):** Company not found.
* **Performance:** Cached via Cache-Aside pattern.

### Update Company

**`PATCH /companies/{company_id}`**
Updates specific attributes of an existing corporate entity (e.g., industry sector, location).

* **Request Body:** Partial `CompanyUpdate` schema.
* **Success (200):** Returns the updated `Company` object.
* **Side Effects:** Triggers aggressive cache invalidation for the entity and aggregate lists.

### Delete Company

**`DELETE /companies/{company_id}`**
Hard-deletes a company from the system.

* **Success (204):** No Content.
* **Side Effects:** Cascades to delete all associated `EnvironmentalMetrics` and `LoanSimulations`. Purges associated Redis keys.

---

## 2. ESG Metrics Management

### Add Yearly Metrics

**`POST /companies/{company_id}/metrics`**
Submits actual audited yearly environmental performance data for a company.

* **Request Body:** `{"reporting_year": int, "energy_consumption_mwh": float, "carbon_emissions_tco2e": float, ...}`
* **Success (201):** Returns the created `EnvironmentalMetric` object.
* **Error (409):** Conflict (Metrics for this reporting year already exist).

### List Company Metrics

**`GET /companies/{company_id}/metrics`**
Retrieves the historical ESG performance data for a specific company.

* **Success (200):** Returns a list of `EnvironmentalMetric` objects.
* **Error (404):** Parent company not found.

---

## 3. Green Loan Simulation Engine

### Generate Loan Quote

**`POST /companies/{company_id}/simulate-loan`**
Cross-references primary company data with regional emissions and national energy datasets to dynamically calculate an ESG-adjusted interest rate (Margin Ratchet).

* **Request Body:** `{"loan_amount": float, "term_months": int}`
* **Success (201):** Returns the `LoanSimulation` results.

### Download PDF Quote

**`GET /companies/{company_id}/simulate-loan/{simulation_id}/pdf`**
Generates a dynamic, formatted PDF formal quote for the generated SLL simulation.

* **Success (200):** Returns a binary file (`application/pdf`).
* **Performance:** The PDF byte-stream is Base64 encoded and cached in Redis for 24 hours to prevent repeated CPU-blocking rendering.

---

## 4. Bulk Data Operations

### Export Directory to CSV

**`GET /companies/export/csv`**
Generates a bulk CSV export of all registered corporate entities.

* **Success (200):** Returns a binary file (`text/csv`).
* **Performance:** The raw CSV string is cached in Redis to guarantee instant downloads at scale.
