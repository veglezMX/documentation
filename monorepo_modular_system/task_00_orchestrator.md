# Task 00: Orchestrator - Monorepo Context Builder Modularization

## Purpose
This document defines the execution strategy, task dependencies, and assembly process for creating `MONOREPO_CONTEXT.md` from modular tasks.

## Task Dependency Graph

```mermaid
graph TB
    START[Read shared_instructions.md]
    
    START --> T01[Task 01: Monorepo Identity]
    START --> T02[Task 02: Repository Structure]
    
    T02 --> T03[Task 03: Service/App Inventory]
    T02 --> T06[Task 06: Shared Infrastructure]
    
    T03 --> T04[Task 04: Dependency Graph]
    T03 --> T05[Task 05: Data Architecture]
    T03 --> T07[Task 07: Technology Stack]
    T03 --> T08[Task 08: Cross-Cutting Concerns]
    T03 --> T09[Task 09: Deployment Strategy]
    
    T04 --> T10[Task 10: Operational Runbooks]
    T05 --> T10
    T06 --> T10
    T07 --> T10
    T08 --> T10
    T09 --> T10
    
    T10 --> T11[Task 11: Known Issues & Gaps]
    
    T11 --> ASSEMBLY[Final Assembly]
```

## Task Overview

| Task | Name | Dependencies | Time | Outputs | Consumers |
|------|------|--------------|------|---------|-----------|
| 01 | Monorepo Identity | None | 20 min | Monorepo type, tool, package counts | All tasks |
| 02 | Repository Structure | None | 20 min | Directory tree, package categorization | 03, 06 |
| 03 | Service/App Inventory | 02 | 30 min | Detailed profiles of all apps/services/packages | 04, 05, 07, 08, 09 |
| 04 | Dependency Graph | 03 | 20 min | Service communication map, dependency matrix | 10 |
| 05 | Data Architecture | 03 | 25 min | Database schemas, data ownership, consistency strategy | 10 |
| 06 | Shared Infrastructure | 02 | 15 min | Build system, CI/CD, testing strategy | 10 |
| 07 | Technology Stack | 03 | 10 min | Tech summary tables, language distribution | 10 |
| 08 | Cross-Cutting Concerns | 03 | 15 min | Auth, logging, error handling, caching | 10 |
| 09 | Deployment Strategy | 03 | 15 min | Versioning, deployment order, environments | 10 |
| 10 | Operational Runbooks | 04, 05, 06, 07, 08, 09 | 10 min | Setup procedures, troubleshooting | 11 |
| 11 | Known Issues & Gaps | 10 | 10 min | Technical debt, unresolved questions | Assembly |

**Total Estimated Time**: ~190 minutes (3+ hours for complete analysis)

## Execution Strategies

### Strategy 1: Linear Execution (Safest)
**Use when**: First time analyzing a monorepo, uncertain about complexity

**Order**:
1. Task 01 (Monorepo Identity)
2. Task 02 (Repository Structure)
3. Task 03 (Service/App Inventory) ⚠️ Longest task
4. Task 04 (Dependency Graph)
5. Task 05 (Data Architecture)
6. Task 06 (Shared Infrastructure)
7. Task 07 (Technology Stack)
8. Task 08 (Cross-Cutting Concerns)
9. Task 09 (Deployment Strategy)
10. Task 10 (Operational Runbooks)
11. Task 11 (Known Issues & Gaps)
12. Final Assembly

**Advantages**:
- Simple to follow
- No risk of missing dependencies
- Clear progress tracking

**Disadvantages**:
- Slowest approach
- No parallelization

---

### Strategy 2: Parallel Execution (Fastest)
**Use when**: Familiar with monorepo, have multiple LLM sessions available

**Phase 1** (Foundation - Sequential):
- Task 01 (20 min)
- Task 02 (20 min)

**Phase 2** (Parallel after Task 02):
- Task 03 (30 min) - Most important
- Task 06 (15 min) - Can run in parallel

**Phase 3** (Parallel after Task 03):
- Task 04 (20 min)
- Task 05 (25 min)
- Task 07 (10 min)
- Task 08 (15 min)
- Task 09 (15 min)

