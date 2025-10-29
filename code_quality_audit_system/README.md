# Code Quality Audit System - Modular Approach

## Overview

This modular system performs comprehensive code quality audits by breaking down the analysis into 11 specialized, atomic tasks. Each task focuses on a specific aspect of code quality and can be executed independently to prevent LLM overload.

## Key Innovation

**Parallel Execution**: Unlike the PROJECT_CONTEXT generation system, audit tasks are mostly **independent** and can run in parallel. Only Task 11 (Final Assembly) requires outputs from all other tasks.

## File Structure

```
audit_system/
├── README.md                         # This file
├── SUMMARY.md                         # Quick reference guide
├── shared_audit_instructions.md      # Common standards (READ FIRST!)
├── audit_00_orchestrator.md          # Execution strategies
│
├── audit_01_architecture.md          # Architecture anti-patterns (20 min)
├── audit_02_data_model.md           # Database schema issues (15 min)
├── audit_03_api_design.md           # API anti-patterns (15 min)
├── audit_04_code_smells.md          # Component-level smells (20 min)
├── audit_05_integrations.md         # External service issues (15 min)
├── audit_06_configuration.md        # Config & environment (10 min)
├── audit_07_performance.md          # Performance bottlenecks (15 min)
├── audit_08_security.md             # Security vulnerabilities (20 min)
├── audit_09_testing.md              # Testing gaps (10 min)
├── audit_10_scalability.md          # Scalability & maintainability (15 min)
│
└── audit_11_final_report.md         # Report assembly (15 min)
```

**Total Time**: ~170 minutes sequential, ~35 minutes parallel

## Prerequisites

### Essential Input
**PROJECT_CONTEXT.md** - Must be generated first using the modular context system. This audit system analyzes the context, not raw code.

Required sections in PROJECT_CONTEXT.md:
- ✓ Architecture Overview
- ✓ Data Model
- ✓ API Endpoints
- ✓ Dependencies
- ✓ Critical Workflows
- ✓ Configuration
- ✓ Testing

## Quick Start

### For First-Time Users (Sequential)

```bash
1. Generate PROJECT_CONTEXT.md (if not already done)
2. Read shared_audit_instructions.md
3. Read audit_00_orchestrator.md
4. Execute Tasks 01-10 in order
5. Execute Task 11 to assemble final report
```

**Time**: ~170 minutes

### For Experienced Users (Parallel)

```bash
Phase 1: Execute Tasks 01-10 simultaneously (in parallel)
   - Each analyzes different aspect
   - All are independent
   - Can use multiple LLM instances

Phase 2: Execute Task 11 (requires all outputs from Phase 1)
   - Consolidates findings
   - Prioritizes issues
   - Creates final report
```

**Time**: ~35 minutes (20 min analysis + 15 min assembly)

### For Urgent Security Audits

```bash
Execute only:
- Task 08: Security (20 min)
- Task 06: Configuration (10 min)
- Task 03: API Security aspects (15 min)
- Task 11: Assembly (15 min)
```

**Time**: ~60 minutes

## Task Breakdown

| # | Task | Focus | Time | Parallel? |
|---|------|-------|------|-----------|
| 01 | Architecture | Layer violations, coupling | 20 min | Yes |
| 02 | Data Model | Schema issues, integrity | 15 min | Yes |
| 03 | API Design | REST, security, performance | 15 min | Yes |
| 04 | Code Smells | SRP, duplication, errors | 20 min | Yes |
| 05 | Integrations | Resilience, third-party | 15 min | Yes |
| 06 | Configuration | Hardcoded, secrets, env | 10 min | Yes |
| 07 | Performance | Queries, caching, optimization | 15 min | Yes |
| 08 | Security | Auth, injection, exposure | 20 min | Yes |
| 09 | Testing | Coverage, critical paths | 10 min | Yes |
| 10 | Scalability | Bottlenecks, maintainability | 15 min | Yes |
| 11 | Assembly | Consolidate, prioritize | 15 min | No (needs all) |

## Execution Strategies

### Strategy 1: Sequential (Safest)
Best for single-LLM execution, maintaining context.
1. Tasks 01 → 02 → 03 → ... → 10
2. Task 11 (assembly)

### Strategy 2: Parallel (Fastest)
Best for multiple LLM instances or team collaboration.
1. **Simultaneously**: Tasks 01-10
2. **Then**: Task 11

### Strategy 3: Phased (Balanced)
**Critical Phase** (55 min): Tasks 08, 07, 01
**High Value Phase** (50 min): Tasks 03, 04, 02
**Supporting Phase** (50 min): Tasks 05, 06, 09, 10
**Assembly** (15 min): Task 11

### Strategy 4: Focused (Targeted)
- **Security Audit**: 08 → 06 → 03 → 11
- **Performance Audit**: 07 → 02 → 03 → 11
- **Architecture Review**: 01 → 04 → 10 → 11

## Severity Levels

All tasks use consistent severity markers:

