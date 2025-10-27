# Complete Prompt System - Quick Reference

A comprehensive system for documenting, analyzing, and improving any undocumented codebase using 5 specialized AI prompts.

## 📋 All Prompts Overview

| Prompt | Name | Input | Output | Time | Purpose |
|--------|------|-------|--------|------|---------|
| **1A** | Context Builder | Single codebase | PROJECT_CONTEXT.md | 60-90 min | Extract technical facts |
| **1A-Mono** | Monorepo Context Builder | Monorepo | MONOREPO_CONTEXT.md | 90-120 min | Map services & relationships |
| **1B** | Documentation Generator | 1A/1A-Mono output | 7 human guides | 90-120 min | Create readable docs |
| **1C** | Code Quality Audit | 1A/1A-Mono output | CODE_QUALITY_AUDIT.md | 60-90 min | Find issues |
| **1D** | Refactoring Plan | 1A/1A-Mono + 1C | REFACTORING_PLAN.md | 90-120 min | Plan improvements |
| **2** | Runtime Verification | 1A/1A-Mono + running app | 6 verified docs | 120-180 min | Verify everything |

**Total Prompts**: 6 specialized prompts  
**Total Output**: 16 comprehensive documents (more for monorepos)

---

## 🎯 Use Cases & Workflows

### Use Case 1: Complete Documentation (Most Common)
**Goal**: Document everything from scratch  
**Timeline**: 1-2 days

```
Step 1: Run Prompt 1A → Get PROJECT_CONTEXT.md (1.5 hours)
Step 2: Run Prompt 1B → Get 7 guides (2 hours)
Step 3: Review and publish → Team has docs! (30 min)

Optional:
Step 4: Run Prompt 1C → Get quality audit (1.5 hours)
Step 5: Run Prompt 1D → Get refactoring plan (2 hours)
Step 6: Run Prompt 2 → Get verification (3 hours)
```

**Result**: Complete documentation suite with quality analysis

---

### Use Case 2: Quick Start Documentation Only
**Goal**: Get new developers productive fast  
**Timeline**: 3-4 hours

```
Step 1: Run Prompt 1A → Get context (1.5 hours)
Step 2: Run Prompt 1B → Get guides (2 hours)
Step 3: Share Getting Started guide → Done! (30 min)
```

**Result**: New devs can onboard in 1 day instead of 1 week

---

### Use Case 3: Code Quality Assessment
**Goal**: Understand technical debt and plan improvements  
**Timeline**: 4-6 hours

```
Step 1: Run Prompt 1A → Get context (1.5 hours)
Step 2: Run Prompt 1C → Get audit report (1.5 hours)
Step 3: Run Prompt 1D → Get refactoring plan (2 hours)
Step 4: Review and prioritize → Ready to improve! (1 hour)
```

**Result**: Actionable refactoring plan with code examples

---

### Use Case 4: Pre-Production Audit
**Goal**: Ensure code quality before launch  
**Timeline**: 8-10 hours

```
Step 1: Run Prompt 1A → Get context (1.5 hours)
Step 2: Run Prompt 1C → Get audit (1.5 hours)
Step 3: Fix critical issues (varies)
Step 4: Run Prompt 2 → Verify fixes (3 hours)
Step 5: Run Prompt 1C again → Confirm quality (1.5 hours)
```

**Result**: Production-ready code with verified quality

---

### Use Case 5: AI Coding Assistant Context
**Goal**: Give AI full understanding of your codebase  
**Timeline**: 1.5 hours

```
Step 1: Run Prompt 1A → Get PROJECT_CONTEXT.md (1.5 hours)
Step 2: Feed to Claude/GPT → AI understands codebase!
```

**Result**: AI gives context-aware code suggestions

---

### Use Case 6: Monorepo with Multiple Services ⭐ NEW
**Goal**: Document entire monorepo with service relationships  
**Timeline**: 2-3 hours

```
Step 1: Run Prompt 1A-Mono → Get MONOREPO_CONTEXT.md (2 hours)
        - Maps all services and apps
        - Shows dependencies between services
        - Documents shared packages
        
Step 2: Run Prompt 1B → Get system guides (2 hours)
Step 3: (Optional) Run Prompt 1A on critical services → Get detailed docs
```

**Result**: Complete monorepo documentation with service relationships

