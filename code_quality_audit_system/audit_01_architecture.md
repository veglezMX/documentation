# Task 01: Architecture Anti-Patterns Analysis

## Prerequisites
- Read: `shared_audit_instructions.md`
- **REQUIRED**: PROJECT_CONTEXT.md (Architecture section)
- Time: 20 minutes

## Objective
Identify architectural anti-patterns, layer violations, coupling issues, and structural problems that impact maintainability, scalability, and reliability.

## Input Sections from PROJECT_CONTEXT
- Architecture Overview (layers, patterns, entry points)
- Directory Structure
- Component catalog
- Critical Workflows (for understanding dependencies)

## Analysis Framework

### 1. Monolithic Issues

**What to Look For**:
- God objects or classes doing too much
- Single files with 500+ lines or 10+ responsibilities
- Tight coupling between layers
- Lack of separation of concerns
- Missing abstraction layers

**Evidence in PROJECT_CONTEXT**:
- Large service classes with many methods
- Controllers calling repositories directly
- Business logic in controller

s
- Single configuration file for entire system

### 2. Layer Violations

**What to Look For**:
- Data access layer accessing presentation layer
- Business logic implemented in controllers
- Database queries in views/templates
- Cross-layer dependencies (skipping layers)
- Circular dependencies between layers

**Check Architecture Diagram**:
- Do arrows go both ways? (Bad)
- Does data layer know about presentation? (Bad)
- Do workflows skip the service layer? (Bad)

### 3. Dependency Issues

**What to Look For**:
- Circular dependencies (A depends on B, B depends on A)
- Missing dependency injection (new instances everywhere)
- Hard-coded dependencies (direct imports of concrete classes)
- Tight coupling to external services (no interfaces/abstractions)
- Global state or singletons misused

### 4. Data Flow Problems

**What to Look For**:
- Unclear data ownership (who owns what data?)
- Multiple sources of truth (same data in multiple places)
- Lack of clear boundaries between domains
- Missing data validation at boundaries

## Output Format

```markdown
## Architecture Analysis - Findings

### Summary
- **Total Issues Found**: X
- **Critical (🔴)**: X
- **High (🟠)**: X
- **Medium (🟡)**: X
- **Low (🟢)**: X

### Critical Issues (🔴)

#### [Issue Name]
**Severity**: 🔴  
**Location**: [Specific files/components from PROJECT_CONTEXT]  
**Category**: [Monolithic/Layer Violation/Dependency/Data Flow]

**Description**: [Clear explanation]

**Evidence from PROJECT_CONTEXT**:
```
[Quote relevant section showing the issue]
```

**Why This Is Bad**:
- [Reason 1]
- [Reason 2]
- [Reason 3]

**Consequences**:
- **Maintainability**: [Specific impact]
- **Performance**: [Specific impact]
- **Scalability**: [Specific impact]
- **Security**: [Specific impact]

**Technical Debt**: [X hours/days]
**Refactoring Difficulty**: [Easy/Medium/Hard/Very Hard]

---

### High Priority Issues (🟠)
[Repeat format for each issue]

### Medium Priority Issues (🟡)
[Repeat format for each issue]

### Low Priority Issues (🟢)
[Repeat format for each issue]

### Positive Findings
- [Good architectural decisions noted]
- [Well-implemented patterns]
- [Proper separation of concerns examples]
```

## Common Anti-Patterns to Identify

### God Object
- Service class with 15+ methods
- Component handling multiple unrelated concerns
- File over 1000 lines

### Spaghetti Architecture
- No clear layers
- Components calling each other randomly
- Circular dependencies

### Big Ball of Mud
- No organizing principles
- Everything coupled to everything
- No boundaries

### Vendor Lock-in
- Tight coupling to AWS/Azure/GCP services
- No abstraction over external services
- Direct usage of third-party SDKs everywhere

### Distributed Monolith
- Microservices that must deploy together
- Shared database across "services"
- Chatty inter-service communication

## Quality Checklist
- [ ] All issues reference specific locations from PROJECT_CONTEXT
- [ ] Severity matches actual business/technical impact
- [ ] Evidence is quoted or clearly referenced
- [ ] Impact is quantified where possible
- [ ] Refactoring difficulty is realistic
- [ ] Positive findings are also noted

## Example Finding

```markdown
### God Service Class - OrderService
**Severity**: 🟠  
**Location**: `src/services/OrderService.js` (PROJECT_CONTEXT Architecture section shows 18 methods)  
**Category**: Monolithic / SRP Violation

**Description**: OrderService handles order creation, payment processing, inventory management, email notifications, and report generation - violating Single Responsibility Principle.

**Evidence from PROJECT_CONTEXT**:
> OrderService (src/services/) - Components: 18 service classes
> OrderService.createOrder() orchestrates: validation, inventory check, payment, email, analytics

**Why This Is Bad**:
- Changes to payment logic require testing email functionality
- Cannot reuse inventory management independently
- Hard to test due to multiple dependencies
- Becomes bottleneck as team grows

**Consequences**:
- **Maintainability**: 8/10 impact - Every feature touches this class
- **Performance**: 4/10 impact - Cannot optimize specific concerns independently
- **Scalability**: 7/10 impact - Team cannot work in parallel on order features
- **Security**: 3/10 impact - Payment logic mixed with other code increases audit surface

**Technical Debt**: 16-24 hours to split into OrderService, PaymentService, InventoryService, NotificationService
**Refactoring Difficulty**: Medium (requires interface extraction, no data migration)
```
