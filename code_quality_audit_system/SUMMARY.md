# Code Quality Audit System - Quick Reference

## 📦 What's Included (14 files)

### Core Files (3)
- **README.md** - Complete guide (this file's parent)
- **SUMMARY.md** - This quick reference
- **shared_audit_instructions.md** - Standards (READ FIRST!)

### Execution (1)
- **audit_00_orchestrator.md** - Strategies and execution order

### Analysis Tasks (10)
1. **audit_01_architecture.md** - Architecture anti-patterns (20 min)
2. **audit_02_data_model.md** - Database issues (15 min)
3. **audit_03_api_design.md** - API problems (15 min)
4. **audit_04_code_smells.md** - Code quality (20 min)
5. **audit_05_integrations.md** - External services (15 min)
6. **audit_06_configuration.md** - Config issues (10 min)
7. **audit_07_performance.md** - Performance (15 min)
8. **audit_08_security.md** - Security vulnerabilities (20 min)
9. **audit_09_testing.md** - Test coverage (10 min)
10. **audit_10_scalability.md** - Scalability (15 min)

### Assembly (1)
- **audit_11_final_report.md** - Consolidate findings (15 min)

## ⚡ Key Innovation: Parallel Execution

Unlike the context generation system, **audit tasks are independent**:

```
              PROJECT_CONTEXT.md
                      ↓
     ┌────────────────┼────────────────┐
     ↓        ↓       ↓       ↓        ↓
  Task 01  Task 02  ...  Task 09  Task 10
     ↓        ↓       ↓       ↓        ↓
     └────────────────┼────────────────┘
                      ↓
                  Task 11
            (Final Assembly)
```

**Result**: Can audit in ~35 minutes with parallel execution!

## 🚀 Quick Start Options

### Option 1: Sequential (170 min)
Execute Tasks 01→02→...→10→11 in order.
Best for: Single LLM, first-time users.

### Option 2: Parallel (35 min)
Execute Tasks 01-10 simultaneously, then 11.
Best for: Multiple LLMs, urgent audits.

### Option 3: Security Focus (60 min)
Execute Tasks 08→06→03→11 only.
Best for: Pre-launch security review.

### Option 4: Performance Focus (60 min)
Execute Tasks 07→02→03→11 only.
Best for: Slow system investigation.

## 📋 Severity Levels

- 🔴 **CRITICAL** - Fix immediately (security, data loss)
- 🟠 **HIGH** - Fix this sprint (major issues)
- 🟡 **MEDIUM** - Fix next quarter (maintainability)
- 🟢 **LOW** - Backlog (nice-to-haves)

## 📊 What Each Task Finds

| Task | Analyzes | Key Findings |
|------|----------|--------------|
| 01 | Architecture | Layer violations, coupling, god objects |
| 02 | Data Model | Schema issues, missing constraints, indexes |
| 03 | API Design | REST violations, auth gaps, N+1 queries |
| 04 | Code Quality | SRP violations, duplication, error handling |
| 05 | Integrations | Missing retries, no circuit breakers |
| 06 | Configuration | Hardcoded values, secrets in code |
| 07 | Performance | Slow queries, caching gaps, bottlenecks |
| 08 | Security | Auth issues, injection risks, data exposure |
| 09 | Testing | Coverage gaps, untested critical paths |
| 10 | Scalability | Single points of failure, scaling limits |
| 11 | Assembly | Prioritized comprehensive report |

## ⏱️ Time Investment

- **Quick Audit**: 60 min (tasks 01, 08, 07, 11)
- **Standard Audit**: 170 min (all tasks sequential)
- **Parallel Audit**: 35 min (all tasks parallel + assembly)
- **Deep Audit**: 4-6 hours (extended analysis)

## ✅ Prerequisites

**Essential**:
- PROJECT_CONTEXT.md from modular generation system
  - Architecture section
  - Data Model section
  - API Endpoints section
  - Workflows section
  - Configuration section

**Optional**:
- Runtime metrics (if available)
- Previous audit reports

## 📝 Output Structure

**Each Task (01-10)**:
```markdown
## [Task] - Findings
- Summary (counts by severity)
- Critical Issues (🔴)
- High Issues (🟠)
- Medium Issues (🟡)
- Low Issues (🟢)
- Positive Findings
```

**Task 11 (Final Report)**:
```markdown
- Executive Summary (top 5 issues)
- Detailed findings (all categories)
- Technical debt analysis
- Risk assessment
- Prioritization matrix
- Action plan
```

## 🎯 Key Principles

### Every Finding Must Have:
1. **Severity**: 🔴/🟠/🟡/🟢
2. **Location**: Specific path from PROJECT_CONTEXT
3. **Evidence**: Quote from context
4. **Impact**: Quantified (numbers!)
5. **Effort**: Estimated hours/days
6. **Difficulty**: Easy/Medium/Hard

### Be Specific:
❌ "Poor error handling"
✅ "AuthService.login() catches all exceptions without logging, returns generic 500"

### Quantify Impact:
❌ "Performance issue"
✅ "N+1 query: 51 DB calls instead of 2 (25x slower)"

### Provide Evidence:
❌ Generic statement
✅ Quote PROJECT_CONTEXT location

## 🔧 Customization

### By Project Type:
- **Microservices**: Emphasize Task 05
- **Monolith**: Emphasize Task 01
- **API**: Emphasize Task 03
- **Legacy**: Lower bar, focus high-impact

### By Urgency:
- **Pre-launch**: Tasks 08, 06, 03
- **Slow system**: Tasks 07, 02, 03
- **Refactoring**: All tasks
- **Quick check**: Tasks 01, 08, 07

## 📈 After the Audit

1. Review COMPREHENSIVE_AUDIT_REPORT.md
2. Create tickets for 🔴 issues (today!)
3. Schedule sprints for 🟠 issues (this quarter)
4. Plan for 🟡 issues (next quarter)
5. Backlog 🟢 issues
6. Re-audit quarterly

## 💡 Pro Tips

1. Read shared_audit_instructions.md before EVERY task
2. Start with Task 08 (Security) if time-limited
3. Execute tasks independently for objectivity
4. Use PROJECT_CONTEXT locations, not assumptions
5. Quantify everything with numbers
6. Note good practices, not just problems
7. Make findings actionable

## 📚 Documentation Hierarchy

```
SUMMARY.md (You are here)
    ├── Quick reference
    └── Fast navigation
    
README.md
    ├── Complete guide
    ├── Detailed strategies
    └── Examples
    
shared_audit_instructions.md
    ├── Severity definitions
    ├── Output format
    └── Quality standards
    
audit_00_orchestrator.md
    ├── Execution strategies
    ├── Dependencies
    └── Assembly process
    
audit_01-11_*.md
    └── Individual task instructions
```

## 🚦 Execution Checklist

**Before Starting**:
- [ ] Have PROJECT_CONTEXT.md ready
- [ ] Read shared_audit_instructions.md
- [ ] Choose execution strategy

**During Execution**:
- [ ] Follow task instructions
- [ ] Reference PROJECT_CONTEXT for everything
- [ ] Quantify impact
- [ ] Estimate effort

**After Completion**:
- [ ] All 11 tasks completed
- [ ] Findings have severity levels
- [ ] Evidence from PROJECT_CONTEXT cited
- [ ] Final report assembled
- [ ] Action plan created

## 🎓 Common Patterns

### Security Audit Focus
```
1. Task 08: Security (20 min)
2. Task 06: Configuration (10 min)
3. Task 03: API security (15 min)
4. Task 11: Report (15 min)
Total: 60 minutes
```

### Performance Audit Focus
```
1. Task 07: Performance (15 min)
2. Task 02: Database (15 min)
3. Task 03: API performance (15 min)
4. Task 11: Report (15 min)
Total: 60 minutes
```

### Full Audit (Parallel)
```
Phase 1: Tasks 01-10 simultaneously (20 min)
Phase 2: Task 11 assembly (15 min)
Total: 35 minutes
```

---

**Total Files**: 14
**Total Lines**: ~3,000 lines of instructions
**Expected Output**: 50-200 page comprehensive audit report
**Time Saved**: ~135 minutes with parallel execution
