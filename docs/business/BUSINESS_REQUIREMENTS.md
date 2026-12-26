# Business Requirements Document

## Document Information

| Attribute | Value |
|---|---|
| Project | Private Credit Analytics Platform |
| Organisation | Meridian Capital |
| Document ID | PCA-BRD-001 |
| Version | 0.1 |
| Status | Draft |
| Associated Ticket | PCA-002 |
| Owner | Analytics Engineering |

## 1. Executive Summary

Meridian Capital manages multiple private credit investment
funds across industries and geographies.

The organisation requires a centralised analytics platform
to integrate investment-related data, improve reporting
consistency and support financial and credit risk monitoring.

The platform will provide governed analytical datasets,
historical reporting capabilities and standardised business
metrics.

All data used in this project is synthetic.

## 2. Problem Statement

The existing reporting environment faces the following
challenges:

- Investment data is distributed across multiple systems.
- Portfolio and Finance reports contain inconsistent balances.
- Covenant monitoring requires manual intervention.
- Historical borrower information is difficult to retrieve.
- Transaction corrections and late arrivals create discrepancies.
- Financial metrics lack centralised definitions.
- Business reporting depends on repetitive manual processes.

## 3. Business Objectives

- Establish consistent investment reporting.
- Improve visibility into portfolio exposure.
- Enable historical point-in-time analysis.
- Automate credit risk monitoring.
- Improve financial reconciliation.
- Reduce manual reporting dependencies.
- Establish governed datasets for future AI use cases.

## 4. Stakeholders

| Stakeholder | Business Responsibility |
|---|---|
| Portfolio Management | Investment performance and exposure |
| Credit Risk | Borrower financial health and compliance |
| Finance | Financial reconciliation and income |
| Operations | Transaction processing and settlements |
| Investor Relations | Fund and investor reporting |
| Data and AI | Data governance and analytics enablement |

## 5. Project Scope

### 5.1 In Scope

- Borrower master data
- Fund and investor information
- Investment opportunities and deals
- Financing facilities
- Loan agreements
- Fund-level investment positions
- Disbursements and repayments
- Interest accruals and payments
- Borrower financial statements
- Credit rating history
- Covenant definitions and compliance
- Historical investment valuations
- Currency conversion
- Portfolio analytics
- Data quality and reconciliation
- Semantic modelling
- Business intelligence reporting

### 5.2 Out of Scope

- Actual investment execution
- Real money settlement
- Automated lending decisions
- Production regulatory submissions
- Real customer or investor information
- Production accounting system replacement

## 6. Functional Requirements

### 6.1 Portfolio Management

| ID | Requirement |
|---|---|
| PM-001 | Calculate funded portfolio exposure |
| PM-002 | Calculate borrower-level exposure |
| PM-003 | Calculate fund-level exposure |
| PM-004 | Calculate industry concentration |
| PM-005 | Report loan maturity distribution |
| PM-006 | Support historical portfolio reporting |
| PM-007 | Report undrawn commitments |

### 6.2 Risk Management

| ID | Requirement |
|---|---|
| RM-001 | Maintain historical borrower financials |
| RM-002 | Calculate debt-to-EBITDA ratios |
| RM-003 | Calculate interest coverage ratios |
| RM-004 | Monitor covenant compliance |
| RM-005 | Maintain credit rating history |
| RM-006 | Identify financial deterioration |
| RM-007 | Maintain historical covenant thresholds |

### 6.3 Finance

| ID | Requirement |
|---|---|
| FIN-001 | Calculate outstanding principal |
| FIN-002 | Calculate interest income |
| FIN-003 | Track cash interest received |
| FIN-004 | Reconcile financial balances |
| FIN-005 | Support historical restatements |
| FIN-006 | Support multiple currencies |
| FIN-007 | Maintain historical investment valuations |

### 6.4 Operations

| ID | Requirement |
|---|---|
| OPS-001 | Detect duplicate transactions |
| OPS-002 | Identify missing mandatory data |
| OPS-003 | Handle late-arriving transactions |
| OPS-004 | Process transaction corrections |
| OPS-005 | Monitor source data freshness |
| OPS-006 | Maintain pipeline execution history |

### 6.5 Investment Lifecycle

| ID | Requirement |
|---|---|
| INV-001 | Track investment opportunities |
| INV-002 | Track investment approval status |
| INV-003 | Maintain financing facilities and loans |
| INV-004 | Track fund-level investment allocations |
| INV-005 | Track investment closure and repayments |

