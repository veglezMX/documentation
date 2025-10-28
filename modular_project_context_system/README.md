# Modular PROJECT_CONTEXT.md Generation System

## Overview

This directory contains a modular system for generating comprehensive project documentation (PROJECT_CONTEXT.md) by breaking down the analysis into 11 atomic, independent tasks. Each task can be executed separately by an LLM to avoid overload, and tasks are designed to minimize reprocessing through smart dependency management.

## File Structure

```
.
├── README.md                      # This file - overview and usage guide
├── shared_instructions.md         # Common formatting and quality guidelines
├── task_00_orchestrator.md        # Execution order and dependency graph
├── task_01_project_identity.md    # Project basics and tech stack (5 min)
├── task_02_directory_structure.md # Folder tree and file counts (10 min) **CRITICAL**
├── task_03_dependencies.md        # Dependency catalog (10 min)
├── task_04_architecture.md        # Architecture layers (15 min)
├── task_05_data_model.md         # Database entities and relationships (15 min)
├── task_06_api_surface.md        # API endpoints catalog (15 min)
├── task_07_config_security.md    # Configuration and security (10 min)
├── task_08_critical_workflows.md # End-to-end request tracing (20 min)
├── task_09_deployment.md         # Deployment and infrastructure (10 min)
├── task_10_testing.md            # Test framework and coverage (5 min)
└── task_11_issues_gaps.md        # Known issues and recommendations (5 min)
```

**Total Estimated Time:** ~100 minutes sequential, ~50-60 minutes parallel

## Key Features

### 1. Modular Design
- Each task is self-contained and can be executed independently
- Clear inputs (CONSUMES) and outputs (GENERATES) for each task
- Atomic scope prevents LLM overload

### 2. Smart Dependency Management
- **Task 02 (Directory Structure)** is the critical foundational task
- It generates folder structure and file counts ONCE
- Tasks 04, 05, 06, 08, 09, 10 consume Task 02 output (no reprocessing)
- Prevents redundant filesystem scanning

### 3. Quality Standards
- Consistent markdown formatting across all tasks
- Explicit quality checklists for each task
- "Runtime verification needed" markers for unknowns
- No vague statements - precise file paths and numbers required

## Quick Start

### Option 1: Sequential Execution (Simplest)

Execute tasks in order:

```bash
# For each task (01 through 11):
1. Read shared_instructions.md
2. Read task_XX_name.md
3. Execute the task instructions
4. Save output to task_XX_output.md
5. Move to next task
```

### Option 2: Parallel Execution (Faster)

Follow the dependency graph in `task_00_orchestrator.md`:

**Phase 1** (parallel):
- Task 01: Project Identity
- Task 03: Dependencies

**Phase 2** (after Task 01):
- Task 02: Directory Structure ⚠️ **CRITICAL - RUN THIS FIRST IN PHASE 2**

**Phase 3** (after Task 02 completes):
- Task 04: Architecture
- Task 05: Data Model
- Task 06: API Surface
- Task 09: Deployment
- Task 10: Testing

**Phase 4** (after Tasks 04, 05, 06):
- Task 07: Config & Security
- Task 08: Critical Workflows

**Phase 5** (after all others):
- Task 11: Issues & Gaps

### Option 3: Selective Generation

Generate only specific sections you need:

**Core Documentation:**
- Tasks 01, 02, 04, 05, 06

**Operational Docs:**
- Tasks 07, 09, 10

**Quality Review:**
- Task 11

## Dependency Graph

```
Task 01 (Identity)
    ↓
Task 02 (Directory) ──┬─→ Task 04 (Architecture)
    ↓                 ├─→ Task 05 (Data Model)
    ↓                 ├─→ Task 06 (API Surface)
    ↓                 ├─→ Task 09 (Deployment)
    ↓                 └─→ Task 10 (Testing)
    
Task 03 (Dependencies) (independent)

Task 04, 05, 06 ──→ Task 07 (Config & Security)
                   Task 08 (Critical Workflows)
                   
All Tasks ──→ Task 11 (Issues & Gaps)
```

## Output Assembly

### Method 1: Manual Concatenation

```bash
cat task_01_output.md \
    task_02_output.md \
    task_03_output.md \
    task_04_output.md \
    task_05_output.md \
    task_06_output.md \
    task_07_output.md \
    task_08_output.md \
    task_09_output.md \
    task_10_output.md \
    task_11_output.md \
    > PROJECT_CONTEXT.md
```

### Method 2: LLM Assembly

Provide all task outputs to an LLM with this prompt:

```
Combine the following task outputs into a single PROJECT_CONTEXT.md file.
Remove duplicate headers, maintain consistent formatting, and preserve all content.

[Insert all task outputs]
```

### Method 3: Script Assembly

Create a simple script:

```python
#!/usr/bin/env python3
import glob

output = []
for i in range(1, 12):
    filename = f"task_{i:02d}_output.md"
    with open(filename, 'r') as f:
        output.append(f.read())

with open('PROJECT_CONTEXT.md', 'w') as f:
    f.write('\n\n'.join(output))
```

## How It Prevents Reprocessing

### The Problem
Without this system, each task might:
1. Scan the filesystem (expensive)
2. Count files repeatedly
3. Identify locations multiple times

### The Solution: Task 02 as Central Cache

