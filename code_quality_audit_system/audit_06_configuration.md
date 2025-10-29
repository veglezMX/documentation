# Task 06: Configuration & Environment Issues

## Prerequisites
- Read: `shared_audit_instructions.md`
- **REQUIRED**: PROJECT_CONTEXT.md (Configuration section)
- Time: 10 minutes

## Objective
Identify configuration anti-patterns, hardcoded values, secrets management issues, and environment inconsistencies.

## Analysis Areas

### Configuration Anti-Patterns
- Hardcoded values (should be env vars)
- Secrets in code
- Missing config validation
- No documentation

### Environment Management
- Different behavior across environments
- Missing environment parity
- No dev/prod feature flags

## Output Format

```markdown
## Configuration Analysis - Findings

### Summary
- Total Issues: X
- By Severity: 🔴 X, 🟠 X, 🟡 X, 🟢 X

### Critical Issues (🔴)

#### [Issue Name]
**Severity**: 🔴  
**Location**: [Config files from PROJECT_CONTEXT]

**Problem**: [Description]

**Current State**: [From context]

**Security Risk**: [If applicable]
**Technical Debt**: [Hours]
```

## Common Issues
- API keys in source code
- Hardcoded URLs
- Different timeout values per environment
- Missing required env vars

## Quality Checklist
- [ ] References PROJECT_CONTEXT config section
- [ ] Identifies security risks
- [ ] Notes environment discrepancies
