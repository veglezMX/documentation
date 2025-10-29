# Code Quality Audit - Orchestration Guide

## Overview
This modular audit system analyzes PROJECT_CONTEXT.md to identify anti-patterns, security vulnerabilities, performance issues, and technical debt. The audit is split into 11 atomic tasks that can be executed independently.

## System Architecture

```
PROJECT_CONTEXT.md (INPUT - Required)
    ↓
┌─────────────────────────────────────────┐
│  Tasks 01-10: Specialized Analysis      │
│  (Can run in parallel)                  │
│  - Each analyzes specific aspect        │
│  - Each produces findings               │
└─────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────┐
│  Task 11: Final Report Assembly         │
│  (Requires all task outputs)            │
│  - Consolidates findings                │
│  - Prioritizes issues                   │
│  - Creates executive summary            │
└─────────────────────────────────────────┘
    ↓
COMPREHENSIVE_AUDIT_REPORT.md (OUTPUT)
```

## File Structure

```
audit_system/
├── shared_audit_instructions.md    # Common standards (read first!)
├── audit_00_orchestrator.md        # This file
├── audit_01_architecture.md        # Architecture anti-patterns (20 min)
├── audit_02_data_model.md         # Data model issues (15 min)
├── audit_03_api_design.md         # API anti-patterns (15 min)
├── audit_04_code_smells.md        # Component-level smells (20 min)
├── audit_05_integrations.md       # Integration issues (15 min)
├── audit_06_configuration.md      # Config & environment (10 min)
├── audit_07_performance.md        # Performance bottlenecks (15 min)
├── audit_08_security.md           # Security vulnerabilities (20 min)
├── audit_09_testing.md            # Testing gaps (10 min)
├── audit_10_scalability.md        # Scalability & maintainability (15 min)
└── audit_11_final_report.md       # Report assembly (15 min)
```

**Total Time**: ~170 minutes (2.8 hours) sequential, ~20 minutes parallel + 15 min assembly

## Task Dependencies

### Phase 1: Analysis Tasks (Parallel Execution Possible)
All analysis tasks (01-10) are **independent** and can run in parallel:

```
                    PROJECT_CONTEXT.md
                           ↓
        ┌──────────────────┼──────────────────┐
        ↓         ↓        ↓        ↓         ↓
    Task 01   Task 02   Task 03  Task 04   Task 05
    Task 06   Task 07   Task 08  Task 09   Task 10
        ↓         ↓        ↓        ↓         ↓
        └──────────────────┼──────────────────┘
                           ↓
                       Task 11
                    (Final Assembly)
```

### Phase 2: Assembly (Sequential)
Task 11 **requires all outputs** from tasks 01-10.

## Execution Strategies

### Strategy 1: Sequential (Simplest)
Execute tasks 01-11 in order. Good for:
- First-time users
- Single-LLM execution
- When context needs to be maintained

**Time**: ~170 minutes

### Strategy 2: Parallel (Fastest)
Execute tasks 01-10 simultaneously, then Task 11. Good for:
- Multiple LLM instances
- Team collaboration (assign tasks)
- Urgent audits

**Time**: ~35 minutes (20 min analysis + 15 min assembly)

### Strategy 3: Phased (Balanced)
Execute in logical groups:

**Phase A** (Critical path - 55 min):
- Task 08 (Security)
- Task 07 (Performance)
- Task 01 (Architecture)

**Phase B** (High value - 50 min):
- Task 03 (API Design)
- Task 04 (Code Smells)
- Task 02 (Data Model)

**Phase C** (Supporting - 50 min):
- Task 05 (Integrations)
- Task 06 (Configuration)
- Task 09 (Testing)
- Task 10 (Scalability)

**Phase D** (Assembly - 15 min):
- Task 11 (Final Report)

### Strategy 4: Focused Audit
Execute only specific tasks for targeted analysis:

**Security Audit**: Tasks 08, 06, 03
**Performance Audit**: Tasks 07, 02, 03
**Architecture Review**: Tasks 01, 04, 10
**Quick Assessment**: Tasks 01, 08, 07, 11

## Task Descriptions

