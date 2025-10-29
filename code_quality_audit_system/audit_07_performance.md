# Task 07: Performance Bottlenecks

## Prerequisites
- Read: `shared_audit_instructions.md`
- **REQUIRED**: PROJECT_CONTEXT.md (Workflows, Data Model, API sections)
- Time: 15 minutes

## Objective
Identify performance anti-patterns, slow queries, N+1 problems, and caching gaps.

## Analysis Areas

### Database Performance
- Missing indexes
- N+1 query problems
- Table scans on large tables
- Excessive joins
- Inefficient queries

### Application Performance
- No caching (should cache)
- Over-caching (stale data)
- Synchronous operations (should be async)
- Large response payloads
- Inefficient algorithms

## Output Format

```markdown
## Performance Analysis - Findings

### Summary
- Total Issues: X
- By Severity: 🔴 X, 🟠 X, 🟡 X, 🟢 X

### High Priority Issues (🟠)

#### [Performance Issue]
**Severity**: 🟠  
**Location**: [From PROJECT_CONTEXT Workflows or API]

**Problem**: [Description]

**Evidence from PROJECT_CONTEXT**:
[Show workflow or endpoint with issue]

**Performance Impact**:
- Current: [e.g., "51 queries per request"]
- Expected: [e.g., "2 queries per request"]
- Estimated improvement: [e.g., "25x faster"]

**Technical Debt**: [Hours to optimize]
```

## Common Issues

### N+1 Query
```
Workflow shows:
1. Query orders (1 query)
2. For each order, query items (N queries)
= 1 + N queries instead of 2
```

### Missing Index
```
Table: orders (100K rows)
Query: WHERE status = 'pending'
No index on status column
Result: Full table scan
```

## Quality Checklist
- [ ] References PROJECT_CONTEXT workflows
- [ ] Quantifies impact (queries, time)
- [ ] Provides expected performance