**Task 02** generates directory structure ONCE:
```markdown
src/
├── api/          # [REST endpoints - 15 files]
├── services/     # [Business logic - 12 files]
└── models/       # [Data models - 8 files]
```

**Other tasks reference this output:**
- Task 04: "Location: `src/api/` [from Task 02], Components: 15 files [from Task 02]"
- Task 05: "Location: `src/models/User.js` [from Task 02]"
- Task 06: "Handler: `src/api/controllers/AuthController.js` [from Task 02]"

**Result:** Filesystem scanned once, referenced 6+ times.

## Task Descriptions

| Task | What It Generates | Time | Critical Dependency |
|------|------------------|------|---------------------|
| 01 | Project name, tech stack, framework versions | 5 min | None |
| 02 | **Directory tree, file counts, paths** | 10 min | **GENERATES FOR ALL** |
| 03 | Dependencies with versions and purposes | 10 min | None |
| 04 | Architecture layers, patterns, entry points | 15 min | Consumes Task 02 |
| 05 | Database entities, fields, relationships | 15 min | Consumes Task 02 |
| 06 | API endpoints, auth, inputs, outputs | 15 min | Consumes Task 02 |
| 07 | Environment vars, integrations, security | 10 min | Consumes Tasks 03, 04 |
| 08 | Request flow traces, timing, errors | 20 min | Consumes Tasks 04, 05, 06 |
| 09 | Build process, deployment, CI/CD | 10 min | Consumes Task 02 |
| 10 | Test framework, structure, coverage | 5 min | Consumes Task 02 |
| 11 | Code issues, security gaps, recommendations | 5 min | Consumes ALL |

## Quality Verification

After assembly, verify:
- [ ] All 11 sections are present
- [ ] No duplicate section headers
- [ ] File paths are consistent and reference Task 02 output
- [ ] All tables are properly formatted
- [ ] Code blocks are properly closed
- [ ] No XML/placeholder tags remain
- [ ] Numbers are actual values (not templates)
- [ ] Unknowns marked with [RUNTIME VERIFICATION NEEDED]

## Use Cases

### 1. Onboarding New Developers
Generate complete PROJECT_CONTEXT.md for new team members to understand the codebase quickly.

### 2. Documentation Updates
Re-run only changed tasks after code updates:
- Changed dependencies → Re-run Task 03
- New API endpoints → Re-run Task 06
- Architecture refactor → Re-run Tasks 02, 04

### 3. RAG System Input
Feed PROJECT_CONTEXT.md to a RAG system for AI-assisted development.

### 4. Code Review Context
Generate before large PRs to understand impact across system.

### 5. Technical Debt Assessment
Use Task 11 output to prioritize improvements.

## Incremental Updates

To update existing documentation after code changes:

| What Changed | Re-run Tasks | Why |
|-------------|-------------|-----|
| Dependencies | 03 | New packages added |
| File structure | 02, then 04-06, 09-10 | Structure changed, references need update |
| Database schema | 05, then 08 | New entities or fields |
| API endpoints | 06, then 08 | New or modified endpoints |
| Deployment | 09 | Infrastructure changes |
| Tests | 10 | New test files or coverage |

## Best Practices

1. **Always read shared_instructions.md first** - it contains critical formatting rules
2. **Run Task 02 early** - it's the foundation for many other tasks
3. **Use exact file paths** - from Task 02 output, not assumptions
4. **Mark unknowns explicitly** - don't guess, use [RUNTIME VERIFICATION NEEDED]
5. **Be precise with numbers** - count files, list versions, measure time
6. **Reference source tasks** - when using Task 02 data, note it: "[from Task 02]"
7. **Keep outputs machine-readable** - consistent tables, structured format

## Common Pitfalls to Avoid

❌ **Don't re-scan filesystem** in Tasks 04-11 if Task 02 already did it
❌ **Don't use vague descriptions** like "various files" or "some components"
❌ **Don't skip quality checklists** - they ensure completeness
❌ **Don't mix up task dependencies** - follow the orchestrator
❌ **Don't create circular dependencies** - follow the graph
❌ **Don't forget to read shared_instructions.md** - every time

## Troubleshooting

**Issue:** Task output doesn't have file paths
**Solution:** Task probably needs Task 02 output first

**Issue:** Numbers are still templates like [X]
**Solution:** Actually count the files, don't leave placeholders

**Issue:** LLM ran out of context
**Solution:** Task is too large; break it down further or use longer context window

**Issue:** Duplicate information across tasks
**Solution:** Reference earlier task outputs instead of regenerating

**Issue:** Unknown information marked as actual data
**Solution:** Use [RUNTIME VERIFICATION NEEDED] for anything uncertain

## Support and Customization

This system is designed to be:
- **Extensible:** Add new tasks by following the template
- **Adaptable:** Modify task scopes for your project type
- **Reusable:** Use as template for other projects

To customize:
1. Copy task template structure
2. Update dependencies (CONSUMES/GENERATES)
3. Update orchestrator dependency graph
4. Add to assembly process

## Credits and License

This modular system is designed to solve the problem of LLM context overload when analyzing large codebases while preventing redundant processing through intelligent task dependencies.

---

**Next Steps:**
1. Read `shared_instructions.md`
2. Read `task_00_orchestrator.md`
3. Begin with Task 01
4. Follow dependency graph for optimal execution
