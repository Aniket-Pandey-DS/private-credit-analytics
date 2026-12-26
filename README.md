# Private Credit Analytics Platform

A SQL-first analytics engineering platform built using Snowflake,
dbt and Power BI to support private credit investment analytics,
portfolio monitoring and credit risk reporting.

## 1. Project Overview

Meridian Capital is a fictional investment management firm
managing multiple private credit funds.

The organisation receives financial and investment data from
multiple operational systems. These datasets require integration,
standardisation and validation before they can support reliable
business reporting.

This project simulates the development of an enterprise
analytics platform for private credit investments.

All financial and business data used in this project is synthetic.

## 2. Business Objectives

- Establish consistent investment and portfolio reporting.
- Provide visibility into borrower financial health.
- Monitor outstanding principal and portfolio exposure.
- Identify covenant breaches and credit deterioration.
- Support historical and point-in-time reporting.
- Standardise business metrics through semantic modelling.
- Prepare governed datasets for AI-enabled analytics.
- Automate data quality validation and reconciliation.

## 3. Business Stakeholders

| Stakeholder | Responsibilities |
|---|---|
| Portfolio Management | Investment monitoring and exposure |
| Risk Management | Credit risk and covenant monitoring |
| Finance | Interest income and reconciliation |
| Operations | Transactions and settlements |
| Investor Relations | Fund performance reporting |
| Data and AI | Analytics infrastructure and governance |

## 4. Technology Stack

| Technology | Purpose |
|---|---|
| SQL | Primary transformation language |
| Snowflake | Cloud data warehouse |
| dbt Core | Data transformation and testing |
| Python | Supporting automation |
| Power BI | Reporting and visualisation |
| GitHub Actions | Continuous integration |
| uv | Dependency management |
| VS Code | Development environment |

## 5. Target Architecture

```mermaid
flowchart TD
    A["Source Systems"] --> B["Snowflake RAW"]
    B --> C["dbt Staging"]
    C --> D["Intermediate Models"]
    D --> E["Dimensional Data Marts"]
    E --> F["Semantic Layer"]
    F --> G["Power BI"]
    F --> H["AI-enabled Analytics"]
```

## 6. Data Architecture

| Layer | Responsibility |
|---|---|
| RAW | Preserve ingested source data |
| STAGING | Clean and standardise source records |
| INTERMEDIATE | Implement reusable business transformations |
| MARTS | Publish facts and dimensions |
| SEMANTIC | Define business metrics and aggregation rules |
| AUDIT | Track pipeline execution and data quality |

## 7. Planned Analytics Capabilities

### Portfolio Analytics

- Outstanding principal
- Portfolio exposure
- Industry concentration
- Borrower concentration
- Maturity distribution

### Credit Risk Analytics

- Debt-to-EBITDA ratio
- Interest coverage ratio
- Covenant compliance
- Credit rating movements
- Borrower financial performance

### Financial Analytics

- Interest income
- Accrued interest
- Principal repayments
- Investment fair value
- Realised and unrealised gains and losses

## 8. Repository Structure

| Directory | Purpose |
|---|---|
| docs/ | Business and technical documentation |
| snowflake/ | Warehouse configuration and ingestion SQL |
| dbt/ | Transformation models, tests and macros |
| scripts/ | Supporting automation |
| powerbi/ | Business intelligence artefacts |
| data/samples/ | Synthetic sample data |
| .github/ | CI workflows and contribution templates |

## 9. Local Development Setup

### Prerequisites

- Git
- Python 3.12
- uv
- VS Code
- WSL2 Ubuntu or another compatible environment

A Snowflake account will be required for warehouse development.

### Clone the repository

```bash
git clone https://github.com/Aniket-Pandey-DS/private-credit-analytics.git
cd private-credit-analytics
```

### Install dependencies

```bash
uv sync --locked
```

### Activate the virtual environment

```bash
source .venv/bin/activate
```

### Validate the environment

```bash
python --version
uv lock --check
```

Snowflake and dbt configuration instructions will be added
during their respective implementation phases.

## 10. Engineering Standards

- SQL-first development.
- Issue-based feature branches.
- Conventional commit messages.
- Pull request-based integration.
- Automated data quality testing.
- Explicit model grain and metric definitions.
- Reproducible development environments.
- Secure credential management.

## 11. Documentation

- [SQL Style Guide](docs/SQL_STYLE_GUIDE.md)
- [Contribution Guidelines](CONTRIBUTING.md)
- [Changelog](CHANGELOG.md)
- [Business Requirements](docs/business/BUSINESS_REQUIREMENTS.md)
- [Business Glossary](docs/business/BUSINESS_GLOSSARY.md)
- [Source System Inventory](docs/data_dictionary/SOURCE_SYSTEMS.md)

## 12. Project Status

| Phase | Status |
|---|---|
| Repository and development setup | Completed |
| Business requirements | In progress |
| Snowflake infrastructure | Planned |
| dbt configuration | Planned |
| Data ingestion | Planned |
| Dimensional modelling | Planned |
| Semantic modelling | Planned |
| BI and reporting | Planned |
| CI/CD | Planned |

## 13. Data Privacy

This is an independent educational and portfolio project.

All organisations, borrowers, investments and financial
transactions used in the implementation are fictional.

No proprietary employer data, confidential information,
production credentials or internal company code is included.
