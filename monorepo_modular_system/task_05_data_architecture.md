# Task 05: Data Architecture

## Objective
Document database strategy, data ownership, and how services share data.

## Prerequisites
- [ ] Read `shared_instructions.md`
- [ ] Task 03 complete (service inventory with databases)

## Time Estimate
25 minutes

---

## Instructions

1. Identify all databases used (from Task 03)
2. Map which service owns which database/schema
3. Document data sharing patterns (API calls vs data replication)
4. Define event schemas if event-driven
5. Note consistency strategy (eventual vs strong)

## Output Format

File: `task_05_data_architecture_OUTPUT.md`

```markdown
# MONOREPO CONTEXT - Task 05 Output

## Database Strategy
[Database-per-service / Shared database / Mixed]

## Service Databases
[For each service with a database, document schema]

## Cross-Service Data Access
[How services get data from other services]

## Data Consistency Strategy
[Eventual/Strong consistency approach]

## Event Schema Definitions
[If event-driven, define event formats]
```

## Quality Checklist
- [ ] All databases identified
- [ ] Data ownership is clear
- [ ] Data sharing patterns documented
- [ ] Event schemas defined (if applicable)
