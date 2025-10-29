# Task 09: Testing Gaps

## Prerequisites
- Read: `shared_audit_instructions.md`
- **REQUIRED**: PROJECT_CONTEXT.md (Testing, Workflows sections)
- Time: 10 minutes

## Objective
Identify critical paths without tests, test quality issues, and coverage gaps.

## Analysis Areas

### Coverage Gaps
- Critical workflows without tests
- Security-sensitive code untested
- Error handling untested
- Edge cases not covered

### Test Quality
- Flaky tests
- Tests that don't assert anything
- Tests that test implementation, not behavior
- Slow tests

## Output Format

```markdown
## Testing Analysis - Findings

### Summary
- Total Issues: X
- By Severity: 🔴 X, 🟠 X, 🟡 X, 🟢 X

### Critical Gaps (🔴)

#### Untested Critical Path: [Name]
**Severity**: 🔴  
**Location**: [From PROJECT_CONTEXT Workflows]

**Risk**: [What could break without tests]

**Coverage**: [Current state from PROJECT_CONTEXT Testing section]

**Technical Debt**: [Hours to write tests]
```

## Common Issues
- Payment processing not tested
- Authentication logic not tested
- Data migration scripts not tested

## Quality Checklist
- [ ] References PROJECT_CONTEXT workflows
- [ ] Identifies highest-risk untested areas
- [ ] Notes from Testing section of context