**When to Use**: 
- Multiple apps/services in one repo
- Microservices architecture
- Shared component libraries
- Need to understand inter-service dependencies

---

### Use Case 7: Large Monorepo (Hybrid Approach) ⭐ NEW
**Goal**: System overview + detailed service docs  
**Timeline**: 1 week (distributed across teams)

```
Step 1: Architecture team runs Prompt 1A-Mono (2 hours)
        → System overview for everyone
        
Step 2: Each service team runs Prompt 1A on their service (1.5 hours/team)
        → Detailed service documentation
        
Step 3: Combine into unified documentation structure
```

**Result**: System-level + service-level documentation

---

## 📁 Output Files Reference

### Folder Structure (Single Project)
```
project-documentation/
├── context/
│   └── PROJECT_CONTEXT.md           [Prompt 1A]
├── guides/
│   ├── 01-getting-started.md        [Prompt 1B]
│   ├── 02-architecture-guide.md     [Prompt 1B]
│   ├── 03-common-workflows.md       [Prompt 1B]
│   ├── 04-api-reference.md          [Prompt 1B]
│   ├── 05-database-guide.md         [Prompt 1B]
│   ├── 06-operations-guide.md       [Prompt 1B]
│   └── 07-codebase-map.md           [Prompt 1B]
├── quality/
│   ├── CODE_QUALITY_AUDIT.md        [Prompt 1C]
│   └── REFACTORING_PLAN.md          [Prompt 1D]
└── runtime-analysis/
    ├── 08-setup-verification.md     [Prompt 2]
    ├── 09-runtime-behavior.md       [Prompt 2]
    ├── 10-request-flow-analysis.md  [Prompt 2]
    ├── 11-integration-deep-dive.md  [Prompt 2]
    ├── 12-technical-diagrams.md     [Prompt 2]
    ├── 13-findings-summary.md       [Prompt 2]
    └── diagrams/*.mermaid           [Prompt 2]
```

### Folder Structure (Monorepo - Unified Approach) ⭐
```
monorepo-documentation/
├── context/
│   └── MONOREPO_CONTEXT.md          [Prompt 1A-Mono]
├── guides/
│   ├── 01-monorepo-overview.md      [Prompt 1B with monorepo context]
│   ├── 02-system-architecture.md
│   ├── 03-service-catalog.md
│   ├── 04-getting-started.md
│   └── ...
├── quality/
│   ├── SYSTEM_QUALITY_AUDIT.md      [Prompt 1C on monorepo]
│   └── SYSTEM_REFACTORING_PLAN.md   [Prompt 1D]
└── runtime-analysis/
    └── [6 verification docs]
```

### Folder Structure (Monorepo - Hybrid Approach) ⭐
```
monorepo-documentation/
├── system/                          # System-level docs
│   ├── MONOREPO_CONTEXT.md         [Prompt 1A-Mono]
│   ├── guides/                      [Prompt 1B on system]
│   └── quality/
│
├── auth-service/                    # Service-specific docs
│   ├── SERVICE_CONTEXT.md          [Prompt 1A on service]
│   ├── guides/                      [Prompt 1B on service]
│   └── quality/
│
├── order-service/
│   └── [same structure]
│
└── payment-service/
    └── [same structure]
```

See [Monorepo Strategy Guide](monorepo_strategy_guide.md) for detailed folder strategies.

---

## 🔗 Prompt Dependencies

```
                    CODEBASE TYPE DETECTION
                            │
            ┌───────────────┴───────────────┐
            │                               │
      Single Project                   Monorepo
            │                               │
            ▼                               ▼
    ┌─────────────┐              ┌──────────────────┐
    │  Prompt 1A  │              │  Prompt 1A-Mono  │
    │   Context   │              │Monorepo Context  │
    └─────────────┘              └──────────────────┘
            │                               │
    ┌───────┴────────┬────────┬────────────┼────────┐
    │                │        │            │        │
    ▼                ▼        ▼            ▼        ▼
┌────────┐  ┌─────────┐  ┌─────────┐  ┌──────┐  ┌──────────┐
│ 1B Docs│  │ 1C Audit│  │2 Runtime│  │1A per│  │  Feed AI │
└────────┘  └─────────┘  └─────────┘  │service│ └──────────┘
                  │                    └──────┘
                  │ + 1A/1A-Mono
                  ▼
            ┌─────────┐
            │ 1D Plan │
            └─────────┘
```

