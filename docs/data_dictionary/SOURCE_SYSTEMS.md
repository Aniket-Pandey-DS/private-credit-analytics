# Source System Inventory

## Document Information

| Attribute | Value |
|---|---|
| Project | Private Credit Analytics Platform |
| Organisation | Meridian Capital |
| Document ID | PCA-SSI-001 |
| Version | 0.1 |
| Status | Draft |
| Associated Ticket | PCA-002 |
| Owner | Analytics Engineering |

## 1. Purpose

This document identifies the source systems used by
the Private Credit Analytics Platform.

It establishes source ownership, expected data delivery
formats, ingestion frequencies and authoritative
business data sources.

All source systems and datasets are simulated.

## 2. Source System Inventory

| Code | System | Owner | Format | Frequency |
|---|---|---|---|---|
| CRM | Customer Relationship Management | Origination | CSV | Daily |
| LMS | Loan Management System | Loan Operations | CSV | Daily |
| PMS | Portfolio Management System | Portfolio Management | CSV | Daily |
| FAS | Fund Accounting System | Finance | CSV | Daily |
| RMS | Risk Management System | Credit Risk | JSON | Quarterly and event-driven |
| VAL | Valuation System | Valuation | CSV | Monthly |
| MKT | Market Data Provider | External Provider | JSON | Daily |

## 3. Source Entities

### 3.1 CRM

Responsible for borrower identity and investment
opportunity tracking.

| Source Entity | Description |
|---|---|
| borrowers | Borrower master information |
| deals | Investment opportunities |
| deal_status_history | Historical deal stages |

### 3.2 LMS

Responsible for contractual lending arrangements
and loan servicing information.

| Source Entity | Description |
|---|---|
| facilities | Financing agreements |
| loans | Loan contractual details |
| loan_transactions | Principal and servicing movements |
| repayment_schedules | Contractual repayment schedules |
| interest_rate_history | Historical applicable interest rates |
| covenants | Contractual covenant definitions and versions |

### 3.3 PMS

Responsible for investment ownership and portfolio
allocations.

| Source Entity | Description |
|---|---|
| funds | Fund master information |
| portfolios | Portfolio definitions |
| investment_positions | Fund ownership of investments |
| position_transactions | Investment allocation movements |

### 3.4 FAS

Responsible for accounting balances, investor capital
and financial transactions.

| Source Entity | Description |
|---|---|
| accounting_entries | Financial accounting records |
| interest_accruals | Recognised interest accruals |
| cash_payments | Settled cash movements |
| fund_balances | Accounting balance snapshots |
| investors | Investor master information |
| capital_transactions | Capital calls, contributions and distributions |

### 3.5 RMS

Responsible for borrower financial information and
credit risk monitoring.

| Source Entity | Description |
|---|---|
| borrower_financials | Periodic financial statements |
| credit_rating_history | Historical borrower credit ratings |
| risk_assessments | Borrower risk assessments |
| watchlist | Enhanced monitoring records |
| covenant_test_results | Reported covenant testing results |

### 3.6 VAL

Responsible for investment valuation information.

| Source Entity | Description |
|---|---|
| investment_valuations | Historical investment fair values |
| valuation_methods | Valuation methodology reference data |

### 3.7 MKT

Responsible for external financial market reference data.

| Source Entity | Description |
|---|---|
| exchange_rates | Historical currency exchange rates |
| benchmark_rates | Reference interest rates |

## 4. Source of Record Matrix

| Business Entity | Authoritative Source |
|---|---|
| Borrower identity | CRM |
| Deal lifecycle | CRM |
| Facility agreement | LMS |
| Loan transactions | LMS |
| Loan contractual interest rates | LMS |
| Covenant definitions | LMS |
| Fund details | PMS |
| Portfolio ownership | PMS |
| Investment allocations | PMS |
| Accounting balances | FAS |
| Recognised interest income | FAS |
| Cash settlements | FAS |
| Investor capital movements | FAS |
| Borrower financial statements | RMS |
| Credit ratings | RMS |
| Credit risk assessments | RMS |
| Investment fair values | VAL |
| Exchange rates | MKT |
| Benchmark interest rates | MKT |

## 5. Target Ingestion Architecture

```mermaid
flowchart TD
    CRM --> STAGE
    LMS --> STAGE
    PMS --> STAGE
    FAS --> STAGE
    RMS --> STAGE
    VAL --> STAGE
    MKT --> STAGE

    STAGE["Snowflake Internal Stages"]
    STAGE --> RAW["RAW Schema"]
    RAW --> STG["dbt Staging Models"]
    STG --> INT["Intermediate Models"]
    INT --> MART["Dimensional Data Marts"]
```

## 6. Ingestion Standards

- Preserve original source records.
- Maintain source system identifiers.
- Capture ingestion timestamps in UTC.
- Retain source file names and batch identifiers.
- Preserve business-effective dates.
- Detect duplicate records.
- Support historical corrections.
- Maintain an audit trail for ingestion batches.
- Validate source completeness and freshness.
- Support safe reprocessing of source files.

## 7. Standard Ingestion Metadata

The following metadata fields are proposed for
raw ingestion tables.

| Column | Description |
|---|---|
| source_system | Originating system code |
| source_file_name | Original source file |
| source_row_number | Record number within the file |
| batch_id | Unique ingestion batch identifier |
| ingested_at | UTC ingestion timestamp |
| source_updated_at | Source modification timestamp, if available |
| record_hash | Fingerprint used for change detection |

## 8. Reconciliation Requirements

| Source A | Source B | Reconciliation Purpose |
|---|---|---|
| LMS | PMS | Loan principal against allocated fund positions |
| LMS | FAS | Contractual balances against accounting records |
| PMS | VAL | Investment position and valuation coverage |
| LMS | RMS | Contractual covenant limits against tested results |
| PMS | FAS | Investment balances against accounting balances |

Reconciliation must consider applicable ownership,
reporting dates, currencies, valuation bases and timing
differences.

Unexplained discrepancies must be recorded for investigation.

## 9. Source Data Contracts

Detailed specifications will be maintained in
SOURCE_DATA_CONTRACTS.md.

Each data contract will define:

- Source owner
- Dataset purpose
- Dataset grain
- Primary business key
- Required columns
- Data types
- Nullability
- Accepted values
- Delivery frequency
- Delivery format
- Data quality rules
- Historical correction behaviour

## 10. Implementation Notes

The source inventory represents the target project scope.

Initial implementation will prioritise borrowers,
facilities, loans, transactions, investment positions,
borrower financials, covenant definitions and valuations.

Additional entities will be implemented progressively.
