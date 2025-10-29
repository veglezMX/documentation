# Task 05: Integration & External Service Issues

## Prerequisites
- Read: `shared_audit_instructions.md`
- **REQUIRED**: PROJECT_CONTEXT.md (External Integrations, Dependencies sections)
- Time: 15 minutes

## Objective
Identify integration anti-patterns, resilience issues, and third-party dependency problems.

## Analysis Areas

### Integration Anti-Patterns
- Missing retry logic
- No circuit breaker pattern
- Synchronous calls to slow services
- Missing timeouts
- No fallback mechanisms
- Hardcoded endpoints

### Third-Party Issues
- Tight coupling to external APIs
- No abstraction layer
- Missing error handling
- No monitoring

## Output Format

```markdown
## Integration Analysis - Findings

### Summary
- Total Issues: X
- By Severity: 🔴 X, 🟠 X, 🟡 X, 🟢 X

### Critical Issues (🔴)

#### [Service Name] Integration Issue
**Severity**: 🔴  
**Service**: [From PROJECT_CONTEXT integrations]  
**Location**: [Files]

**Current Implementation**: [From context]

**Problems**:
1. **[Problem]**: [Description]
   - Risk: [What happens when service fails]
   - Frequency: [Likelihood]

**Failure Scenarios**:
- Scenario 1: [Impact]
- Scenario 2: [Impact]

**Business Impact**: [User/business consequence]
**Technical Debt**: [Hours to implement resilience]
**Difficulty**: [Easy/Medium/Hard]
```

## Common Issues
- Stripe payment fails → order stuck in pending
- Email service down → registration fails
- S3 upload timeout → entire request fails

## Quality Checklist
- [ ] References PROJECT_CONTEXT integrations
- [ ] Identifies failure scenarios
- [ ] Quantifies business impact