**Phase 4** (Sequential):
- Task 10 (10 min) - Needs most tasks complete
- Task 11 (10 min)
- Final Assembly

**Total Time**: ~90-100 minutes with perfect parallelization

**Advantages**:
- Fastest execution
- Efficient use of resources

**Disadvantages**:
- Requires coordination
- More complex to manage

---

### Strategy 3: Hybrid (Recommended)
**Use when**: Solo work, want to balance speed and simplicity

**Phase 1** (Foundation):
1. Task 01 → Task 02 (40 min sequential)

**Phase 2** (Core Analysis):
2. Task 03 (30 min) - Must complete fully before continuing

**Phase 3** (Parallel Batch 1):
3. Start: Task 04, Task 06, Task 07 (can work on these in any order)
4. Complete all three before continuing

**Phase 4** (Parallel Batch 2):
5. Start: Task 05, Task 08, Task 09 (can work on these in any order)
6. Complete all three before continuing

**Phase 5** (Final):
7. Task 10 → Task 11 → Assembly (sequential)

**Total Time**: ~140-150 minutes

**Advantages**:
- Balances speed with manageability
- Natural break points for reviews
- Reduces risk of dependency errors

**Disadvantages**:
- Not quite as fast as full parallel

---

## Task Details

### Task 01: Monorepo Identity & Type Detection
**File**: `task_01_monorepo_identity.md`

**Prerequisites**:
- [ ] Read shared_instructions.md
- [ ] Access to monorepo codebase

**Outputs**:
```markdown
- Repository name
- Monorepo tool (Nx/Turborepo/Lerna/None)
- Structure type
- Package counts (apps, services, libraries)
- Package manager
- Build system
- Version strategy
```

**Consumers**: All tasks (general context)

**Key Commands**:
```bash
ls -la | grep -E "lerna.json|nx.json|pnpm-workspace.yaml|turbo.json"
cat package.json
find . -name "package.json" -o -name "pyproject.toml" -o -name "pom.xml"
```

---

### Task 02: Repository Structure Mapping
**File**: `task_02_repository_structure.md`

**Prerequisites**:
- [ ] Read shared_instructions.md
- [ ] Task 01 complete (optional but recommended)

**Outputs**:
```markdown
- Complete directory tree (with annotations)
- Package categorization table
- Folder organization pattern
```

**Consumers**: Task 03, Task 06

**Key Commands**:
```bash
tree -L 3 -d
find . -maxdepth 3 -type d
ls -R | grep ":$" | sed -e 's/:$//' -e 's/[^-][^\/]*\//--/g'
```

**Critical**: This output is reused by multiple tasks - make it comprehensive

---

### Task 03: Service/App Inventory
**File**: `task_03_service_app_inventory.md`

**Prerequisites**:
- [ ] Read shared_instructions.md
- [ ] Task 02 complete (structure map)

**Outputs**:
```markdown
For EACH app/service/package:
- Type (App/Service/Library)
- Location
- Technology stack
- Purpose
- Entry points
- Dependencies (internal & external)
- Exposed APIs
- Configuration
- Build output
- Deployment target
```

**Consumers**: Tasks 04, 05, 07, 08, 09

**Estimated Items**:
- Small monorepo: 5-10 packages (~30 min)
- Medium monorepo: 10-30 packages (~60 min)
- Large monorepo: 30+ packages (~90+ min)

**Strategy**: Profile the most important 10-15 packages in detail, then summarize the rest

---

### Task 04: Dependency Graph Analysis
**File**: `task_04_dependency_graph.md`

**Prerequisites**:
- [ ] Read shared_instructions.md
- [ ] Task 03 complete (need service inventory)

**Outputs**:
```markdown
- Service communication map (Mermaid diagram)
- Dependency matrix (table)
- Package dependency graph
- Synchronous communication table
- Asynchronous communication table
- Shared configuration table
```

**Consumers**: Task 10

**Key Analysis**:
- Map service-to-service calls
- Identify event-driven communication
- Note shared dependencies
- Document communication protocols

---

### Task 05: Data Architecture
**File**: `task_05_data_architecture.md`

