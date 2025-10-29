# Task 02: Data Model Anti-Patterns Analysis

## Prerequisites
- Read: `shared_audit_instructions.md`
- **REQUIRED**: PROJECT_CONTEXT.md (Data Model section)
- Time: 15 minutes

## Objective
Identify database schema design issues, relationship problems, data integrity concerns, and normalization/denormalization issues.

## Analysis Areas

### 1. Schema Design Issues
**Look for**:
- Lack of normalization (duplicate data)
- Over-normalization (excessive joins needed)
- Missing foreign key constraints
- Poor indexing strategy
- God tables (20+ columns)
- JSON/BLOB abuse (should be proper relations)
- Wrong data types
- Missing audit fields

### 2. Relationship Problems
**Look for**:
- Missing relationships between related entities
- Wrong cardinality (should be many-to-many but implemented as one-to-many)
- Cascading delete issues
- Orphaned records potential
- Circular references

### 3. Data Integrity
**Look for**:
- Missing NOT NULL constraints
- Missing UNIQUE constraints
- Lack of CHECK constraints
- No default values where needed
- Weak type constraints

### 4. Performance Issues
**Look for**:
- Missing indexes on foreign keys
- Missing indexes on frequently filtered columns
- Over-indexing (too many indexes)
- No compound indexes where needed

## Output Format

```markdown
## Data Model Analysis - Findings

### Summary
- Total Issues: X
- By Severity: 🔴 X, 🟠 X, 🟡 X, 🟢 X

### Critical Issues (🔴)

#### [Table/Schema Issue]
**Severity**: 🔴  
**Tables Affected**: [From PROJECT_CONTEXT Data Model section]  
**Category**: [Schema Design/Relationships/Integrity/Performance]

**Current Schema** (from PROJECT_CONTEXT):
```sql
[Show problematic schema]
```

**Problems**:
1. [Problem 1 with specific impact]
2. [Problem 2 with specific impact]

**Impact**:
- **Data Integrity**: [Risk level - e.g., "High - orphaned records likely"]
- **Performance**: [e.g., "Table scans on 100K+ rows"]
- **Maintenance**: [e.g., "Schema changes require coordinated deployment"]

**Migration Complexity**: [Easy/Medium/Hard/Very Hard]
**Technical Debt**: [X hours for migration + testing]

---

[Repeat for all findings]

### Positive Findings
- [Well-designed schemas]
- [Good use of constraints]
```

## Common Issues

### Missing Foreign Keys
- Orphaned records possible
- No referential integrity
- Manual cleanup required

### Over-Normalized
- Simple queries require 5+ joins
- Performance suffers
- Complex query logic

### Under-Normalized
- Duplicate data everywhere
- Update anomalies
- Data inconsistency

### JSON Abuse
- Queryability issues
- Index limitations
- Schema evolution problems

## Quality Checklist
- [ ] References specific tables from PROJECT_CONTEXT
- [ ] Shows actual schema from context
- [ ] Quantifies data integrity risk
- [ ] Estimates migration complexity
- [ ] Considers production data impact
