# Task Orchestration Guide

## Overview
This document defines the execution order for generating PROJECT_CONTEXT.md from modular task files.

## Execution Strategy

### Sequential Execution (Recommended)
Execute tasks in numbered order to avoid reprocessing:
1. Tasks 01-02 are foundational (generate data others need)
2. Tasks 03-06 can run in parallel (if needed)
3. Tasks 07-11 depend on earlier outputs
4. Final assembly combines all outputs

### Parallel Execution (Advanced)
If you want to parallelize:
- **Group A** (parallel): Task 01, 03
- **Group B** (depends on 01): Task 02
- **Group C** (depends on 02): Tasks 04, 05, 06, 09, 10
- **Group D** (depends on multiple): Tasks 07, 08
- **Group E** (final): Task 11

## Task Dependency Graph

```
Task 01: Project Identity
    ↓
Task 02: Directory Structure ──┬─→ Task 04: Architecture
    ↓                          ├─→ Task 05: Data Model
    ↓                          ├─→ Task 06: API Surface
    ↓                          ├─→ Task 09: Deployment
    ↓                          └─→ Task 10: Testing
    
Task 03: Dependencies (independent)

Task 04, 05, 06 ──→ Task 07: Config & Security
                    Task 08: Critical Workflows
                    
Task 08 ──→ Task 11: Issues & Gaps (reviews all prior outputs)
```

## Task Descriptions

| Task | Name | Time | Generates | Consumes | Can Run In Parallel |
|------|------|------|-----------|----------|---------------------|
| 01 | Project Identity | 5 min | Project metadata | - | Yes |
| 02 | Directory Structure | 10 min | **Folder tree, file counts** | - | After 01 |
| 03 | Dependencies | 10 min | Dependency catalog | - | Yes |
| 04 | Architecture | 15 min | Layer definitions | Task 02 output | After 02 |
| 05 | Data Model | 15 min | Entity schemas | Task 02 output | After 02 |
| 06 | API Surface | 15 min | Endpoint catalog | Task 02 output | After 02 |
| 07 | Config & Security | 10 min | Config documentation | Tasks 03, 04 | After 03, 04 |
| 08 | Critical Workflows | 20 min | Workflow traces | Tasks 04, 05, 06 | After 04, 05, 06 |
| 09 | Deployment | 10 min | Deploy documentation | Task 02 output | After 02 |
| 10 | Testing | 5 min | Test documentation | Task 02 output | After 02 |
| 11 | Issues & Gaps | 5 min | Issue catalog | All prior tasks | Last |

## Combining Outputs

### Method 1: Manual Assembly
1. Create a new file: `PROJECT_CONTEXT.md`
2. Copy the header: `# PROJECT CONTEXT`
3. Append outputs in task order (01 through 11)
4. Verify section headers don't duplicate

### Method 2: Script Assembly (Recommended)
```bash
# Concatenate all task outputs in order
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

### Method 3: LLM Assembly
Provide all task outputs to an LLM with this prompt:
```
Combine the following task outputs into a single PROJECT_CONTEXT.md file.
Ensure no duplicate headers, maintain consistent formatting, and preserve all content.

[Insert all task outputs]
```

## Data Flow Example

**Task 02 generates:**
```markdown
## Directory Structure
```tree
src/
├── api/          # [REST endpoints - 15 files]
├── services/     # [Business logic - 12 files]
└── models/       # [Data models - 8 files]
```
```

**Task 04 consumes (references):**
```markdown
## Architecture Overview
### Layers
1. **Presentation Layer**
   - Location: `src/api/` [from Task 02]
   - Components: 15 route handlers [from Task 02]
```

**Task 05 consumes (references):**
```markdown
## Data Model
### Entities
#### Entity: User
- **Location**: `src/models/User.js` [from Task 02]
```

## Quality Verification

After assembly, verify:
- [ ] All 11 task outputs are included
- [ ] No duplicate section headers
- [ ] All cross-references are valid
- [ ] File paths are consistent
- [ ] Table formatting is consistent
- [ ] Code blocks are properly closed
- [ ] Total length is comprehensive (typically 1000-3000 lines)

## Estimated Total Time
- Sequential execution: ~100 minutes (1.5 hours)
- Parallel execution: ~50-60 minutes (with proper dependencies)

## Notes

### Reprocessing Prevention
- Task 02 scans directory structure once
- Tasks 04-06, 09-10 reference Task 02 output
- No need to re-scan filesystem
- Task 08 references outputs from 04-06 for workflow tracing

### Incremental Updates
If codebase changes:
- Only re-run affected tasks
- Task 02 if structure changes
- Task 03 if dependencies change
- Task 05 if models change
- Task 06 if APIs change
- Task 08 if workflows change
- Task 11 as final review

### Partial Generation
You can generate only specific sections:
- Core documentation: Tasks 01, 02, 04, 05, 06
- Operational docs: Tasks 09, 10
- Quality review: Task 11
