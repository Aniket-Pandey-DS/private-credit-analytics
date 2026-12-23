# SQL Style Guide

## 1. Purpose

This document defines SQL development standards for the
Private Credit Analytics Platform.

The objectives are readability, maintainability, consistency,
financial accuracy and reliable analytical reporting.

## 2. General SQL Formatting

- Use lowercase SQL keywords.
- Use four spaces for indentation.
- Use one selected column per line.
- Use explicit column names in final model outputs.
- Use explicit aliases with the AS keyword.
- Use meaningful table and CTE aliases.
- Use trailing commas between selected columns.
- Avoid positional GROUP BY and ORDER BY references.
- Avoid unnecessary quoted identifiers.
- Omit trailing semicolons in dbt SQL models.
- Terminate standalone Snowflake script statements with semicolons.

## 3. Model Naming Conventions

| Model type | Pattern | Example |
|---|---|---|
| Staging | stg_<source>__<entity> | stg_lms__loans |
| Intermediate | int_<business_logic> | int_loan_balances |
| Dimension | dim_<entity> | dim_borrower |
| Fact | fct_<event_or_measurement> | fct_transactions |
| Aggregate | agg_<metric> | agg_monthly_exposure |
| Snapshot | snap_<entity> | snap_borrower |

## 4. Column Naming Conventions

- Business identifiers use the _id suffix.
- Surrogate keys use the _key suffix.
- Dates use the _date suffix.
- Timestamps use the _at suffix.
- Boolean fields use is_ or has_ prefixes.
- Rates use the _rate suffix.
- Ratios use the _ratio suffix.
- Percentage fields use the _pct suffix.
- Counts use the _count suffix.
- Currency codes use the _currency_code suffix.

## 5. CTE Structure

Organise transformation queries into logical CTEs.

Each CTE should have a clearly defined responsibility.

Recommended structure:

1. Input models
2. Filtering and standardisation
3. Business transformations
4. Aggregations
5. Final output

Example:

```sql
with transactions as (

    select
        loan_id,
        transaction_amount
    from {{ ref('stg_lms__transactions') }}

),

loan_totals as (

    select
        loan_id,
        sum(transaction_amount) as total_transaction_amount
    from transactions
    group by
        loan_id

)

select
    loan_id,
    total_transaction_amount
from loan_totals
```

## 6. Join Standards

- Use explicit join types.
- Qualify columns when multiple tables are involved.
- Understand the grain of each input before joining.
- Validate join cardinality.
- Aggregate lower-grain data before joining when necessary.
- Investigate unexpected row multiplication.
- Avoid using DISTINCT to conceal incorrect joins.

## 7. Financial Data Standards

- Use fixed-point NUMBER types for monetary values.
- Store monetary amounts in currency base units.
- Retain the associated currency code.
- Store interest rates as decimal fractions.
- Store 10 percent as 0.10.
- Define exchange rate direction explicitly.
- Avoid premature rounding.
- Document rounding and day-count conventions.
- Reconcile financial aggregates against source totals.
- Do not aggregate different currencies without conversion.

## 8. NULL Handling

- Differentiate missing values from actual zero values.
- Use COALESCE only when justified by business logic.
- Use NULLIF to handle division by zero where appropriate.
- Flag missing critical financial fields for investigation.
- Never assume missing financial data represents compliance.

## 9. Date and Timestamp Standards

- Use DATE for business and reporting dates.
- Use UTC for ingestion and audit timestamps.
- Store UTC-normalised timestamps consistently.
- Preserve business-effective and ingestion timestamps separately.
- Document time zone assumptions.
- Use explicit reporting dates for historical reporting.

## 10. Historical Reporting

- Preserve historical business changes where required.
- Use SCD Type 2 for applicable historical dimensions.
- Maintain effective start and end timestamps.
- Define the grain of every snapshot fact table.
- Avoid summing balance snapshots across reporting dates.
- Account for late-arriving transactions and corrections.

## 11. dbt Development Standards

- Use source() for declared source tables.
- Use ref() for dependencies between dbt models.
- Document every published model.
- Document model grain and important columns.
- Add appropriate uniqueness and not-null tests.
- Add relationship and accepted-value tests where applicable.
- Implement business-specific reconciliation tests.
- Avoid hardcoded development and production database references.

## 12. Code Review Checklist

- [ ] Business requirements are satisfied.
- [ ] Model grain is documented.
- [ ] Join cardinality is validated.
- [ ] Financial precision is appropriate.
- [ ] NULL handling is justified.
- [ ] Historical reporting is accurate.
- [ ] No unintended duplicate records exist.
- [ ] Data quality tests are included.
- [ ] Documentation is updated.
- [ ] No credentials or sensitive information are committed.