## 7. Non-Functional Requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-001 | Freshness | Daily reporting by 08:00 IST |
| NFR-002 | Retention | Five years of historical reporting |
| NFR-003 | Performance | Target dashboard queries under 5 seconds |
| NFR-004 | Reliability | Idempotent ingestion and transformations |
| NFR-005 | Security | Role-based access control |
| NFR-006 | Auditability | Traceability to source records |
| NFR-007 | Maintainability | Documented SQL engineering standards |
| NFR-008 | Accuracy | Reconciliation against source control totals |

Performance targets will be validated against documented
warehouse sizes, dataset volumes and test conditions.

## 8. Business Rules

### BR-001: Funded Exposure

Funded exposure represents the outstanding principal
attributable to an investment position on the reporting date.

Undrawn commitments must be reported separately.

### BR-002: Outstanding Principal

Closing principal equals opening principal plus
disbursements minus principal repayments plus signed
principal adjustments.

Cash interest payments do not reduce principal.

### BR-003: Investment Allocation

A loan may be held by multiple funds.

Fund-level exposure must use the principal attributable
to the individual fund.

The entire loan balance must not be repeated for every fund.

### BR-004: Leverage Ratio

Leverage ratio equals total debt divided by EBITDA,
using the applicable contractual definitions.

Zero, negative or missing EBITDA requires review.

### BR-005: Interest Coverage Ratio

Interest coverage equals EBITDA divided by interest
expense for the agreed financial period.

Zero or missing interest expense requires separate handling.

### BR-006: Covenant Compliance

Covenant compliance must be evaluated against the
contractual threshold effective on the testing date.

Missing inputs must be flagged for review.

### BR-007: Historical Reporting

Business-effective dates and system ingestion timestamps
must be preserved separately.

Historical corrections must remain traceable.

### BR-008: Currency Conversion

Original currency amounts must be retained.

USD will be the management reporting currency.

Currency conversion must use an approved exchange rate
appropriate to the metric and reporting period.

### BR-009: Interest Recognition

Interest earned and cash interest received must be
maintained as separate financial measures.

### BR-010: Balance Aggregation

Outstanding balance snapshots must not be summed
across reporting dates.

## 9. Reporting Requirements

### Portfolio Overview

- Total funded exposure
- Undrawn commitments
- Fund-wise exposure
- Borrower concentration
- Industry concentration
- Maturity distribution

### Credit Risk Monitoring

- Leverage ratio
- Interest coverage ratio
- Covenant compliance
- Credit rating changes
- Borrower deterioration

### Investment Performance

- Interest income
- Accrued interest
- Principal repayments
- Investment fair value
- Realised and unrealised gains and losses

## 10. Acceptance Scenarios

| ID | Scenario | Expected Result |
|---|---|---|
| AC-001 | Principal 500, repayment 100 | Outstanding balance 400 |
| AC-002 | Principal 500, cash interest paid 20 | Outstanding balance 500 |
| AC-003 | Loan allocated 250, 150 and 100 | Total exposure 500 |
| AC-004 | Debt 1100, EBITDA 400 | Leverage ratio 2.75 |
| AC-005 | Leverage 4.4, maximum allowed 4 | Covenant breach |
| AC-006 | Missing EBITDA | Review required |
| AC-007 | Identical transaction file loaded twice | No duplicate movements |
| AC-008 | Late principal repayment received | Correct affected historical balances |

## 11. Assumptions

- All financial records are synthetic.
- Initial processing follows a daily batch schedule.
- Source systems provide identifiable business keys.
- Each monetary amount has an associated currency.
- Each investment position belongs to an identifiable fund.
- Historical changes are available or captured during ingestion.

## 12. Open Questions

- Which day-count conventions apply to each loan?
- How should non-performing loans affect interest recognition?
- Which exchange rates apply on non-business days?
- What reconciliation tolerances are acceptable?
- How should amended covenant agreements be versioned?
- Which reporting periods may be restated?
- How should partial ownership changes be represented?

## 13. Success Criteria

- Financial measures reconcile to validated source records.
- Historical portfolio positions are reproducible.
- Duplicate transaction ingestion does not change balances.
- Covenant breaches are identified correctly.
- Common business metrics have documented definitions.
- Business users can access appropriate analytical reports.