- 🔴 **CRITICAL**: Security risks, data loss, system crashes
- 🟠 **HIGH**: Major performance issues, scalability blockers
- 🟡 **MEDIUM**: Maintainability issues, minor problems
- 🟢 **LOW**: Style issues, nice-to-haves

## Output Structure

Each task (01-10) produces:
```markdown
## [Task Name] - Findings

### Summary
- Total Issues: X
- By Severity: 🔴 X, 🟠 X, 🟡 X, 🟢 X

### Critical Issues (🔴)
[Detailed findings with evidence]

### High Priority Issues (🟠)
[Detailed findings]

### Medium Priority Issues (🟡)
[Detailed findings]

### Positive Findings
[Good practices noted]
```

Task 11 consolidates into:
- Executive Summary with top 5 issues
- All findings organized by category
- Technical debt analysis
- Risk assessment
- Prioritized recommendations matrix
- Cost-benefit analysis
- Action plan

## Key Features

### 1. Evidence-Based Analysis
Every finding must reference specific locations from PROJECT_CONTEXT.md:
- File paths
- Component names
- Workflow descriptions
- API endpoints
- Database tables

### 2. Quantified Impact
Not just "this is bad" but:
- "N+1 query causes 51 DB calls instead of 2"
- "Missing auth exposes data for 10,000 users"
- "Will take 8 hours to refactor"

### 3. Actionable Recommendations
Every issue includes:
- Severity level
- Technical debt estimate
- Refactoring difficulty
- Specific fix approach

### 4. Balanced View
Notes both problems AND good practices.

## Quality Standards

### DO:
✅ Reference specific locations from PROJECT_CONTEXT
✅ Quantify impact with numbers
✅ Provide evidence for every claim
✅ Estimate effort realistically
✅ Note good practices too

### DON'T:
❌ Make assumptions beyond PROJECT_CONTEXT
❌ Use vague descriptions
❌ Exaggerate severity
❌ Skip evidence
❌ Only criticize

## Common Use Cases

### 1. Pre-Refactoring Assessment
Run full audit before major refactor to identify priorities.

### 2. Security Review
Run security-focused tasks (08, 06, 03) before launch.

### 3. Performance Investigation
Run performance tasks (07, 02, 03) when system is slow.

### 4. Onboarding Review
New team lead runs full audit to understand codebase health.

### 5. Technical Debt Tracking
Run quarterly to track debt accumulation.

## Assembly Process

### Method 1: Manual
1. Save each task output (01-10)
2. Provide all outputs to Task 11
3. Task 11 generates COMPREHENSIVE_AUDIT_REPORT.md

### Method 2: Automated
```bash
for i in {01..10}; do
    run_audit_task $i > findings_$i.md
done

run_final_assembly findings_*.md > AUDIT_REPORT.md
```

## After the Audit

1. **Review with Team** - Discuss findings and priorities
2. **Create Tickets** - One ticket per 🔴 issue minimum
3. **Schedule Sprints** - Allocate time for 🟠 issues
4. **Track Progress** - Monitor debt reduction
5. **Re-Audit** - Quarterly or after major changes

## Customization

### For Different Project Types

**Microservices**: Emphasize Task 05 (Integrations)
**Monoliths**: Emphasize Task 01 (Architecture)
**API-Only**: Emphasize Task 03 (API Design)
**Legacy**: Focus on highest-impact issues only

### Adjusting Depth

**Quick** (60 min): Tasks 01, 08, 07, 11
**Standard** (170 min): All tasks
**Deep** (4-6 hours): Extended analysis with code examples

## Troubleshooting

**Q**: PROJECT_CONTEXT is incomplete
**A**: Generate it first with the modular context system

**Q**: Too many findings
**A**: Task 11 prioritizes - focus on 🔴 and 🟠 initially

**Q**: Can't estimate effort
**A**: Use ranges (4-8 hours) and note assumptions

**Q**: Findings conflict between tasks
**A**: Task 11 resolves conflicts

## Best Practices

1. **Always read shared_audit_instructions.md first**
2. **Execute tasks independently** (don't let findings bias others)
3. **Be specific** - reference PROJECT_CONTEXT locations
4. **Quantify everything** - numbers > descriptions
5. **Balance criticism** - note good practices too
6. **Think holistically** - consider system as whole

## Success Criteria

A successful audit report:
✓ Identifies actual issues (not generic advice)
✓ Provides specific evidence
✓ Quantifies impact
✓ Estimates effort realistically
✓ Prioritizes by severity + business impact
✓ Includes actionable recommendations
✓ Notes positive findings
✓ Helps team improve

## Next Steps

1. Ensure you have PROJECT_CONTEXT.md
2. Read shared_audit_instructions.md
3. Read audit_00_orchestrator.md for execution strategy
4. Begin with Task 01 (or your chosen strategy)
5. Execute all analysis tasks
6. Assemble final report with Task 11
7. Review and create action plan

---

**Ready to audit?** Start with shared_audit_instructions.md!
