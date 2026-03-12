This guide maps out the primary functional workflows of the Green FinTech BaaS platform. Understanding these Sequence Diagrams is critical for frontend developers integrating the API, as they illustrate exactly how the FastAPI routing layer delegates tasks, manages caching (Redis), and enforces database state (PostgreSQL).

_**Note:** User Flow Diagrams are available within the repository's code, following `docs/user_flow/`._

---

## 🏢 Journey 1: Corporate Onboarding & Verification

The foundation of the platform requires ingesting a legally verified corporate entity. The API strictly forbids creating a company that does not exist on the UK Companies House registry.

### Flow Diagram

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant API as FastAPI Router
    participant Auth as Security Dependency
    participant Svc as CompanyService
    participant OC as OpenCorporates API
    participant DB as PostgreSQL
    participant Cache as Redis

    Client->>API: POST /companies/ + X-API-Key Header
    API->>Auth: verify_api_key()
    
    alt Invalid/Missing Key
        Auth-->>API: raise HTTPException
        API-->>Client: 401 Unauthorized
    else Valid Key
        Auth-->>API: Proceed
        API->>Svc: register_company("00445790")
        
        Svc->>DB: Check if company exists
        alt Exists in DB
            DB-->>Svc: Return existing Company
        else Not in DB
            Svc->>OC: GET /companies/gb/00445790
            OC-->>Svc: 200 OK (JSON Payload)
            Svc->>DB: INSERT INTO companies
            DB-->>Svc: Return instantiated Company
        end

        Svc-->>API: Return Company object

        rect rgb(200, 150, 255)
        Note over API, Cache: Aggressive Cache Invalidation
        API->>Cache: DEL companies:list:*
        API->>Cache: DEL companies:csv
        end

        API-->>Client: 201 Created (Company JSON)
    end

```

### Explanation

1. **Request:** The client submits a UK Companies House ID.
2. **Idempotency Check:** The system first checks PostgreSQL. If the company is already registered, it short-circuits and prevents duplicate external API calls.
3. **External Verification:** If it's a new entity, the service queries OpenCorporates. If OpenCorporates returns a 404, the FastAPI router aborts the process and returns a `400 Bad Request` to the client.
4. **Invalidation:** Because a new company alters the total directory, the API explicitly purges the paginated `companies:list:*` and bulk `companies:csv` cache keys in Redis before responding.

---

## 📊 Journey 2: ESG Data Ingestion (Idempotent Submissions)

To calculate an SLL loan, the client must submit audited yearly ESG data. The system enforces a strict "One Report Per Year" business rule to prevent statistical duplication.

### Flow Diagram

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant API as FastAPI Router
    participant DB as PostgreSQL
    participant Cache as Redis

    Client->>API: POST /companies/1/metrics {year: 2024, emissions: 250.0}

    API->>DB: Check Parent Entity (Company ID: 1)
    alt Parent Not Found
        DB-->>API: None
        API-->>Client: 404 Not Found
    else Parent Exists
        API->>DB: INSERT INTO environmental_metrics

        alt Constraint Violation (Year 2024 already exists)
            DB-->>API: IntegrityError (uq_company_year)
            API-->>Client: 409 Conflict
        else Success
            DB-->>API: Return Metric Object
            API->>Cache: DEL company:1:metrics
            API-->>Client: 201 Created
        end
    end

```

### Explanation

1. **Parent Entity Validation:** Before parsing the payload, the API verifies the `company_id` exists. If not, it safely returns a `404 Not Found`.
2. **Database Constraint:** The API attempts to insert the record. If the client accidentally submits two reports for the same `reporting_year`, PostgreSQL's composite unique constraint triggers an `IntegrityError`. The API catches this and translates it into a standard `409 Conflict`.
3. **Targeted Invalidation:** Upon success, only the specific cache key for that company's metrics (`company:1:metrics`) is invalidated, leaving the rest of the global cache intact.

---

## 🧮 Journey 3: The SLL Calculation Engine (The "Golden Flow")

