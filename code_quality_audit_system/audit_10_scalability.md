# Task 10: Scalability & Maintainability

## Prerequisites
- Read: `shared_audit_instructions.md`
- **REQUIRED**: PROJECT_CONTEXT.md (Architecture, Deployment sections)
- Time: 15 minutes

## Objective
Identify scalability bottlenecks and maintainability concerns that will impact future growth.

## Analysis Areas

### Scalability Issues
- Single points of failure
- Stateful architecture
- Database bottlenecks
- No horizontal scaling
- Resource contention

### Maintainability Issues
- Poor documentation
- Complex deployment
- No monitoring/observability
- High coupling (changes are risky)

## Output Format

```markdown
## Scalability & Maintainability - Findings

### Summary
- Total Issues: X
- By Severity: 🔴 X, 🟠 X, 🟡 X, 🟢 X

### High Priority Issues (🟠)

#### [Scalability Issue]
**Severity**: 🟠  
**Location**: [From PROJECT_CONTEXT]

**Problem**: [Description]

**Current Scale**: [Users, requests, data size]
**Breaking Point**: [When will this fail]

**Technical Debt**: [Hours to fix]
```

## Common Issues
- Shared state prevents horizontal scaling
- Database not sharded
- No caching layer
- Monolithic deployment

## Quality Checklist
- [ ] Identifies scaling limits
- [ ] References PROJECT_CONTEXT architecture
- [ ] Estimates breaking points
