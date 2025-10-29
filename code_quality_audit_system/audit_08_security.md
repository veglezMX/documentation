# Task 08: Security Vulnerabilities

## Prerequisites
- Read: `shared_audit_instructions.md`
- **REQUIRED**: PROJECT_CONTEXT.md (API, Authentication, Configuration sections)
- Time: 20 minutes

## Objective
Identify security vulnerabilities, authentication/authorization issues, and data exposure risks.

## Analysis Areas

### Authentication Issues
- Missing authentication
- Weak password requirements
- No MFA
- Session management problems

### Authorization Issues
- Missing role checks
- Horizontal privilege escalation
- Vertical privilege escalation
- IDOR vulnerabilities

### Injection Vulnerabilities
- SQL injection potential
- NoSQL injection
- Command injection
- XSS potential

### Data Exposure
- Sensitive data in logs
- Sensitive data in URLs
- Excessive data in responses
- Missing encryption

## Output Format

```markdown
## Security Analysis - Findings

### Summary
- Total Issues: X
- By Severity: 🔴 X, 🟠 X, 🟡 X, 🟢 X

### CRITICAL Security Issues (🔴)

#### [Vulnerability Name]
**Severity**: 🔴  
**Location**: [API endpoint or component from PROJECT_CONTEXT]

**Vulnerability**: [Type - SQLi, XSS, etc.]

**Evidence from PROJECT_CONTEXT**:
[Show endpoint or workflow with issue]

**Attack Vector**:
1. [Step 1 of exploit]
2. [Step 2 of exploit]
3. [Impact]

**Affected Users/Data**: [Scope]
**CVSS Score**: [If applicable]

**Technical Debt**: [Hours to fix]
**Priority**: [IMMEDIATE/HIGH]
```

## Common Vulnerabilities

### Missing Authentication
```
POST /api/users/:id/delete  # No auth!
```

### SQL Injection
```
Query uses string concatenation with user input
```

### IDOR
```
GET /api/orders/123
No check if order belongs to requesting user
```

## Quality Checklist
- [ ] References PROJECT_CONTEXT API/auth
- [ ] Provides attack scenarios
- [ ] Quantifies data at risk
- [ ] Marks CRITICAL appropriately
