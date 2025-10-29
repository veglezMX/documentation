# Task 03: API Design Anti-Patterns Analysis

## Prerequisites
- Read: `shared_audit_instructions.md`
- **REQUIRED**: PROJECT_CONTEXT.md (API Endpoints section)
- Time: 15 minutes

## Objective
Identify REST anti-patterns, security issues, performance problems, and design inconsistencies in API endpoints.

## Analysis Areas

### 1. REST Anti-Patterns
**Look for**:
- Non-RESTful endpoints (GET for mutations)
- Verb-based URLs (`/getUser` instead of `GET /users/:id`)
- Inconsistent naming
- Wrong HTTP methods
- Missing status codes (everything returns 200)
- Lack of versioning

### 2. Security Issues
**Look for**:
- Missing authentication on sensitive endpoints
- Weak authorization (no role checks)
- No rate limiting
- Exposing internal IDs
- Missing input validation
- SQL injection potential
- XSS vulnerability potential
- CSRF vulnerability
- Sensitive data in URLs/logs

### 3. Performance Issues
**Look for**:
- N+1 query problems
- Missing pagination (returns all records)
- No caching headers
- Large payloads (returning unnecessary data)
- Synchronous long operations (should be async)
- No query optimization

### 4. Design Inconsistencies
**Look for**:
- Inconsistent response formats
- Inconsistent error handling
- Inconsistent authentication across endpoints
- Poor API discoverability

## Output Format

```markdown
## API Design Analysis - Findings

### Summary
- Total Issues: X  
- By Severity: 🔴 X, 🟠 X, 🟡 X, 🟢 X

### Critical Issues (🔴)

#### [Issue Name]
**Severity**: 🔴  
**Endpoints Affected**: [List from PROJECT_CONTEXT API section]

**Current Implementation**:
- Endpoint: [Method] [Path]
- Handler: [Location]
- Current behavior: [From context]

**Problems**:
1. **[Problem]**: [Description]
   - Example: [Specific issue]
   - Risk: [What could go wrong]

**Attack Vector** (if security):
[How this could be exploited]

**Performance Impact** (if performance):
[Measured/estimated impact, e.g., "50 queries instead of 1"]

**Technical Debt**: [Hours to fix]
**Difficulty**: [Easy/Medium/Hard]

---

[Repeat for all findings]

### Positive Findings
- [Well-designed endpoints]
- [Good security practices]
```

## Common Issues

### Authentication Missing
```
POST /api/users/:id/delete  # No auth check!
```

### Wrong HTTP Method
```
GET /api/createOrder  # Should be POST
```

### Non-RESTful Design
```
POST /api/getUserData  # Should be GET /api/users/:id
```

### N+1 Query
```
GET /api/orders  # Returns 100 orders
For each order, queries order_items (100 queries)
Total: 101 queries instead of 2
```

## Quality Checklist
- [ ] References specific endpoints from PROJECT_CONTEXT
- [ ] Shows current vs. expected behavior
- [ ] Quantifies security/performance impact
- [ ] Provides attack scenarios for security issues
- [ ] Estimates fix complexity