**Monorepo Detection**:
- ✅ Multiple package.json files
- ✅ Workspace config (workspaces, nx.json, turbo.json, lerna.json)
- ✅ Multiple apps in folders like apps/, services/, packages/
- ✅ Shared libraries used across apps

**Decision**:
- **Is Monorepo?** → Use Prompt 1A-Mono
- **Single Project?** → Use Prompt 1A
- **Hybrid?** → Use both (1A-Mono for overview + 1A for critical services)

See: [Monorepo Strategy Guide](monorepo_strategy_guide.md) for detailed decision matrix

---

## 🚀 Quick Start Guide

### Prerequisites
- Access to codebase (read-only for 1A, 1B, 1C, 1D)
- Ability to run code (only for Prompt 2)
- AI assistant with file access (Claude, GPT, etc.)

### Step-by-Step

#### 1. Get the Prompts
Download all prompt files:
- [prompt_1a_context_builder.md](prompt_1a_context_builder.md) - Single project context
- [prompt_1a_mono_monorepo_context.md](prompt_1a_mono_monorepo_context.md) - Monorepo context ⭐
- [prompt_1b_documentation_generator.md](prompt_1b_documentation_generator.md) - Human docs
- [prompt_1c_code_quality_audit.md](prompt_1c_code_quality_audit.md) - Quality audit
- [prompt_1d_refactoring_plan.md](prompt_1d_refactoring_plan.md) - Refactoring plan
- [prompt_2_runtime_analysis.md](prompt_2_runtime_analysis.md) - Runtime verification

#### 2. Create Documentation Folder
```bash
mkdir -p project-documentation/{context,guides,quality,runtime-analysis/diagrams}
cd project-documentation
```

#### 3. Run Prompt 1A
```
1. Open your AI assistant
2. Upload your codebase (or give it access)
3. Paste Prompt 1A
4. Wait 60-90 minutes
5. Save output as context/PROJECT_CONTEXT.md
```

#### 4. Run Prompt 1B
```
1. Open your AI assistant
2. Upload PROJECT_CONTEXT.md
3. Paste Prompt 1B
4. Wait 90-120 minutes
5. Save 7 outputs to guides/ folder
```

#### 5. (Optional) Run Prompt 1C
```
1. Open your AI assistant
2. Upload PROJECT_CONTEXT.md
3. Paste Prompt 1C
4. Wait 60-90 minutes
5. Save output as quality/CODE_QUALITY_AUDIT.md
```

#### 6. (Optional) Run Prompt 1D
```
1. Open your AI assistant
2. Upload PROJECT_CONTEXT.md and CODE_QUALITY_AUDIT.md
3. Paste Prompt 1D
4. Wait 90-120 minutes
5. Save output as quality/REFACTORING_PLAN.md
```

#### 7. (Optional) Run Prompt 2
```
1. Open your AI assistant with code execution
2. Upload PROJECT_CONTEXT.md
3. Give it access to your running application
4. Paste Prompt 2
5. Wait 120-180 minutes
6. Save 6 outputs to runtime-analysis/ folder
```

---

## 💡 Tips & Best Practices

### For Better Results

#### Before Running Prompts
- ✅ Ensure code is in a stable state
- ✅ Have dependencies installed
- ✅ Remove unnecessary files (node_modules, build artifacts)
- ✅ Have .env.example or config examples ready

#### During Prompt Execution
- ✅ Let the AI work through all phases
- ✅ Don't interrupt for small errors
- ✅ Review output incrementally if possible
- ✅ Take notes on what's unclear

#### After Getting Results
- ✅ Review for obvious errors
- ✅ Test examples in docs
- ✅ Get team feedback
- ✅ Make minor edits as needed
- ✅ Publish to team

### Common Issues & Solutions

#### Issue: Prompt times out
**Solution**: Break into smaller chunks, or use a more capable AI model

#### Issue: Output has inaccuracies
**Solution**: Run Prompt 2 for verification, or manually correct PROJECT_CONTEXT.md

#### Issue: Too much output
**Solution**: That's expected! Focus on specific sections as needed

#### Issue: Code examples don't work
**Solution**: They're templates - adapt to your actual code patterns

---

## 📊 What Each Prompt Produces

