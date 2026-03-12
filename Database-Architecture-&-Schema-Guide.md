This guide details the relational schema, entity boundaries, and data integrity rules governing the Green FinTech BaaS platform. The database is powered by **PostgreSQL 18** and accessed asynchronously via **SQLAlchemy 2.0 (asyncpg)**.

Our schema is strictly normalised and follows a **Domain-Driven Design (DDD)** approach. The database is split into two distinct operational halves: the **Core Transactional Domain** (mutable client data) and the **Macro Reference Dictionary** (immutable government/benchmark data).

---

## 🗄️ Database Entity-Relationship Diagram (ERD (Rough))

The relational schema relies on strict foreign key constraints and cascading deletes to maintain referential integrity.

```mermaid
erDiagram
    COMPANY ||--o{ ENVIRONMENTAL_METRIC : "submits"
    COMPANY ||--o{ LOAN_SIMULATION : "generates"

    COMPANY {
        int id PK
        string companies_house_id UK
        string name
        string business_sector
        string location
        string opencorporates_url
    }

    ENVIRONMENTAL_METRIC {
        int id PK
        int company_id FK
        int reporting_year
        float energy_consumption_mwh
        float carbon_emissions_tco2e
        float water_usage_m3
        float waste_generated_tonnes
    }

    LOAN_SIMULATION {
        int id PK
        int company_id FK
        float loan_amount
        int term_months
        float base_rate
        float esg_score
        float applied_rate
        float margin_discount
    }

    REGIONAL_EMISSION {
        int id PK
        string local_authority UK
        float total_emissions_ktco2e
    }

    NATIONAL_ENERGY {
        int id PK
        int year UK
        float grid_carbon_intensity_gco2_kwh
    }

```

## 🏗️ DBML Schema Definition

The following is the complete Database Markup Language (DBML) definition of our platform. You can copy and paste this directly into tools like [dbdiagram.io](https://dbdiagram.io) to instantly generate an interactive, visual ERD. 

A PDF view of this output is available in the repository's code, following `docs/DB_Diagram.pdf`.

```dbml
Project green_fintech {
  database_type: 'PostgreSQL'
  Note: 'Green FinTech BaaS - Core Database Schema'
}

// ==========================================
// CORE TRANSACTIONAL DOMAIN
// ==========================================

Table companies [headercolor: #2ECC71] {
  id integer [primary key, increment]
  companies_house_id varchar(8) [unique, not null, note: 'UK CH format, 8 chars']
  name varchar(255) [not null]
  business_sector varchar(100)
  location varchar(100)
  opencorporates_url varchar(255)

  Note: 'Root aggregate for a corporate entity.'
}

Table environmental_metrics [headercolor: #3498DB] {
  id integer [primary key, increment]
  company_id integer [not null, ref: > companies.id, note: 'Cascade Delete']
  reporting_year integer [not null]
  energy_consumption_mwh float [default: 0.0]
  carbon_emissions_tco2e float [default: 0.0]
  water_usage_m3 float
  waste_generated_tonnes float

  indexes {
    (company_id, reporting_year) [unique, name: 'uq_company_year']
  }

  Note: 'Yearly ESG performance data. Restricted to one per year per company.'
}

Table loan_simulations [headercolor: #9B59B6] {
  id integer [primary key, increment]
  company_id integer [not null, ref: > companies.id, note: 'Cascade Delete']
  loan_amount float [not null]
  term_months integer [not null]
  base_rate float [not null]
  applied_rate float [not null]
  esg_score float [not null]
  estimated_carbon_savings float
  created_at timestamp [default: `now()`]
  simulation_parameters varchar

  Note: 'Immutable audit trail for generated SLL quotes.'
}

// ==========================================
// MACRO REFERENCE DICTIONARY
// ==========================================

Table national_energy [headercolor: #F1C40F] {
  id integer [primary key, increment]
  country varchar(255) [not null]
  energy_type varchar(100) [not null]
  year integer [not null]
  energy_consumption float [default: 0.0]
  co2_emission float [default: 0.0]

  indexes {
    country
    year
  }

  Note: 'Reference dictionary for macro-level national energy baselines.'
}

Table regional_emissions [headercolor: #E67E22] {
  id integer [primary key, increment]
  local_authority varchar(255) [not null]
  year integer [not null]
  industry_total float [default: 0.0]
  commercial_total float [default: 0.0]
  public_sector_total float [default: 0.0]
  domestic_total float [default: 0.0]
  transport_total float [default: 0.0]
  agriculture_total float [default: 0.0]
  grand_total float [default: 0.0]

  indexes {
    local_authority
    year
  }

  Note: 'Lookup table for granular UK CO2 regional emissions.'
}

```

---

## ⚙️ How the Models Work Together

To understand how data flows through the BaaS platform, we must look at the relationships and constraints defined in the models.

### 1. The Root Aggregate (`Company`)

The `Company` model is the anchor of the transactional domain. Every piece of dynamic data generated by the API must belong to a verified company.

* **Identity:** We enforce an 8-character string constraint and a `UNIQUE` index on the `companies_house_id`. This guarantees we never create duplicate accounts for the same legal UK entity.
* **Lifecycle Management:** The `Company` model dictates the lifespan of its children via SQLAlchemy's `cascade="all, delete-orphan"` and PostgreSQL's native `ON DELETE CASCADE`. If a bank admin hard-deletes a company, all associated metrics and loan quotes are instantly destroyed, preventing orphaned, non-compliant data.

### 2. Time-Series Data (`EnvironmentalMetric`)

This model stores the primary ESG data submitted by the client. It has a strict `Many-to-One` relationship with the `Company`.

* **The Composite Constraint:** To prevent statistical anomalies (e.g., a company accidentally submitting two different carbon footprint reports for 2024), we apply a database-level composite unique constraint: `UniqueConstraint("company_id", "reporting_year", name="uq_company_year")`. This forces the API to reject duplicate yearly submissions with an HTTP 409 Conflict.

### 3. Immutable Ledgers (`LoanSimulation`)

When the Margin Ratchet engine executes, it saves the output here.

* **Auditability:** This model acts as a financial ledger. The `created_at` timestamp is generated directly by PostgreSQL (`server_default=func.now()`), avoiding clock-drift issues from distributed API workers. We also store the exact `simulation_parameters` as a JSON string to prove mathematically how the `applied_rate` was reached, ensuring regulatory compliance.

### 4. The Macro Lookups (`NationalEnergy` & `RegionalEmission`)

These models are completely isolated from the transactional domain. They do not have foreign keys pointing to a `Company`. Instead, they act as massive, static reference dictionaries.

* **The Math Engine Flow:** When a `LoanSimulation` is requested, the service layer queries the `Company` for its `location` and latest `EnvironmentalMetric`. The service then queries `RegionalEmission` using that location and year, and queries `NationalEnergy` for grid baselines.
* **Performance:** Because these tables contain hundreds of thousands of rows of government data, we apply explicit indexes to the columns we filter by most frequently (`local_authority`, `country`, and `year`), ensuring the math engine executes in milliseconds.
