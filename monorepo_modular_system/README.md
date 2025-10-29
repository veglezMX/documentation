# Monorepo Context Builder - Modular System

## 🎉 Welcome!

This package contains a **modular system** for analyzing and documenting monorepos of any size, complexity, or programming language. By breaking down the analysis into 11 atomic tasks, this system prevents LLM overload and enables efficient, high-quality documentation generation.

---

## 📦 What's Included

This package contains **14 files**:

### 🚀 **START HERE**
1. **README.md** (this file) - System overview and quick start
2. **shared_instructions.md** - Core formatting rules and standards
3. **task_00_orchestrator.md** - Execution strategies and dependencies

### 📝 **Task Files** (11 atomic units)
4. **task_01_monorepo_identity.md** - Identify monorepo tool and type
5. **task_02_repository_structure.md** - Map directory structure
6. **task_03_service_app_inventory.md** - Profile all packages
7. **task_04_dependency_graph.md** - Map dependencies
8. **task_05_data_architecture.md** - Document databases
9. **task_06_shared_infrastructure.md** - CI/CD and tooling
10. **task_07_technology_stack.md** - Technology summary
11. **task_08_cross_cutting_concerns.md** - Auth, logging, etc.
12. **task_09_deployment_strategy.md** - Versioning and deployment
13. **task_10_operational_runbooks.md** - How-to procedures
14. **task_11_known_issues.md** - Technical debt and gaps

---

## 🎯 Quick Start

### For First-Time Users

**Step 1: Read the Foundation** (5 minutes)
```bash
1. Read this README completely
2. Read shared_instructions.md
3. Read task_00_orchestrator.md
```

**Step 2: Choose Your Strategy** (1 minute)
- **Linear**: Safest, execute tasks 01→11 in order
- **Parallel**: Fastest, run multiple tasks simultaneously
- **Hybrid**: Balanced, mix sequential and parallel execution

See `task_00_orchestrator.md` for detailed strategy explanations.

**Step 3: Execute Tasks** (3-4 hours total)
```bash
1. Start with Task 01 (20 min)
2. Continue through Task 11
3. Each task produces an OUTPUT.md file
4. Follow dependencies shown in orchestrator
```

**Step 4: Assemble Final Document** (30 minutes)
```bash
Combine all task outputs into: MONOREPO_CONTEXT.md
(See task_00_orchestrator.md for assembly instructions)
```

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────┐
│   shared_instructions.md            │ ← Read FIRST for every task
│   (Formatting & Quality Standards)  │
└─────────────────────────────────────┘
                ↓
┌─────────────────────────────────────┐
│   task_00_orchestrator.md           │ ← Dependency map & strategies
│   (Execution Planning)              │
└─────────────────────────────────────┘
                ↓
┌─────────────────────────────────────┐
│   Foundation Tasks (01-02)          │ ← No dependencies
│   - Monorepo Identity              │
│   - Repository Structure            │
└─────────────────────────────────────┘
                ↓
┌─────────────────────────────────────┐
│   Core Analysis (03)                │ ← Longest task
│   - Service/App Inventory           │
└─────────────────────────────────────┘
                ↓
┌─────────────────────────────────────┐
│   Dependent Tasks (04-09)           │ ← Need Task 03
│   - Dependencies, Data, Tech, etc.  │
└─────────────────────────────────────┘
                ↓
┌─────────────────────────────────────┐
│   Final Tasks (10-11)               │ ← Need most tasks complete
│   - Runbooks, Known Issues          │
└─────────────────────────────────────┘
                ↓
