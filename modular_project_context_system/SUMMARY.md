# Modular PROJECT_CONTEXT.md Generation - File Summary

## 📁 Files Created (14 total)

### Core Documentation
1. **README.md** - Complete usage guide and system overview
2. **shared_instructions.md** - Common formatting standards and quality requirements (read this first!)
3. **task_00_orchestrator.md** - Execution order, dependencies, and assembly instructions

### Task Files (11 tasks)
4. **task_01_project_identity.md** - Extract project metadata and tech stack
5. **task_02_directory_structure.md** - ⚠️ **CRITICAL** - Generates folder tree for other tasks
6. **task_03_dependencies.md** - Catalog all dependencies with versions
7. **task_04_architecture.md** - Document architecture layers and patterns
8. **task_05_data_model.md** - Extract database schema and relationships
9. **task_06_api_surface.md** - Catalog all API endpoints
10. **task_07_config_security.md** - Document configuration and security measures
11. **task_08_critical_workflows.md** - Trace end-to-end request flows
12. **task_09_deployment.md** - Document build and deployment process
13. **task_10_testing.md** - Document test framework and structure
14. **task_11_issues_gaps.md** - Identify code quality issues and technical debt

## 🎯 Key Innovation: Preventing Reprocessing

**The Problem:** When analyzing a codebase, multiple phases often need the same information (e.g., file locations, counts). Traditional approaches re-scan repeatedly, wasting time.

**The Solution:** Task 02 (Directory Structure) is the foundational task that:
- Scans the filesystem ONCE
- Generates folder tree with file counts
- Provides paths that other tasks reference

**Result:** Tasks 04, 05, 06, 08, 09, 10 all reference Task 02 output instead of re-scanning.

## 📊 Dependency Graph

```
Task 01 (5 min)
    ↓
Task 02 (10 min) ──┬─→ Task 04 (15 min)
    ↓              ├─→ Task 05 (15 min)  
    ↓              ├─→ Task 06 (15 min)
    ↓              ├─→ Task 09 (10 min)
    ↓              └─→ Task 10 (5 min)
    
Task 03 (10 min) ─────→ Task 07 (10 min)
                         
Task 04, 05, 06 ──────→ Task 08 (20 min)

All Tasks ────────────→ Task 11 (5 min)
```

## 🚀 Quick Start

### For Sequential Execution (Simplest)
1. Start with Task 01
2. Execute Task 02 (CRITICAL - generates paths for others)
3. Continue through Task 03-11 in order
4. Concatenate all outputs into PROJECT_CONTEXT.md

### For Parallel Execution (Faster)
1. Phase 1: Run Tasks 01 and 03 in parallel
2. Phase 2: Run Task 02 (MUST complete before Phase 3)
3. Phase 3: Run Tasks 04, 05, 06, 09, 10 in parallel
4. Phase 4: Run Tasks 07, 08 (after Phase 3)
5. Phase 5: Run Task 11 (after all others)

## 📝 What Each Task Produces

| Task | Output Section | Key Information |
|------|---------------|-----------------|
| 01 | Project Identity | Name, language, framework, type |
| 02 | Directory Structure | **Folder tree, file counts, paths** |
| 03 | Dependencies | All packages with versions and purposes |
| 04 | Architecture Overview | Layers, patterns, entry points |
| 05 | Data Model | Entities, fields, relationships, migrations |
| 06 | API Endpoints | All routes with auth, input/output |
| 07 | Configuration | Environment variables, security measures |
| 08 | Critical Workflows | Request traces with timing and errors |
| 09 | Deployment | Build process, infrastructure, CI/CD |
| 10 | Testing | Test framework, structure, coverage |
| 11 | Known Issues | Code quality, security, performance issues |

## ⏱️ Time Estimates

- **Sequential Execution:** ~100 minutes (1 hour 40 minutes)
- **Parallel Execution:** ~50-60 minutes (with proper dependencies)
- **Partial Generation (core only):** ~60 minutes (Tasks 01-06)

## 🎓 Usage Patterns

### Pattern 1: Complete Documentation
Execute all 11 tasks for comprehensive codebase documentation.

### Pattern 2: Quick Overview
Execute only Tasks 01, 02, 04, 06 for basic understanding.