### Prompt 1A Output Highlights
```markdown
PROJECT_CONTEXT.md (5,000-10,000 words)
├── Project identity
├── Tech stack
├── Directory structure  
├── Dependencies (all listed)
├── Architecture layers
├── Complete data model
├── All API endpoints
├── Component catalog
├── External integrations
├── Configuration needs
├── Critical workflows
└── Deployment context
```

### Prompt 1B Output Highlights
```markdown
7 Guide Files (20,000-35,000 words total)

01-getting-started.md
- Setup instructions
- First code change
- Troubleshooting

02-architecture-guide.md
- Design patterns
- Data flow
- System diagrams

03-common-workflows.md
- How to add endpoints
- How to add tables
- How to test

04-api-reference.md
- All endpoints documented
- Request/response examples
- Error codes

05-database-guide.md
- Schema documentation
- Common queries
- Migrations

06-operations-guide.md
- Deployment procedures
- Monitoring setup
- Runbooks

07-codebase-map.md
- Navigation guide
- File index
- Module reference
```

### Prompt 1C Output Highlights
```markdown
CODE_QUALITY_AUDIT.md (15,000-25,000 words)
├── Executive summary
├── Severity breakdown (🔴🟠🟡🟢)
├── Architecture anti-patterns
├── Data model issues
├── API design problems
├── Security vulnerabilities
├── Performance bottlenecks
├── Testing gaps
├── Technical debt analysis
├── Risk assessment
└── Prioritization matrix
```

### Prompt 1D Output Highlights
```markdown
REFACTORING_PLAN.md (20,000-35,000 words)
├── Phased roadmap (4 phases)
├── Detailed refactoring guides
│   ├── Before/after code
│   ├── Migration steps
│   ├── Testing strategy
│   └── Deployment approach
├── Testing strategy
├── Deployment procedures
├── Knowledge transfer plan
├── Success metrics
└── Code templates
```

### Prompt 2 Output Highlights
```markdown
6 Verification Documents (15,000-25,000 words)

08-setup-verification.md
- Actual setup that worked
- Real dependencies
- Configuration verified

09-runtime-behavior.md
- Startup sequence
- Log locations
- Loaded config

10-request-flow-analysis.md
- Actual performance metrics
- Real database queries
- Measured timings

11-integration-deep-dive.md
- External services tested
- Real behavior documented
- Actual error handling

12-technical-diagrams.md
- Runtime-verified diagrams
- Mermaid source included
- Actual call flows

13-findings-summary.md
- Corrections to 1A/1B
- Performance baselines
- Recommendations
```

---

## 🔄 Maintenance & Updates

### When to Regenerate

#### Prompt 1A (Context)
**Frequency**: Quarterly or after major changes  
**Triggers**:
- New modules added
- Architecture changes
- Database schema changes
- Major dependency updates

#### Prompt 1B (Guides)
**Frequency**: After 1A regeneration or as needed  
**Triggers**:
- PROJECT_CONTEXT.md updated
- API changes
- New features added
- User feedback

#### Prompt 1C (Audit)
**Frequency**: Monthly or after refactoring  
**Triggers**:
- Completing refactoring work
- Before major releases
- Security reviews
- Performance concerns

#### Prompt 1D (Plan)
**Frequency**: After audit or when priorities change  
**Triggers**:
- New audit completed
- Priorities changed
- Team capacity changed

#### Prompt 2 (Verification)
**Frequency**: Quarterly  
**Triggers**:
- Performance regression suspected
- Before production releases
- After infrastructure changes

---

## 📈 Success Metrics

### Documentation Quality
- [ ] New dev onboarding: < 1 day
- [ ] Setup success rate: > 95%
- [ ] Documentation referenced weekly
- [ ] Reduced repeated questions

### Code Quality
- [ ] Critical issues: 0
- [ ] High priority issues: < 5
- [ ] Test coverage: > 80%
- [ ] Performance improved: > 20%

### Team Productivity
- [ ] Code review time: -30%
- [ ] Bug fix time: -40%
- [ ] Feature delivery: +25%
- [ ] Incident response: -50%

---

## 🎓 Learning Path

### For First-Time Users
```
Day 1: Run Prompt 1A
       - Understand what it produces
       - Review PROJECT_CONTEXT.md
       
Day 2: Run Prompt 1B
       - Get familiar with guides
       - Share with team
       
Day 3: Team feedback
       - Make minor corrections
       - Publish documentation
       
Week 2: Run Prompt 1C
        - Understand code issues
        
Week 3: Run Prompt 1D
        - Plan improvements
        
Month 2: Run Prompt 2
         - Verify everything
```

