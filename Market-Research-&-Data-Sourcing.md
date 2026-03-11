To effectively bridge the "green financing gap," a Sustainability-Linked Loan (SLL) simulator cannot rely on theoretical estimates. It requires verifiable corporate identity data cross-referenced against rigorous, government-backed environmental statistics. This page outlines the market research conducted to select the primary data sources that power the system's Environmental Performance Score (EPS) engine.

---

## 1. Corporate Identity Verification: OpenCorporates

The foundation of any banking service is "Know Your Customer" (KYC) compliance and entity verification. Traditional company-data aggregators often suffer from opaque processes and proprietary lock-ins. To resolve this, the system integrates directly with **OpenCorporates**.

### Source Analysis

* **Provenance:** The world’s largest open legal-entity database, holding records from over 140 government registries.
* **Industry Trust:** Utilised by 80% of North America and Europe's largest banks for third-party risk management and business discovery.
* **Data Model:** Provides fresh, standardised, and auditable information underpinned by strict Legal-Entity Data Principles.

### Integration in the BaaS

The platform utilises the OpenCorporates REST API as the ingestion gateway. When a loan officer inputs an 8-character UK Companies House ID, the system fetches the auditable legal name, industry sector, and registered local authority. This creates a unified "foundational spine" that prevents duplicate records and simplifies downstream Master Data Management (MDM) within our PostgreSQL database.

---

## 2. Regional Baseline: UK Government GHG Statistics

To accurately calculate the regional penalty/reward multiplier in the Margin Ratchet algorithm, the system requires a highly granular geographic baseline. The **UK Department for Energy Security and Net Zero** provides the definitive dataset for this purpose.

### Source Analysis

* **Provenance:** UK local authority and regional greenhouse gas (GHG) emissions statistics (2005-2023).
* **Scope:** Covers territorial emissions of carbon dioxide (CO2), methane (CH4), and nitrous oxide (N2O).
* **Market Insights:** The data reveals critical geographical variances. For example, London maintains the lowest emissions per capita due to urban transport networks and high population density, whereas Wales and Northern Ireland exhibit higher per capita emissions driven by industrial installations and agricultural land.

### Integration in the BaaS

The platform ingests **Table 1.1: Local authority territorial greenhouse gas emissions estimates (kt CO2e)**. When a company is registered, its specific local authority (e.g., Leeds, Birmingham) is mapped to this dataset. This provides the aggregate regional emissions total ($E_{loc}$), allowing the simulation engine to mathematically benchmark the SME against its immediate geographical peers rather than a skewed national average.

---

## 3. National Baseline: Global Macro Energy Statistics

While regional data accounts for local industrial density, a comprehensive ESG score must also factor in the national energy grid's reliance on fossil fuels versus renewables. This is achieved via the structured `energy.csv` dataset.

### Source Analysis

* **Structure:** A comprehensive historical dataset tracking global energy metrics from 1980 onwards.
* **Key Dimensions:**
* `Country` (e.g., World, Afghanistan, United Kingdom)
* `Energy_type` (coal, natural_gas, petroleum_n_other_liquids, nuclear, renewables_n_other, all_energy_types)
* `Year`


* **Quantitative Metrics:** `Energy_consumption`, `Energy_production`, `GDP`, `Population`, `CO2_emission`, and per-capita intensities.

### Integration in the BaaS

The system specifically targets the `United Kingdom` records within this dataset. During an SLL simulation, the engine isolates the most recent reporting year and extracts two critical rows: `all_energy_types` and `renewables_n_other`. By calculating the ratio between total energy consumption and renewable consumption, the system dynamically generates the National Score ($S_\text{nat}$), anchoring the financial quote to the macro reality of the UK energy grid.