### Pattern 3: Quality Audit
Execute Task 11 for code quality and security assessment.

### Pattern 4: Incremental Update
After code changes, re-run only affected tasks:
- Changed structure → Re-run Task 02, then dependent tasks
- New endpoints → Re-run Task 06
- New dependencies → Re-run Task 03

## ✅ Quality Standards

Each task includes:
- ✓ Clear prerequisites and dependencies
- ✓ Step-by-step instructions
- ✓ Expected output format with examples
- ✓ Quality checklist
- ✓ Common patterns and edge cases
- ✓ Time estimate

All outputs must:
- ✓ Use exact file paths (not vague descriptions)
- ✓ Include actual numbers (not templates)
- ✓ Reference source tasks when consuming data
- ✓ Mark unknowns with [RUNTIME VERIFICATION NEEDED]
- ✓ Follow consistent markdown formatting

## 🔑 Critical Success Factors

1. **Read shared_instructions.md FIRST** - Contains essential formatting rules
2. **Execute Task 02 early** - It's the foundation for Tasks 04-06, 09-10
3. **Follow dependencies strictly** - Don't skip required prerequisite tasks
4. **Use actual data, not templates** - Count files, list versions, measure timing
5. **Reference upstream tasks** - Don't duplicate work, reference Task 02 output

## 📐 System Architecture

```
┌─────────────────────────────────────┐
│     shared_instructions.md          │ ← Read first for every task
│     (Formatting & Quality Rules)    │
└─────────────────────────────────────┘
                  ↓
┌─────────────────────────────────────┐
│     task_00_orchestrator.md         │ ← Execution strategy
│     (Dependencies & Assembly)       │
└─────────────────────────────────────┘
                  ↓
┌─────────────────────────────────────┐
│  Task 01-11 (Atomic Units)          │ ← Execute in order
│  - Self-contained                   │
│  - Clear inputs/outputs             │
│  - Scoped to prevent overload       │
└─────────────────────────────────────┘
                  ↓
┌─────────────────────────────────────┐
│     Final Assembly                  │ ← Combine all outputs
│     PROJECT_CONTEXT.md              │
└─────────────────────────────────────┘
```

## 🎯 Design Principles

1. **Modularity** - Each task is independent and focused
2. **Reusability** - Task 02 output reused by multiple tasks
3. **Scalability** - Tasks can be executed in parallel
4. **Maintainability** - Update only what changed
5. **Quality** - Explicit checklists prevent incomplete work
6. **Precision** - No vague statements, actual data required

## 📚 Documentation Hierarchy

```
README.md (Start here)
    ├── Overview of entire system
    ├── Quick start guide
    └── Troubleshooting
    
shared_instructions.md (Read before each task)
    ├── Formatting standards
    ├── Quality requirements
    └── Output guidelines
    
task_00_orchestrator.md (Execution planning)
    ├── Dependency graph
    ├── Execution strategies
    └── Assembly methods
    
task_01-11_*.md (Individual tasks)
    ├── Specific instructions
    ├── Output format
    └── Quality checklist
```

## 🚦 Next Steps

**First Time Users:**
1. Read README.md (this file's parent)
2. Read shared_instructions.md
3. Read task_00_orchestrator.md
4. Start with Task 01

**Experienced Users:**
1. Review task_00_orchestrator.md for dependency graph
2. Execute tasks in optimal order
3. Assemble outputs

**Updating Existing Documentation:**
1. Identify what changed
2. Check task_00_orchestrator.md for affected tasks
3. Re-run only those tasks
4. Re-assemble final output

## 💡 Tips for Success

- **Start simple:** Run sequentially first time to understand flow
- **Think parallel:** Once comfortable, parallelize for speed
- **Reference upstream:** Always reference Task 02 for file paths
- **Be precise:** Count everything, no placeholders
- **Mark unknowns:** Use [RUNTIME VERIFICATION NEEDED] liberally
- **Check quality:** Use checklists before moving to next task

---

**Generated by:** Modular PROJECT_CONTEXT.md System
**Total Files:** 14 (1 README, 1 shared instructions, 1 orchestrator, 11 task files)
**Total Lines:** ~4,000 lines of detailed instructions and examples
**Estimated Output:** 1,000-3,000 lines of PROJECT_CONTEXT.md