This is the most complex journey in the system. The client requests a loan simulation, which triggers the core mathematical algorithm, cross-referencing private corporate data against public UK Gov benchmarks.

### Flow Diagram

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant API as FastAPI Router
    participant Math as LoanSimulationService
    participant DB as PostgreSQL
    participant PDF as PDFService
    participant Cache as Redis

    Client->>API: POST /companies/1/simulate-loan {amount: 2.5M, term: 60}

    API->>Math: generate_quote(company_id=1)
    Math->>DB: Query Company Location & Latest ESG Metrics
    DB-->>Math: Return Data
    Math->>DB: Query UK Grid & Regional Emissions Baselines
    DB-->>Math: Return Baselines

    Note over Math: Calculate EPS & Margin Ratchet

    Math->>DB: INSERT INTO loan_simulations (esg_score, applied_rate)
    DB-->>Math: Return Simulation ID
    Math-->>API: Return Simulation Object
    API-->>Client: 201 Created (Simulation JSON)

    %% Client requests the PDF subsequently
    Client->>API: GET /companies/1/simulate-loan/1/pdf
    API->>Cache: GET simulation:1:pdf

    alt Cache Miss
        Cache-->>API: None
        API->>PDF: generate_loan_quote_pdf(Company, Simulation)
        Note over PDF: Render ReportLab Binary Stream
        PDF-->>API: Return PDF Bytes
        API->>Cache: SETEX simulation:1:pdf (Base64 Encoded, 24h TTL)
        API-->>Client: 200 OK (application/pdf)
    else Cache Hit
        Cache-->>API: Base64 String
        API-->>Client: 200 OK (Decoded application/pdf)
    end

```

### Explanation

1. **Data Aggregation:** The `LoanSimulationService` gathers the company's submitted metrics and fetches the corresponding environmental baselines from the static lookup tables (`national_energy`, `regional_emissions`).
2. **Execution:** The math engine computes the Environmental Performance Score (EPS) and calculates the exact basis-point discount (Margin Ratchet).
3. **Persistence:** The quote is saved as an immutable ledger entry in the database.
4. **PDF Generation (Cache-Aside):** When the client requests the formal PDF quote, the API checks Redis. Rendering PDFs is CPU-heavy; by converting the binary byte stream to Base64 and storing it in Redis, subsequent downloads drop from ~400ms to <10ms.

---

## 🗑️ Journey 4: The Right to Erasure (Cascading Deletes)

To comply with GDPR and banking regulations, hard-deleting a corporate entity must completely wipe all associated data traces from both the permanent storage and the ephemeral cache.

### Flow Diagram

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant API as FastAPI Router
    participant DB as PostgreSQL
    participant Cache as Redis

    Client->>API: DELETE /companies/1

    API->>DB: SELECT id FROM loan_simulations WHERE company_id = 1
    DB-->>API: [sim_id_1, sim_id_2]

    Note over DB: PostgreSQL Native CASCADE
    API->>DB: DELETE FROM companies WHERE id = 1
    DB-->>API: Success (Company, Metrics, and Simulations destroyed)

    Note over API, Cache: Purging the Ephemeral State
    API->>Cache: DEL company:1
    API->>Cache: DEL company:1:metrics
    API->>Cache: DEL companies:list:*
    API->>Cache: DEL companies:csv
    API->>Cache: DEL simulation:1:pdf
    API->>Cache: DEL simulation:2:pdf

    API-->>Client: 204 No Content

```

### Explanation

1. **Pre-Flight Check:** Before deleting the company, the API queries the database for all attached `LoanSimulation` IDs. We need these IDs to hunt down the "Zombie PDFs" stored in Redis.
2. **Relational Cascade:** The API issues a single `DELETE` command to PostgreSQL. Thanks to `ON DELETE CASCADE` defined in our SQLAlchemy models, PostgreSQL automatically destroys all attached metrics and SLL quotes.
3. **Cache Synchronization:** The API systematically purges every Redis key that contained fragments of this company's data, ensuring complete data erasure across the entire backend architecture.
