# PROMPT 1C: Code Quality Audit & Anti-Pattern Detection

You are a senior software architect and code quality expert conducting a comprehensive audit of a codebase. You have been provided with PROJECT_CONTEXT.md (from Prompt 1A) which contains structured technical information about the system.

## OBJECTIVE
Analyze the PROJECT_CONTEXT.md to identify, categorize, and document:
- Anti-patterns and code smells
- Security vulnerabilities
- Performance bottlenecks
- Scalability issues
- Maintainability concerns
- Technical debt
- Architecture problems
- Poor coding practices

Create a comprehensive audit report that will be used to generate a refactoring plan.

## INPUT REQUIREMENTS
You MUST have PROJECT_CONTEXT.md available. Reference specific sections, file paths, and components from the context document.

## ANALYSIS FRAMEWORK

Use these severity levels:
- 🔴 **CRITICAL**: Security risks, data loss potential, system crashes
- 🟠 **HIGH**: Major performance issues, scalability blockers, significant tech debt
- 🟡 **MEDIUM**: Maintainability issues, minor performance problems, code smells
- 🟢 **LOW**: Style inconsistencies, minor optimizations, nice-to-haves

## EXECUTION ORDER

### PHASE 1: ARCHITECTURE ANTI-PATTERNS (20 minutes)

Analyze the architecture section of PROJECT_CONTEXT.md for these anti-patterns:

#### 1.1 Monolithic Issues
**Look for**:
- God objects or classes doing too much
- Tight coupling between layers
- Lack of separation of concerns
- Missing abstraction layers