**Prerequisites**:
- [ ] Read shared_instructions.md
- [ ] Task 03 complete (need service inventory)

**Outputs**:
```markdown
- Database strategy (per-service vs shared)
- Service database schemas
- Data ownership map
- Cross-service data access patterns
- Data consistency strategy
- Event schema definitions
```

**Consumers**: Task 10

**Key Analysis**:
- Identify all databases
- Map data ownership
- Document how services share data
- Note consistency approaches

---

### Task 06: Shared Infrastructure & Tooling
**File**: `task_06_shared_infrastructure.md`

**Prerequisites**:
- [ ] Read shared_instructions.md
- [ ] Task 02 complete (need structure)

**Outputs**:
```markdown
- Build system configuration
- CI/CD pipelines
- Testing strategy
- Development tools
- Deployment architecture
- Monitoring & observability
```

**Consumers**: Task 10

**Key Files**:
- CI/CD configs (.github/workflows/, .gitlab-ci.yml, etc.)
- Build tool configs (nx.json, turbo.json, etc.)
- Docker/K8s configs

---

### Task 07: Technology Stack Summary
**File**: `task_07_technology_stack.md`

**Prerequisites**:
- [ ] Read shared_instructions.md
- [ ] Task 03 complete (need full inventory)

**Outputs**:
```markdown
- Frontend technologies table
- Backend technologies table
- Shared libraries table
- Infrastructure summary
- Language distribution
```

**Consumers**: Task 10

**Key Analysis**:
- Synthesize tech from all packages
- Calculate language percentages
- Identify technology patterns

---

### Task 08: Cross-Cutting Concerns
**File**: `task_08_cross_cutting_concerns.md`

**Prerequisites**:
- [ ] Read shared_instructions.md
- [ ] Task 03 complete (need service details)

**Outputs**:
```markdown
- Authentication & authorization strategy
- Error handling standards
- Logging standards
- Request tracing
- Rate limiting
- Caching strategy
```

**Consumers**: Task 10

**Key Analysis**:
- How authentication works across services
- Shared error formats
- Logging conventions
- Distributed tracing approach

---

### Task 09: Deployment & Versioning Strategy
**File**: `task_09_deployment_strategy.md`

**Prerequisites**:
- [ ] Read shared_instructions.md
- [ ] Task 03 complete (need package info)

**Outputs**:
```markdown
- Versioning approach (independent/fixed)
- Deployment order & dependencies
- Deployment environments
- Rollback strategy
```

**Consumers**: Task 10

**Key Analysis**:
- How versions are managed
- Deployment sequencing
- Environment setup
- Disaster recovery

---

### Task 10: Operational Runbooks
**File**: `task_10_operational_runbooks.md`

**Prerequisites**:
- [ ] Read shared_instructions.md
- [ ] Tasks 04, 05, 06, 07, 08, 09 complete

**Outputs**:
```markdown
- Local setup instructions
- Adding new service/package procedures
- Common troubleshooting
- Development workflow
```

**Consumers**: Task 11

**Key Focus**:
- Make it actionable
- Provide exact commands
- Cover common scenarios

---

### Task 11: Known Issues & Gaps
**File**: `task_11_known_issues.md`

**Prerequisites**:
- [ ] Read shared_instructions.md
- [ ] Task 10 complete (need full context)

**Outputs**:
```markdown
- Monorepo-specific issues
- Cross-service concerns
- Data consistency issues
- Deployment challenges
- Questions for runtime verification
```

**Consumers**: Final Assembly

**Key Focus**:
- Document technical debt
- Note missing tooling
- Identify pain points
- Suggest improvements

---

## Assembly Process

### Step 1: Collect All Task Outputs
Gather all `task_XX_[name]_OUTPUT.md` files

