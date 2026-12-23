# Contribution Guidelines

## 1. Development Workflow

All development activities should be associated with
a GitHub issue containing clear requirements and
acceptance criteria.

The standard workflow is:

1. Create or select a GitHub issue.
2. Synchronise the local main branch.
3. Create a feature branch.
4. Implement the required changes.
5. Validate the implementation.
6. Update relevant documentation.
7. Commit and push changes.
8. Open a pull request.
9. Complete code review.
10. Merge approved changes.
11. Close the associated issue.

## 2. Branching Strategy

The main branch contains integrated project changes.

Create development branches from the latest main branch.

### Branch naming

```text
feature/PCA-XXX-description
fix/PCA-XXX-description
refactor/PCA-XXX-description
docs/PCA-XXX-description
```

### Example

```bash
git switch main
git pull --ff-only origin main
git switch -c feature/PCA-002-business-requirements
```

## 3. Commit Conventions

Use Conventional Commits.

| Type | Purpose |
|---|---|
| feat | Introduce functionality |
| fix | Resolve a defect |
| docs | Update documentation |
| test | Add or update tests |
| refactor | Improve implementation |
| perf | Improve performance |
| chore | Maintain project configuration |
| ci | Update CI/CD workflows |

### Examples

```text
feat: implement loan balance calculation
fix: prevent duplicate transaction ingestion
docs: document portfolio exposure metrics
test: validate borrower referential integrity
```

Each commit should represent a logical unit of work.

## 4. SQL Development

All SQL contributions must follow the
[SQL Style Guide](docs/SQL_STYLE_GUIDE.md).

Developers should:

- Define model grain before implementation.
- Use descriptive model and column names.
- Validate join cardinality.
- Avoid unnecessary transformations.
- Document financial calculation assumptions.
- Use appropriate financial data types.
- Consider historical reporting requirements.

## 5. Data Quality

Where applicable, validate:

- Primary key uniqueness.
- Mandatory field completeness.
- Referential integrity.
- Accepted values.
- Financial reconciliation.
- Source freshness.
- Incremental load correctness.
- Idempotency.

## 6. Security

Never commit:

- Passwords or access tokens.
- Private authentication keys.
- Snowflake connection credentials.
- Local environment files.
- Personal or confidential financial data.

Use environment variables and approved local
configuration mechanisms for credentials.

## 7. Pull Requests

Pull requests should include:

- Associated GitHub issue.
- Business context.
- Summary of changes.
- Testing evidence.
- Data quality considerations.
- Documentation updates.
- Potential risks and rollback approach.

## 8. Definition of Done

A development task is complete when:

- Acceptance criteria have been satisfied.
- Implementation has been validated.
- Relevant documentation has been updated.
- Code review has been completed.
- Required automated checks have passed.
- Changes have been merged into main.
- The associated issue has been closed.