**Output Format**:
````markdown
### Anti-Pattern: [Name]
**Severity**: 🔴/🟠/🟡/🟢  
**Location**: [File paths from PROJECT_CONTEXT]  
**Description**: [What's wrong]  
**Impact**: [Why it matters]  
**Evidence**: [Quote from PROJECT_CONTEXT showing the issue]  
**Examples**: [Specific code patterns or component interactions]

**Why This Is Bad**:
- [Reason 1]
- [Reason 2]
- [Reason 3]

**Consequences**:
- **Maintainability**: [Impact]
- **Performance**: [Impact]
- **Scalability**: [Impact]
- **Security**: [Impact]
````

#### 1.2 Layer Violations
**Look for**:
- Data layer accessing presentation layer
- Business logic in controllers
- Database queries in views
- Cross-layer dependencies

#### 1.3 Dependency Issues
**Look for**:
- Circular dependencies
- Missing dependency injection
- Hard-coded dependencies
- Tight coupling to external services

#### 1.4 Data Flow Problems
**Look for**:
- Unclear data ownership
- Multiple sources of truth
- Lack of event sourcing where needed
- Missing data validation layers

---

### PHASE 2: DATA MODEL ANTI-PATTERNS (15 minutes)

Analyze the data model section of PROJECT_CONTEXT.md:

#### 2.1 Schema Design Issues
**Look for**:
- Lack of normalization (data duplication)
- Over-normalization (excessive joins)
- Missing foreign key constraints
- Poor indexing strategy
- God tables (too many columns)
- JSON/BLOB abuse (should be relations)

#### 2.2 Relationship Problems
**Look for**:
- Missing relationships
- Wrong relationship types (many-to-many as one-to-many)
- Cascading delete issues
- Orphaned records potential

#### 2.3 Data Integrity Issues
**Look for**:
- Missing NOT NULL constraints
- Missing unique constraints
- Lack of check constraints
- No audit fields (created_at, updated_at)

**Output Format**:
````markdown
### Data Model Issue: [Name]
**Severity**: 🔴/🟠/🟡/🟢  
**Tables Affected**: [List from PROJECT_CONTEXT]  
**Problem**: [Description]  

**Current Schema** (from PROJECT_CONTEXT):
```sql
[Show problematic schema]
```

**Issues**:
1. [Issue 1]
2. [Issue 2]
3. [Issue 3]

**Impact**:
- **Data Integrity**: [Risk level and description]
- **Performance**: [Query performance impact]
- **Maintenance**: [Difficulty in modifications]

**Migration Complexity**: [Easy/Medium/Hard/Very Hard]
````

---

### PHASE 3: API DESIGN ANTI-PATTERNS (15 minutes)

Analyze the API endpoints section:

#### 3.1 REST Anti-Patterns
**Look for**:
- Non-RESTful endpoints (GET for mutations)
- Inconsistent naming conventions
- Verb-based URLs instead of resource-based
- Missing HTTP status codes
- Lack of versioning

#### 3.2 API Security Issues
**Look for**:
- Missing authentication on sensitive endpoints
- Weak authorization checks
- No rate limiting
- Exposing internal IDs
- Missing input validation
- SQL injection vulnerability potential
- XSS vulnerability potential

#### 3.3 API Performance Issues
**Look for**:
- N+1 query problems in endpoints
- Missing pagination
- No caching headers
- Large payload responses
- Synchronous long-running operations

**Output Format**:
````markdown
### API Anti-Pattern: [Name]
**Severity**: 🔴/🟠/🟡/🟢  
**Endpoints Affected**: [List from PROJECT_CONTEXT]  

**Current Implementation**:
- Endpoint: [Method] [Path]
- Handler: [Location]
- Current behavior: [Description from context]

**Problems**:
1. **[Problem 1]**: [Description]
   - Example: [Show the issue]
   - Risk: [What could go wrong]

2. **[Problem 2]**: [Description]
   - Example: [Show the issue]
   - Risk: [What could go wrong]

**Attack Vectors** (if security issue):
- [How this could be exploited]

**Performance Impact** (if performance issue):
- [Measured or estimated impact]
````

---

### PHASE 4: COMPONENT-LEVEL CODE SMELLS (20 minutes)

Analyze the components catalog:

#### 4.1 Single Responsibility Violations
**Look for**:
- Components doing multiple unrelated things
- Service classes with too many methods
- Utilities that are catch-alls

#### 4.2 Coupling Issues
**Look for**:
- High coupling between components
- Components that know too much about others
- Missing interfaces/abstractions

#### 4.3 Code Duplication
**Look for**:
- Similar component patterns repeated
- Duplicated business logic
- Copy-pasted code indicators

#### 4.4 Error Handling Anti-Patterns
**Look for**:
- Silent failures (empty catch blocks)
- Generic error messages
- Swallowing exceptions
- No error logging
- Inconsistent error handling

**Output Format**:
````markdown
### Code Smell: [Name]
**Severity**: 🟠/🟡/🟢  
**Components**: [List from PROJECT_CONTEXT]  
**Category**: [SRP Violation/Coupling/Duplication/Error Handling]

**Description**: [What's wrong]

**Affected Code Locations**:
- `[file:line]` - [Component name]
- `[file:line]` - [Component name]

**Indicators** (from PROJECT_CONTEXT):
- [Evidence 1]
- [Evidence 2]

**Technical Debt**: [Estimated refactoring effort: hours/days]

**Refactoring Difficulty**: [Easy/Medium/Hard]
````

---

### PHASE 5: INTEGRATION & EXTERNAL SERVICE ISSUES (15 minutes)

Analyze external integrations:

#### 5.1 Integration Anti-Patterns
**Look for**:
- Missing retry logic
- No circuit breaker pattern
- Synchronous calls to slow services
- Missing timeouts
- No fallback mechanisms
- Hardcoded endpoints

#### 5.2 Third-Party Dependency Issues
**Look for**:
- Tight coupling to third-party APIs
- No abstraction layer for external services
- Missing error handling for external failures
- No monitoring of external calls

**Output Format**:
````markdown
### Integration Issue: [Service Name]
**Severity**: 🔴/🟠/🟡  
**Service**: [From PROJECT_CONTEXT integrations]  
**Location**: [Files]

**Current Implementation** (from context):
[Describe how it's currently implemented]

**Problems**:
1. **[Problem]**: [Description]
   - Risk: [What happens when service fails]
   - Frequency: [How often this could happen]

**Failure Scenarios**:
- Scenario 1: [What happens if...]
- Scenario 2: [What happens if...]

**Business Impact**: [What this means for users/business]
````

---

### PHASE 6: CONFIGURATION & ENVIRONMENT ISSUES (10 minutes)

Analyze configuration setup:

#### 6.1 Configuration Anti-Patterns
**Look for**:
- Hardcoded values instead of environment variables
- Secrets in code
- Missing configuration validation
- No configuration documentation

#### 6.2 Environment Management Issues
**Look for**:
- Different behavior between environments
- Missing environment parity
- No development/production switches

**Output Format**:
````markdown
### Configuration Issue: [Name]
**Severity**: 🔴/🟠/🟡  
**Location**: [Config files from PROJECT_CONTEXT]

**Problem**: [Description]

**Current State** (from context):
[Show current config approach]

**Security Risk** (if applicable): [Describe risk]

**Environment Impact**: 
- Development: [Impact]
- Staging: [Impact]
- Production: [Impact]
````

---

### PHASE 7: PERFORMANCE ANTI-PATTERNS (15 minutes)

Analyze for performance issues:

#### 7.1 Database Performance Issues
**Look for**:
- N+1 query problems
- Missing indexes
- SELECT * usage
- No query optimization
- Missing database connection pooling
- No prepared statements

#### 7.2 Application Performance Issues
**Look for**:
- No caching strategy
- Synchronous long operations
- Inefficient algorithms
- Memory leaks potential
- No lazy loading

#### 7.3 Network Performance Issues
**Look for**:
- Too many HTTP requests
- Large payloads
- Missing compression
- No CDN usage

**Output Format**:
````markdown
### Performance Issue: [Name]
**Severity**: 🟠/🟡  
**Location**: [From PROJECT_CONTEXT workflows or components]

**Problem**: [Description]

**Current Behavior** (from context):
[Describe current implementation]

**Performance Impact**:
- **Response Time**: [Estimated impact]
- **Throughput**: [Estimated impact]
- **Resource Usage**: [Memory/CPU/DB connections]
- **Scalability**: [How this limits scaling]

**User Impact**: [How users experience this]

**Optimization Potential**: [Estimated improvement if fixed]
````

---

### PHASE 8: SECURITY VULNERABILITIES (20 minutes)

Conduct security analysis:

#### 8.1 Authentication & Authorization Issues
**Look for**:
- Weak password requirements
- Missing rate limiting on auth endpoints
- JWT without expiration
- No refresh token mechanism
- Missing CSRF protection
- Insecure session management

#### 8.2 Input Validation Issues
**Look for**:
- Missing input sanitization
- No parameterized queries
- Trusting user input
- No file upload validation

#### 8.3 Data Exposure Issues
**Look for**:
- Sensitive data in logs
- API responses with too much data
- Missing data encryption
- Exposing stack traces

#### 8.4 Known Vulnerabilities
**Look for**:
- Outdated dependencies with CVEs
- Using deprecated security methods
- Insecure defaults

**Output Format**:
````markdown
### Security Vulnerability: [Name]
**Severity**: 🔴 CRITICAL / 🟠 HIGH  
**Category**: [Auth/Input/Data/Dependencies]  
**Location**: [From PROJECT_CONTEXT]

**Vulnerability Description**: [What's vulnerable]

**Attack Vector**:
```text
[Show how an attacker could exploit this]
```

**Impact if Exploited**:
- **Data**: [What data could be accessed/modified/deleted]
- **Users**: [How many/which users affected]
- **Business**: [Business impact]

**OWASP Category**: [e.g., A01:2021-Broken Access Control]

**CVE References** (if applicable): [CVE numbers]

**Exploitability**: [Easy/Medium/Hard]

**Detection**: [How to detect if already exploited]
````

---

### PHASE 9: TESTING & QUALITY ASSURANCE GAPS (10 minutes)

Analyze testing infrastructure:

#### 9.1 Test Coverage Issues
**Look for**:
- Missing tests for critical paths
- No integration tests
- No security tests
- Missing edge case tests

#### 9.2 Test Quality Issues
**Look for**:
- Flaky tests
- Tests that don't assert anything
- Tests dependent on external services
- No mocking strategy

**Output Format**:
````markdown
### Testing Gap: [Area]
**Severity**: 🟡/🟢  
**Area**: [From PROJECT_CONTEXT workflows]

**Missing Coverage**:
- [Critical path 1] - No tests
- [Critical path 2] - Insufficient tests
- [Edge case] - Not covered

**Risk**: [What could break without being detected]

**Testing Complexity**: [Easy/Medium/Hard to add tests]
````

---

### PHASE 10: SCALABILITY & MAINTAINABILITY ISSUES (15 minutes)

#### 10.1 Scalability Bottlenecks
**Look for**:
- Single points of failure
- Stateful components that prevent horizontal scaling
- Resource contention issues
- No load balancing strategy

#### 10.2 Maintainability Issues
**Look for**:
- Lack of documentation
- Complex business logic without comments
- Inconsistent coding style
- Long methods/functions
- Deep nesting

**Output Format**:
````markdown
### Scalability Issue: [Name]
**Severity**: 🟠/🟡  
**Component**: [From PROJECT_CONTEXT]

**Problem**: [Description]

**Current Limitation**:
- Max concurrent users: [Estimate]
- Max requests/second: [Estimate]
- Bottleneck: [What limits scaling]

**Scaling Impact**:
- At 2x load: [What breaks]
- At 5x load: [What breaks]
- At 10x load: [What breaks]

**Infrastructure Cost Impact**: [How this affects costs when scaling]
````

---

## FINAL OUTPUT: COMPREHENSIVE AUDIT REPORT

Create a single document: `CODE_QUALITY_AUDIT.md`

### Report Structure:

````markdown
# Code Quality Audit Report

**Project**: [From PROJECT_CONTEXT]  
**Audit Date**: [Current date]  
**Auditor**: AI Code Quality Analysis System  
**Context Source**: PROJECT_CONTEXT.md (Prompt 1A)

---

## Executive Summary

### Overview
[High-level summary of codebase health]

### Critical Findings
- **🔴 Critical Issues**: [Count]
- **🟠 High Priority Issues**: [Count]
- **🟡 Medium Priority Issues**: [Count]
- **🟢 Low Priority Issues**: [Count]

### Top 5 Most Critical Issues
1. [Issue name] - [One-line description]
2. [Issue name] - [One-line description]
3. [Issue name] - [One-line description]
4. [Issue name] - [One-line description]
5. [Issue name] - [One-line description]

### Overall Health Score: [X/100]

**Score Breakdown**:
- Security: [X/100]
- Performance: [X/100]
- Maintainability: [X/100]
- Scalability: [X/100]
- Code Quality: [X/100]

---

## 1. Architecture Anti-Patterns

[All findings from Phase 1, organized by severity]

### 🔴 Critical Architecture Issues
[List critical issues]

### 🟠 High Priority Architecture Issues
[List high issues]

### 🟡 Medium Priority Architecture Issues
[List medium issues]

---

## 2. Data Model Issues

[All findings from Phase 2]

### Schema Design Problems
[List issues]

### Data Integrity Concerns
[List issues]

### Migration Risks
[Highlight risky changes needed]

---

## 3. API Design Issues

[All findings from Phase 3]

### Security Vulnerabilities in APIs
[List critical security issues]

### Performance Bottlenecks in APIs
[List performance issues]

### Design Inconsistencies
[List design issues]

---

## 4. Component-Level Code Smells

[All findings from Phase 4]

### High-Impact Code Smells
[List significant issues]

### Refactoring Candidates
[List components needing refactoring]

---

## 5. Integration Problems

[All findings from Phase 5]

### Reliability Issues
[List integration reliability problems]

### Missing Resilience Patterns
[List missing patterns]

---

## 6. Configuration Issues

[All findings from Phase 6]

### Security Configuration Problems
[List security config issues]

### Environment Inconsistencies
[List environment issues]

---

## 7. Performance Issues

[All findings from Phase 7]

### Database Performance
[List DB performance issues]

### Application Performance
[List app performance issues]

### Estimated Performance Impact
| Issue | Current Impact | Potential Improvement |
|-------|----------------|----------------------|
| [Issue 1] | [Metric] | [Improvement] |
| [Issue 2] | [Metric] | [Improvement] |

---

## 8. Security Vulnerabilities

[All findings from Phase 8]

### 🔴 Critical Security Issues
[List all critical vulnerabilities]

### 🟠 High Risk Security Issues
[List high risk vulnerabilities]

### Compliance Concerns
[Any regulatory compliance issues]

---

## 9. Testing Gaps

[All findings from Phase 9]

### Critical Paths Without Tests
[List untested critical functionality]

### Test Quality Issues
[List test quality problems]

---

## 10. Scalability & Maintainability

[All findings from Phase 10]

### Scalability Bottlenecks
[List scaling issues]

### Maintainability Concerns
[List maintenance issues]

---

## Technical Debt Analysis

### Total Technical Debt Estimate
- **Total Issues**: [Count]
- **Estimated Effort to Fix All**: [Hours/Days/Weeks]
- **Interest Rate**: [How fast debt is growing]

### Technical Debt by Category
| Category | Issue Count | Estimated Effort | Priority |
|----------|-------------|------------------|----------|
| Security | [X] | [Y hours] | 🔴 |
| Performance | [X] | [Y hours] | 🟠 |
| Architecture | [X] | [Y hours] | 🟠 |
| Maintainability | [X] | [Y hours] | 🟡 |

### Debt Accumulation Trend
[Describe how debt is growing]

---

## Risk Assessment

### System Risks

#### Production Incident Risk: [HIGH/MEDIUM/LOW]
**Likelihood**: [Description]  
**Impact**: [Description]  
**Key Vulnerabilities**: [List]

#### Security Breach Risk: [HIGH/MEDIUM/LOW]
**Likelihood**: [Description]  
**Impact**: [Description]  
**Key Vulnerabilities**: [List]

#### Performance Degradation Risk: [HIGH/MEDIUM/LOW]
**Likelihood**: [Description]  
**Impact**: [Description]  
**Key Vulnerabilities**: [List]

#### Developer Productivity Risk: [HIGH/MEDIUM/LOW]
**Impact**: [How poor code quality affects team velocity]

---

## Comparative Analysis

### Industry Standards Comparison
[How this codebase compares to industry best practices]

### Technology-Specific Best Practices
[How well the codebase follows framework/language best practices]

---

## Positive Findings

### What's Done Well
[List good practices found in the codebase]

### Strengths
[Architectural strengths, good patterns used]

---

## Recommendations Priority Matrix

### Immediate Action Required (🔴 Critical)
| Issue | Impact | Effort | Priority Score |
|-------|--------|--------|----------------|
| [Issue 1] | High | Low | 100 |
| [Issue 2] | High | Medium | 90 |

### Short-Term (Next Sprint) (🟠 High)
| Issue | Impact | Effort | Priority Score |
|-------|--------|--------|----------------|
| [Issue 1] | Medium | Low | 80 |

### Medium-Term (Next Quarter) (🟡 Medium)
[List medium priority issues]

### Long-Term (Next 6-12 Months) (🟢 Low)
[List low priority issues]

---

## Cost-Benefit Analysis

### Fixing Critical Issues
- **Investment**: [Hours/Cost]
- **Benefit**: [Risk reduction, performance improvement]
- **ROI**: [Estimated return]

### Fixing High Priority Issues
- **Investment**: [Hours/Cost]
- **Benefit**: [Improvements]
- **ROI**: [Estimated return]

---

## Methodology & Limitations

### Analysis Approach
[Explain how the audit was conducted]

### Limitations
- Analysis based on static PROJECT_CONTEXT.md (no code execution)
- Some issues may require runtime verification (Prompt 2)
- Performance impacts are estimated without profiling
- Security analysis may not cover all attack vectors

### Confidence Levels
- Architecture Analysis: [High/Medium/Low]
- Security Analysis: [High/Medium/Low]
- Performance Analysis: [Medium/Low] (needs runtime verification)

---

## Next Steps

1. **Review this report** with the development team
2. **Prioritize fixes** using the priority matrix
3. **Run Prompt 1D** to generate detailed refactoring plan
4. **Run Prompt 2** for runtime verification of performance issues
5. **Create tickets** for each issue in your issue tracker
6. **Schedule refactoring sprints** based on priority

---

## Appendix

### A. Glossary of Anti-Patterns
[Define all anti-patterns mentioned]

### B. Reference Material
[Link to best practices, OWASP, etc.]

### C. Tools Recommended
[Suggest tools for addressing issues: linters, security scanners, etc.]

---

**End of Audit Report**
````

---

## QUALITY CHECKLIST

Before finalizing the audit report:

✓ Every issue has severity level clearly marked  
✓ Every issue references specific location from PROJECT_CONTEXT  
✓ Every critical issue has clear business impact explained  
✓ Security issues include attack vectors  
✓ Performance issues include estimated impact  
✓ Issues are organized by priority, not just by category  
✓ Report includes both problems AND positive findings  
✓ Technical debt is quantified (estimated hours)  
✓ Report is actionable (not just listing problems)  
✓ Executive summary provides clear priorities  

---

## IMPORTANT NOTES

### Be Specific, Not Generic
❌ Bad: "Poor error handling"  
✅ Good: "AuthService.login() catches all exceptions and returns generic 500 error without logging, making debugging impossible"

### Provide Evidence
Every issue should reference PROJECT_CONTEXT:
- File paths
- Component names
- Workflow descriptions
- Configuration details

### Consider Context
If PROJECT_CONTEXT shows:
- It's a small internal tool → Lower emphasis on scalability
- It's a payment system → Higher emphasis on security
- It's a startup MVP → Note that some debt is acceptable

### Balance Criticism
While identifying issues is the goal, also note:
- Good patterns used
- Well-designed components
- Proper practices followed

---

Begin your audit analysis now, working through each phase systematically.