┌─────────────────────────────────────┐
│   MONOREPO_CONTEXT.md               │ ← Final assembled document
└─────────────────────────────────────┘
```

---

## 📊 What You'll Get

### Output Files
- **11 Task Outputs** (`task_XX_[name]_OUTPUT.md`)
- **1 Final Document** (`MONOREPO_CONTEXT.md`)

### Content Coverage
- ✅ Monorepo tool and structure
- ✅ Complete service/app inventory with dependencies
- ✅ Service communication map and dependency graph
- ✅ Database architecture and data ownership
- ✅ Technology stack breakdown
- ✅ CI/CD pipelines and build system
- ✅ Authentication, logging, and cross-cutting concerns
- ✅ Deployment strategy and versioning
- ✅ Operational runbooks and troubleshooting
- ✅ Known technical debt and gaps

---

## 🎓 Key Features

### 1. **Language-Agnostic**
Works with ANY programming language:
- JavaScript/TypeScript (npm, yarn, pnpm)
- Python (pip, poetry, pipenv)
- Java (Maven, Gradle)
- C#, Go, Ruby, PHP, Rust, etc.

### 2. **Tool-Agnostic**
Supports any monorepo tool or none at all:
- ✅ Nx, Turborepo, Lerna
- ✅ Yarn/pnpm/npm workspaces
- ✅ Rush, Bazel
- ✅ Custom/manual workspaces
- ✅ No tool (legacy projects)

### 3. **Prevents LLM Overload**
- Each task is scoped to 10-30 minutes
- Atomic units can be executed independently
- Clear prerequisites prevent missing dependencies

### 4. **Smart Dependency Management**
- Foundation tasks executed first (structure mapping)
- Outputs reused by dependent tasks (no duplication)
- Parallel execution possible where dependencies allow

### 5. **Quality-Focused**
- Explicit quality checklists per task
- No placeholders or templates allowed
- Actual data from codebase required
- Cross-referencing instead of duplication

---

## 📐 Design Principles

1. **Modularity** - Each task is self-contained and focused
2. **Reusability** - Foundation task outputs feed multiple consumers
3. **Scalability** - Works for 5 packages or 500 packages
4. **Maintainability** - Update only what changed
5. **Quality** - Explicit standards prevent incomplete work
6. **Precision** - No vague statements, only verified facts

---

## ⏱️ Time Estimates

### By Monorepo Size

**Small Monorepo** (5-15 packages)
- Foundation (Tasks 01-02): 40 min
- Core Analysis (Task 03): 30 min
- Dependent Tasks (04-09): 90 min
- Final Tasks (10-11): 20 min
- **Total: ~3 hours**

**Medium Monorepo** (15-40 packages)
- Foundation: 40 min
- Core Analysis: 60 min
- Dependent Tasks: 90 min
- Final Tasks: 20 min
- **Total: ~3.5 hours**

**Large Monorepo** (40+ packages)
- Foundation: 40 min
- Core Analysis: 90+ min (sample approach)
- Dependent Tasks: 90 min
- Final Tasks: 20 min
- **Total: ~4 hours**

---

## 🚀 Execution Strategies

### Strategy 1: Linear (Safest)
**Best for**: First-time users, uncertain complexity

**Process**: Execute tasks 01→02→03→...→11 sequentially

**Pros**: Simple, no risk of missed dependencies  
**Cons**: Slowest (~3-4 hours)

### Strategy 2: Parallel (Fastest)
**Best for**: Experienced users, multiple LLM sessions

**Process**:
1. Tasks 01-02 (sequential)
2. Task 03 (must complete)
3. Tasks 04-09 (all parallel)
4. Tasks 10-11 (sequential)

**Pros**: Fastest (~90-100 minutes)  
**Cons**: Complex coordination

### Strategy 3: Hybrid (Recommended)
**Best for**: Solo work, balanced approach

**Process**:
1. Tasks 01-02 (sequential)
2. Task 03 (sequential)
3. Tasks 04,06,07 (parallel batch 1)
4. Tasks 05,08,09 (parallel batch 2)
5. Tasks 10-11 (sequential)

**Pros**: Balanced speed and simplicity  
**Cons**: Not quite as fast as full parallel

---

## 📝 Usage Examples

### Example 1: TypeScript Monorepo with Nx
```bash
# System: Nx + pnpm + TypeScript
# Size: 25 packages (3 apps, 8 services, 14 shared libs)
# Strategy: Hybrid
# Time: ~3.5 hours
# Result: Complete context document with dependency graphs
```

### Example 2: Mixed-Language Microservices
```bash
# System: No tool, manual workspaces
# Languages: Node.js, Python, Go
# Size: 12 services
# Strategy: Linear
# Time: ~3 hours
# Result: Service inventory with communication map
```

### Example 3: Legacy Java Monorepo
```bash
# System: Maven multi-module
# Size: 40 modules
# Strategy: Hybrid with sampling
# Time: ~4 hours
# Result: Architecture doc with focus on key modules
```

---

## 🔧 Troubleshooting

### Problem: Task takes much longer than estimated
**Solution**: 
- Focus on most important 80%
- Note what was skipped
- Continue to maintain momentum

### Problem: Missing prerequisite information
**Solution**: 
- Verify prerequisite task completed
- Re-run if needed
- Note gap in output

### Problem: Monorepo is too large (100+ packages)
**Solution**: 
- Sample representative packages
- Document patterns instead of listing all
- Note analysis is representative

### Problem: No monorepo tool detected
**Solution**: 
- Mark as "Manual workspace management"
- Infer structure from directories
- Document actual organization

---

## 📚 Additional Resources

### Related Documents
- **Original Prompt**: `prompt_1a_mono_monorepo_context.md` (source material)
- **Workflow Guide**: `complete_workflow_guide.md` (if available)
- **Monorepo Strategy**: `monorepo_strategy_guide.md` (if available)

### Next Steps After Completion
1. **Generate human-friendly docs** (Prompt 1B)
2. **Run code quality audit** (Prompt 1C)
3. **Create refactoring plan** (Prompt 1D)
4. **Perform runtime verification** (Prompt 2)

---

## ✅ Success Criteria

Your analysis is successful when:

✓ **Completeness**: All 11 tasks executed and outputs produced  
✓ **Quality**: No placeholders, all actual data from codebase  
✓ **Accuracy**: Cross-references work, no contradictions  
✓ **Actionability**: Runbooks are executable, commands work  
✓ **Clarity**: Any developer can understand the monorepo from docs  
✓ **Maintenance**: Easy to update specific sections when things change  

---

## 🆘 Support

### Common Questions

**Q: Can I skip tasks?**  
A: Not recommended. Follow dependencies in orchestrator. Skipping creates gaps.

**Q: Can I customize task scope?**  
A: Yes, but maintain output format for assembly to work correctly.

**Q: What if my monorepo doesn't match the patterns?**  
A: Document what exists. System is flexible. Note deviations in observations.

**Q: How often should I update documentation?**  
A: After major changes (new service, dependency updates, architecture shifts).

**Q: Can I automate this?**  
A: Partially. Tasks can be scripted, but analysis requires human/LLM judgment.

---

## 🎯 Best Practices

1. **Read shared_instructions.md before EVERY task**
2. **Follow the dependency graph** - Don't skip prerequisites
3. **Use actual data** - Never use placeholders or templates
4. **Cross-reference wisely** - Don't duplicate, reference earlier tasks
5. **Quality over speed** - Better to take 4 hours and get it right
6. **Document gaps** - Explicitly note missing information
7. **Review outputs** - Check quality checklist before proceeding

---

## 📄 License & Attribution

This modularization system was created to break down the comprehensive monorepo analysis prompt into manageable, atomic units that prevent LLM context overload while maintaining high-quality output.

**Methodology**: Based on proven software engineering principles of modularity, separation of concerns, and dependency management.

---

## 🚦 Get Started Now

1. ✅ You've read this README
2. → Read `shared_instructions.md` next
3. → Read `task_00_orchestrator.md` for execution strategy
4. → Start with `task_01_monorepo_identity.md`

**Good luck with your monorepo analysis!** 🎉

---

**Version**: 1.0  
**Last Updated**: 2025-10-28  
**Compatible With**: Any monorepo, any language, any tool (or no tool)