### For Experienced Users
```
Hour 1-2: Run Prompt 1A
Hour 3-4: Run Prompt 1B
Hour 5-6: Run Prompt 1C
Hour 7-8: Run Prompt 1D
Day 2: Run Prompt 2
Day 3: Review and publish all
```

---

## 🆘 Getting Help

### Issues with Prompts
- Review the prompt instructions carefully
- Check you have all required inputs
- Try breaking large codebases into modules
- Adjust time expectations for large projects

### Questions About Outputs
- Refer to example sections in prompts
- Cross-reference multiple outputs
- Run Prompt 2 to verify uncertain items
- Manually validate critical sections

### Technical Problems
- Ensure AI has proper file access
- Check for timeout settings
- Try different AI models
- Break into smaller chunks

---

## 📚 Additional Resources

### Included Files
1. `prompt_1a_context_builder.md` - Context extraction for single projects
2. `prompt_1a_mono_monorepo_context.md` - Context extraction for monorepos ⭐
3. `prompt_1b_documentation_generator.md` - Human docs prompt
4. `prompt_1c_code_quality_audit.md` - Quality audit prompt
5. `prompt_1d_refactoring_plan.md` - Refactoring plan prompt
6. `prompt_2_runtime_analysis.md` - Runtime verification prompt
7. `updated_complete_structure.md` - Folder organization guide
8. `complete_workflow_guide.md` - Detailed workflow explanation
9. `monorepo_strategy_guide.md` - Monorepo-specific strategies ⭐

### External Resources
- OWASP Top 10 (for security issues)
- Clean Code principles (for quality)
- Martin Fowler's Refactoring (for patterns)
- System Design resources (for architecture)

---

## 💪 Next Steps

### Immediate (Today)
1. Download all prompt files
2. Create documentation folder structure
3. Run Prompt 1A on your codebase

### This Week
1. Run Prompt 1B to get guides
2. Review outputs with team
3. Publish Getting Started guide
4. Onboard next new developer using docs

### This Month
1. Run Prompt 1C for quality audit
2. Run Prompt 1D for refactoring plan
3. Start addressing critical issues
4. Track improvements

### This Quarter
1. Run Prompt 2 for verification
2. Complete Phase 0 refactoring
3. Measure productivity improvements
4. Schedule quarterly regeneration

---

## 🎉 Expected Outcomes

After running all prompts, you will have:

✅ **Complete understanding** of your codebase  
✅ **Professional documentation** for your team  
✅ **Detailed quality report** with specific issues  
✅ **Actionable refactoring plan** with code examples  
✅ **Verified metrics** from runtime analysis  
✅ **Improved onboarding** (5 days → 1 day)  
✅ **Better code quality** (track and reduce debt)  
✅ **Faster development** (clear patterns and docs)  
✅ **Reduced incidents** (better understanding)  

**ROI**: Positive after 2-3 new developers or 1 major incident

---

## 📝 Summary

| If you want to... | Run these prompts... | Get this... | Time |
|------------------|---------------------|-------------|------|
| Document single project | 1A + 1B | Context + 7 guides | 3-4h |
| Document monorepo | 1A-Mono + 1B | Monorepo context + guides | 4-5h |
| Assess quality | 1A (or 1A-Mono) + 1C | Context + audit | 2-3h |
| Plan improvements | 1A (or 1A-Mono) + 1C + 1D | Context + audit + plan | 4-6h |
| Verify runtime | 1A (or 1A-Mono) + 2 | Context + verification | 3-5h |
| Do everything (single) | 1A + 1B + 1C + 1D + 2 | Complete suite | 8-12h |
| Do everything (monorepo) | 1A-Mono + 1B + 1C + 1D + 2 | Complete monorepo suite | 10-14h |

**For Single Projects**: Start with Prompt 1A + 1B (get usable docs in 4 hours)  
**For Monorepos**: Start with Prompt 1A-Mono + 1B (get system docs in 5 hours)

---

**Ready to start?** 
- **Single Project**: Run [Prompt 1A](prompt_1a_context_builder.md) now!
- **Monorepo**: Run [Prompt 1A-Mono](prompt_1a_mono_monorepo_context.md) now!

Transform your undocumented codebase into a well-documented, continuously improving project!
