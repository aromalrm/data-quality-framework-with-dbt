# Data Quality Framework with dbt and DuckDB

A compact, reusable example of testing source data with dbt. It combines built-in constraints, `dbt-expectations`, custom generic tests, and source freshness checks against a local DuckDB database.

![dbt](https://img.shields.io/badge/dbt-1.7+-FF694B?logo=dbt&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-Embedded_SQL-FFF000?logo=duckdb&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)

## Framework overview

```mermaid
flowchart LR
    S[(DuckDB<br/>quote_services)] --> D[dbt source definitions]
    D --> B[Built-in tests]
    D --> E[dbt-expectations]
    D --> C[Custom generic tests]
    D --> F[Freshness checks]
    B --> R[Test results]
    E --> R
    C --> R
    F --> R
    R --> Q{Quality gate}
    Q -->|pass| P[Trusted downstream data]
    Q -->|fail/warn| A[Investigate source records]
```

## Validation coverage

```mermaid
mindmap
  root((Data quality))
    Uniqueness
      employee_id
    Format
      AU/NZ phone numbers
      company addresses
    Accepted values
      material names
    Business rules
      quote lifecycle order
      maximum job hours
      company-to-state mapping
    Freshness
      warn after 14 days
      error after 16 days
```

| Source | Check | Test type |
|---|---|---|
| `customer.phone_number` | Matches Australian or New Zealand international format | `dbt-expectations` regex |
| `material.material_name` | Belongs to the approved material set | `dbt-expectations` accepted values |
| `employee.employee_id` | Contains no duplicate IDs | Built-in `unique` |
| `quote` | A won date must follow its approved date | Custom generic test |
| `job_hours` | Hours stay within job-specific thresholds | Custom generic test |
| `customer_info` | Known companies map to the expected state | Custom generic test |
| `quote_customer_location.address` | Address matches the required structure | Custom generic test |
| `quote_jobs` | Loaded data stays within freshness thresholds | Source freshness |

## Project structure

```text
data-quality-framework-with-dbt/
├── data/company_database.duckdb
├── models/schemas.yml
├── macros/
│   ├── validate_company_state.sql
│   ├── validate_job_hours.sql
│   └── validate_quote_status.sql
├── tests/generic/validate_company_address.sql
├── dbt_project.yml
├── profiles.yml
├── packages.yml
├── docker-compose.yml
├── Dockerfile
└── requirements.txt
```

## Quick start with Docker

### Prerequisites

- Docker with Compose support
- Git

```bash
git clone https://github.com/aromalrm/data-quality-framework-with-dbt.git
cd data-quality-framework-with-dbt
docker compose build
docker compose run --rm dbt deps
docker compose run --rm dbt debug
docker compose run --rm dbt test
```

The repository provides `profiles.yml`; the container reads it from `/usr/app/dbt` through `DBT_PROFILES_DIR`.

## Run locally

Python 3.9+ is compatible with the supplied Docker image. Create an isolated environment, install dependencies, and fetch dbt packages:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
dbt deps
dbt debug --profiles-dir .
dbt test --profiles-dir .
```

On Windows PowerShell, use `.venv\Scripts\Activate.ps1`.

## Useful commands

```bash
# Run every source test
dbt test --profiles-dir .

# Test one source table
dbt test --select source:company_database.quote --profiles-dir .

# Check configured source freshness
dbt source freshness --profiles-dir .

# Build browsable dbt documentation
dbt docs generate --profiles-dir .
dbt docs serve --profiles-dir .
```

## How custom tests work

Each custom test returns only invalid rows. dbt interprets an empty result set as a pass and one or more returned rows as a failure. This keeps business rules readable SQL while allowing the same test to participate in dbt's standard selection, logging, and CI workflows.

```mermaid
flowchart TD
    M[Source relation] --> V[Validation CTE]
    V --> I[Filter invalid records]
    I --> Z{Rows returned?}
    Z -->|No| PASS[Test passes]
    Z -->|Yes| FAIL[Test fails with evidence]
```

## Extending the framework

1. Define a table under `sources:` in `models/schemas.yml`.
2. Attach built-in or package tests at table or column level.
3. Add reusable business rules as `{% test ... %}` macros.
4. Run `dbt test` locally before placing the command in CI.
5. Persist test failures with dbt's `store_failures` option when investigation history is required.

## Tech stack

dbt Core · dbt-duckdb · DuckDB · dbt-expectations · Docker Compose · SQL · Jinja