### Step 2: Create Final Document Structure
```markdown
# MONOREPO_CONTEXT - [Repository Name]

## Executive Summary
[2-3 paragraph overview synthesized from all tasks]

## Table of Contents
[Auto-generated from headers]

---

## Section 1: Monorepo Overview
[Combine Task 01 + Task 02 outputs]

## Section 2: Applications & Services Inventory
[Task 03 output]

## Section 3: System Architecture
[Combine Task 04 + Task 05 outputs]

## Section 4: Shared Infrastructure
[Task 06 output]

## Section 5: Technology Stack
[Task 07 output]

## Section 6: Cross-Cutting Concerns
[Task 08 output]

## Section 7: Deployment & Operations
[Combine Task 09 + Task 10 outputs]

## Section 8: Known Issues & Technical Debt
[Task 11 output]

---

## Quick Reference
[Create summary tables from multiple tasks]

## Diagrams
[Collect all Mermaid diagrams]

---

**Document Metadata**:
- Generated: [Current date]
- Last Updated: [Current date]
- Monorepo Tool: [from Task 01]
- Total Services: [from Task 01]
- Total Packages: [from Task 01]
- Analysis Time: [Total time spent]
```

### Step 3: Add Executive Summary
Synthesize key findings:
- What kind of monorepo is this?
- What are the main apps/services?
- What technologies are used?
- What's the overall architecture?
- What are the key challenges?

### Step 4: Create Quick Reference Section
Pull key data from all tasks:
- Service URLs table
- Key commands table
- Service owners (if available)
- Important file locations

### Step 5: Validate Completeness
- [ ] All sections present
- [ ] Cross-references work
- [ ] No broken internal links
- [ ] Diagrams render correctly
- [ ] Tables formatted properly
- [ ] Code blocks have language tags

---

## Updating Existing Documentation

If you need to update an existing `MONOREPO_CONTEXT.md`:

### Identify What Changed
1. Review git commits since last update
2. Check for new services/packages
3. Check for removed services/packages
4. Check for changed dependencies

### Re-run Affected Tasks
Use this mapping:

| What Changed | Tasks to Re-run |
|--------------|-----------------|
| New service added | 03, 04, 05, 07, 09, 10 |
| Service removed | 03, 04, 05, 07, 09, 10 |
| Dependency changed | 04 |
| Infrastructure changed | 06, 10 |
| Deployment process changed | 09, 10 |
| New technology added | 07 |

### Incremental Update Strategy
1. Re-run only affected tasks
2. Replace corresponding sections in final document
3. Update "Last Updated" metadata
4. Note what changed in a changelog

---

## Critical Success Factors

### For Accurate Analysis
1. ✓ **Complete codebase access** - Need to read files
2. ✓ **Sufficient time** - Don't rush, especially Task 03
3. ✓ **Follow dependencies** - Don't skip prerequisite tasks
4. ✓ **Use actual data** - No templates or placeholders

### For Efficient Execution
1. ✓ **Choose right strategy** - Match to your situation
2. ✓ **Read shared_instructions first** - Every time
3. ✓ **Quality check each task** - Before moving on
4. ✓ **Cross-reference wisely** - Avoid duplication

### For Maintainable Output
1. ✓ **Consistent formatting** - Use standards from shared_instructions
2. ✓ **Clear cross-references** - "See Task 03 output"
3. ✓ **Explicit about gaps** - Note missing information
4. ✓ **Metadata included** - Date, version, counts

---

## Troubleshooting

### Problem: Task takes much longer than estimated
**Solution**: 
- Focus on most important 80% of information
- Note what was skipped in task output
- Continue to next task to maintain momentum

### Problem: Missing prerequisite data
**Solution**:
- Check if prerequisite task completed fully
- Re-run prerequisite if needed
- Note the gap in current task output

### Problem: Conflicting information between tasks
**Solution**:
- Trust the more recent/detailed task
- Note the conflict in Known Issues (Task 11)
- Suggest verification in runtime analysis

### Problem: Monorepo is too large (100+ packages)
**Solution**:
- Focus on active/important packages
- Summarize less critical packages
- Note in Task 01 that analysis is representative sample
- Suggest deeper dive for specific areas

---

## Next Steps

1. Choose your execution strategy (Linear/Parallel/Hybrid)
2. Read `shared_instructions.md` completely
3. Begin with Task 01
4. Follow the dependency graph
5. Assemble final document
6. Validate completeness

**Remember**: Quality over speed. A thorough analysis takes 3-4 hours and provides immense value for understanding a complex monorepo.

---

**This orchestrator file is your roadmap. Refer to it frequently during execution.**
