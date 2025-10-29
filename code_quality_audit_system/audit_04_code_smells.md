# Task 04: Component-Level Code Smells

## Prerequisites
- Read: `shared_audit_instructions.md`
- **REQUIRED**: PROJECT_CONTEXT.md (Components, Workflows sections)
- Time: 20 minutes

## Objective
Identify Single Responsibility violations, coupling issues, code duplication, and error handling anti-patterns.

## Analysis Areas

### 1. SRP Violations
**Look for**:
- Components doing multiple unrelated things
- Service classes with 10+ methods
- Utility classes that are catch-alls
- Components with multiple reasons to change

### 2. Coupling Issues
**Look for**:
- High coupling between components
- Components knowing too much about others
- Missing interfaces/abstractions
- Direct dependencies on concrete classes

### 3. Code Duplication
**Look for**:
- Similar patterns in multiple components
- Duplicated business logic
- Copy-pasted code indicators
- Repeated validation logic

### 4. Error Handling
**Look for**:
- Silent failures (empty catch blocks)
- Generic error messages
- Swallowing exceptions
- No error logging
- Inconsistent error handling patterns

## Output Format

```markdown
## Code Smells Analysis - Findings

### Summary
- Total Issues: X
- By Severity: 🔴 X, 🟠 X, 🟡 X, 🟢 X

### High Priority Issues (🟠)

#### [Code Smell Name]
**Severity**: 🟠  
**Components**: [From PROJECT_CONTEXT]  
**Category**: [SRP/Coupling/Duplication/Error Handling]

**Description**: [What's wrong]

**Evidence from PROJECT_CONTEXT**:
- Location: [File:line]
- Indicators: [What shows this issue]

**Technical Debt**: [Hours to refactor]
**Refactoring Difficulty**: [Easy/Medium/Hard]

---

[Repeat for all findings]

### Positive Findings
- [Well-structured components]
- [Good error handling examples]
```

## Common Smells

### God Class
- 20+ methods
- Handles multiple concerns
- Hard to test

### Feature Envy
- Class constantly uses methods from another class
- Should move functionality

### Shotgun Surgery
- Single change requires modifications in many files
- Poor cohesion

### Inconsistent Error Handling
```
Service A: throws exceptions
Service B: returns error objects
Service C: returns null
```

## Quality Checklist
- [ ] References specific components from PROJECT_CONTEXT
- [ ] Shows impact on maintainability
- [ ] Estimates refactoring effort realistically
- [ ] Identifies patterns, not just instances