| Task | Focus Area | Output | Time | Can Skip? |
|------|-----------|--------|------|-----------|
| 01 | Architecture anti-patterns | Layer violations, coupling, design issues | 20 min | No |
| 02 | Data model issues | Schema problems, relationships, integrity | 15 min | Only if no DB |
| 03 | API design problems | REST violations, security, performance | 15 min | Only if no API |
| 04 | Code smells | SRP violations, duplication, error handling | 20 min | No |
| 05 | Integration issues | External service problems, resilience | 15 min | If no integrations |
| 06 | Configuration problems | Hardcoded values, secrets, env issues | 10 min | No |
| 07 | Performance bottlenecks | Slow queries, N+1, caching gaps | 15 min | No |
| 08 | Security vulnerabilities | Auth, injection, exposure issues | 20 min | No (Critical) |
| 09 | Testing gaps | Missing tests, poor coverage | 10 min | If tests exist |
| 10 | Scalability/maintainability | Scaling limits, maintenance issues | 15 min | For MVPs |
| 11 | Final report assembly | Consolidated report with priorities | 15 min | No |

## Input Requirements

### Essential Input
- **PROJECT_CONTEXT.md** - Generated from the modular context system
  - Must include: Architecture, Data Model, API Endpoints, Dependencies, Workflows, Configuration

### Optional Inputs
- Runtime metrics (if available)
- Previous audit reports (for comparison)
- Team feedback on known issues

## Output Structure

Each task (01-10) produces:
```markdown
## [Task Name] - Findings

### Summary
- Total Issues: X
- By Severity: 🔴 X, 🟠 X, 🟡 X, 🟢 X

### Critical Issues
[List 🔴 issues]

### High Priority Issues
[List 🟠 issues]

### Medium Priority Issues
[List 🟡 issues]

### Low Priority Issues
[List 🟢 issues]

### Positive Findings
[Good practices noted]
```

Task 11 combines all findings into:
- Executive summary
- Prioritized issue list
- Technical debt analysis
- Risk assessment
- Recommendations matrix
- Cost-benefit analysis

## Assembly Process

### Method 1: Manual Compilation
1. Execute tasks 01-10
2. Save each output
3. Provide all outputs to Task 11
4. Task 11 generates final report

### Method 2: Automated
```bash
# Execute all tasks
for i in {01..10}; do
    execute_task audit_${i}_*.md > output_${i}.md
done

# Assemble final report
execute_task audit_11_final_report.md \
    --inputs output_*.md \
    > COMPREHENSIVE_AUDIT_REPORT.md
```

## Quality Verification

After completing all tasks, verify:
- [ ] All 11 tasks executed
- [ ] Each finding has severity level
- [ ] All findings reference PROJECT_CONTEXT locations
- [ ] Critical issues have clear business impact
- [ ] Technical debt is quantified
- [ ] Final report includes executive summary
- [ ] Recommendations are prioritized
- [ ] Report is actionable

## Customization Guide

### For Different Project Types

**Microservices**: 
- Emphasize Task 05 (Integrations)
- Add distributed tracing analysis to Task 08

**Monoliths**:
- Emphasize Task 01 (Architecture)
- Focus on modularity in Task 04

**APIs Only**:
- Emphasize Task 03 (API Design)
- Can skip frontend-related analysis

**Legacy Systems**:
- Lower bar for "good practices"
- Focus on highest impact issues only
- Emphasize incremental improvement

### Adjusting Depth

**Quick Audit** (60 min):
- Tasks 01, 08, 07, 11 only

**Standard Audit** (170 min):
- All tasks, standard depth

**Deep Audit** (4-6 hours):
- All tasks with extended analysis
- Add code examples to findings
- Include refactoring pseudocode

## Common Issues & Solutions

**Issue**: PROJECT_CONTEXT is incomplete
**Solution**: Run modular context generation first, ensure all sections present

**Issue**: Too many findings (overwhelming)
**Solution**: Task 11 will prioritize; focus on 🔴 and 🟠 only initially

**Issue**: Conflicting findings between tasks
**Solution**: Task 11 resolves conflicts and consolidates related issues

**Issue**: Cannot estimate technical debt
**Solution**: Use ranges (4-8 hours) and note assumptions

## Best Practices

1. **Read shared_audit_instructions.md first** - Every time, for every task
2. **Start with security (Task 08) if time is limited**
3. **Execute independently** - Don't let one task's findings bias another
4. **Be specific** - Always reference PROJECT_CONTEXT locations
5. **Quantify impact** - Numbers make findings actionable
6. **Balance criticism** - Note good practices too
7. **Think holistically** - Consider task 11 assembly from the start

## Next Steps After Audit

1. Review COMPREHENSIVE_AUDIT_REPORT.md with team
2. Create tickets for 🔴 issues immediately
3. Schedule refactoring sprints for 🟠 issues
4. Plan architectural improvements for 🟡 issues
5. Track progress and re-audit quarterly

---

**Ready to begin?**
1. Ensure PROJECT_CONTEXT.md is available
2. Read shared_audit_instructions.md
3. Start with Task 01 (or your chosen strategy)
4. Execute tasks systematically
5. Generate final report with Task 11
