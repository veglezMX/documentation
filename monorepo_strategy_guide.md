# Monorepo Documentation Strategy Guide

This guide explains how to use the prompt system for monorepos with multiple apps and services.

## 🔍 Detecting a Monorepo

Your repository is likely a monorepo if it has:

✅ Multiple `package.json` files in different directories  
✅ Workspace configuration (`workspaces` in root package.json)  
✅ Monorepo tool config (`nx.json`, `turbo.json`, `lerna.json`, `pnpm-workspace.yaml`)  
✅ Multiple apps/services in folders like `apps/`, `services/`, `packages/`  
✅ Shared libraries/packages used by multiple apps  

**Example Structure**:
```
monorepo-root/
├── package.json              # Root with workspaces
├── apps/
│   ├── web-app/
│   └── admin-dashboard/
├── services/
│   ├── auth-service/
│   └── order-service/
└── packages/
    ├── ui-components/
    └── utils/
```

## 📋 Two Approaches for Monorepos

### Approach 1: Unified Monorepo Analysis (Recommended for Most Cases)
**Use**: [Prompt 1A-Mono](prompt_1a_mono_monorepo_context.md)

**Advantages**:
- ✅ Captures relationships between services
- ✅ Shows complete system architecture
- ✅ Documents shared packages and dependencies
- ✅ Explains inter-service communication
- ✅ Single comprehensive context document

**Best For**:
- Microservices architecture
- Services that communicate with each other
- Shared UI component libraries
- Need to understand the whole system

**Output**: Single `MONOREPO_CONTEXT.md` file

---

### Approach 2: Per-Service Documentation
**Use**: Standard [Prompt 1A](prompt_1a_context_builder.md) on each service individually

**Advantages**:
- ✅ Detailed documentation per service
- ✅ Teams can work independently
- ✅ Easier to maintain for large teams
- ✅ Service-specific focus

**Best For**:
- Very large monorepos (50+ services)
- Services owned by different teams
- Services in different languages
- Completely independent services

**Output**: Multiple `PROJECT_CONTEXT_[service-name].md` files

---

### Approach 3: Hybrid (Best of Both)
**Use**: Prompt 1A-Mono + Prompt 1A per service

**Process**:
1. Run Prompt 1A-Mono → Get `MONOREPO_CONTEXT.md` (system overview)
2. Run Prompt 1A on critical services → Get detailed per-service docs

**Best For**:
- Medium to large monorepos (10-50 services)
- Need both system-level and service-level detail
- Services have different maturity levels

**Output**: 
- 1 `MONOREPO_CONTEXT.md` (overview)
- N `SERVICE_CONTEXT_[name].md` files (details)

---

## 🎯 Decision Matrix

| Monorepo Size | Services Interact? | Team Structure | Recommended Approach |
|---------------|-------------------|----------------|---------------------|
| Small (2-5 services) | Yes | Single team | **Approach 1** (Unified) |
| Small (2-5 services) | No | Single team | Approach 1 or 2 |
| Medium (6-20 services) | Yes | Multiple teams | **Approach 3** (Hybrid) |
| Medium (6-20 services) | No | Multiple teams | Approach 2 (Per-service) |
| Large (20+ services) | Yes | Many teams | **Approach 3** (Hybrid) |
| Large (20+ services) | No | Many teams | Approach 2 (Per-service) |

**Services Interact** = Services call each other's APIs, share events, or have data dependencies

---

## 📁 Folder Structure for Each Approach

### Approach 1: Unified

```
monorepo-root/
├── docs/
│   ├── MONOREPO_CONTEXT.md                  [Prompt 1A-Mono]
│   ├── guides/
│   │   ├── 01-getting-started.md            [Prompt 1B on entire repo]
│   │   ├── 02-system-architecture.md
│   │   ├── 03-service-catalog.md
│   │   └── 04-inter-service-communication.md
│   ├── quality/
│   │   ├── CODE_QUALITY_AUDIT.md            [Prompt 1C on entire repo]
│   │   └── REFACTORING_PLAN.md              [Prompt 1D]
│   └── runtime-analysis/
│       └── [Prompt 2 outputs]
├── apps/
├── services/
└── packages/
```

---

### Approach 2: Per-Service

```
monorepo-root/
├── docs/
│   ├── README.md                            # Index of all service docs
│   │
│   ├── auth-service/
│   │   ├── PROJECT_CONTEXT.md               [Prompt 1A on auth-service]
│   │   ├── guides/                          [Prompt 1B on auth-service]
│   │   ├── quality/                         [Prompt 1C on auth-service]
│   │   └── runtime-analysis/
│   │
│   ├── order-service/
│   │   ├── PROJECT_CONTEXT.md               [Prompt 1A on order-service]
│   │   ├── guides/
│   │   ├── quality/
│   │   └── runtime-analysis/
│   │
│   └── payment-service/
│       ├── PROJECT_CONTEXT.md
│       ├── guides/
│       ├── quality/
│       └── runtime-analysis/
│
├── apps/
├── services/
└── packages/
```

---

### Approach 3: Hybrid (Recommended for Most)

```
monorepo-root/
├── docs/
│   ├── README.md                            # Master index
│   │
│   ├── system/                              # System-level docs
│   │   ├── MONOREPO_CONTEXT.md             [Prompt 1A-Mono]
│   │   ├── guides/
│   │   │   ├── 01-monorepo-overview.md
│   │   │   ├── 02-system-architecture.md
│   │   │   ├── 03-getting-started.md
│   │   │   ├── 04-service-catalog.md
│   │   │   └── 05-deployment-guide.md
│   │   └── quality/
│   │       ├── SYSTEM_QUALITY_AUDIT.md      # Overall health
│   │       └── SYSTEM_REFACTORING_PLAN.md
│   │
│   ├── auth-service/                        # Service-specific docs
│   │   ├── SERVICE_CONTEXT.md              [Prompt 1A on auth-service]
│   │   ├── guides/                          [Prompt 1B on auth-service]
│   │   ├── quality/                         [Prompt 1C on auth-service]
│   │   └── runtime-analysis/
│   │
│   ├── order-service/
│   │   ├── SERVICE_CONTEXT.md
│   │   ├── guides/
│   │   ├── quality/
│   │   └── runtime-analysis/
│   │
│   └── shared-packages/                     # Shared libs docs
│       ├── ui-components/
│       │   └── README.md
│       └── api-client/
│           └── README.md
│
├── apps/
├── services/
└── packages/
```

---

## 🚀 Workflow Examples

### Example 1: New Team Joining (Hybrid Approach)

**Scenario**: New team needs to understand the entire system

**Steps**:
```
Day 1: Team Lead
1. Read docs/system/MONOREPO_CONTEXT.md
2. Read docs/system/guides/02-system-architecture.md
3. Understand service relationships

Day 2: Team Members
1. Read docs/system/guides/03-getting-started.md
2. Setup local environment
3. Run the entire system

Day 3+: Deep Dive
1. Read docs/[their-service]/SERVICE_CONTEXT.md
2. Read service-specific guides
3. Start contributing
```

---

### Example 2: Adding New Service (Unified Approach)

**Scenario**: Need to add a new notification-service

**Steps**:
```
1. Read MONOREPO_CONTEXT.md to understand:
   - Existing service patterns
   - Shared packages available
   - Communication protocols used
   - Deployment procedures

2. Create new service following patterns:
   - Copy structure from similar service
   - Use shared packages
   - Implement standard health checks
   - Follow naming conventions

3. Update documentation:
   - Re-run Prompt 1A-Mono (takes 90 min)
   - Update system architecture diagram
   - Add service to catalog
```

---

### Example 3: Refactoring Shared Package (Hybrid Approach)

**Scenario**: Need to refactor `@monorepo/api-client` package

**Steps**:
```
1. Check impact:
   - Read MONOREPO_CONTEXT.md
   - Find all services using this package
   - Understand current usage patterns

2. Run audit:
   - Run Prompt 1C on the package specifically
   - Get quality audit
   - Run Prompt 1D for refactoring plan

3. Coordinate changes:
   - Package team implements changes
   - Consuming services update
   - Deploy in correct order (package → services → apps)

4. Update docs:
   - Update package README
   - Update MONOREPO_CONTEXT.md (re-run Prompt 1A-Mono)
   - Update affected service docs
```

---

### Example 4: Performance Investigation (Hybrid Approach)

**Scenario**: web-app is slow, need to find bottleneck

**Steps**:
```
1. System-level analysis:
   - Read MONOREPO_CONTEXT.md
   - Check service dependency graph
   - Identify which services web-app calls

2. Run Prompt 2 (Runtime Analysis):
   - On web-app
   - On auth-service
   - On order-service
   - Measure actual latencies

3. Compare results:
   - Check inter-service call times
   - Identify slowest service
   - Check for N+1 queries

4. Run targeted audit:
   - Run Prompt 1C on slow service
   - Get performance-specific recommendations
   - Run Prompt 1D for optimization plan
```

---

## 🔧 Using Prompts with Monorepos

### Running Prompt 1A-Mono

```markdown
**Input Requirements**:
- Access to entire monorepo
- Read access to all folders
- Configuration files visible

**Time**: 90-120 minutes (longer than single-service Prompt 1A)

**When to Run**:
- Initial documentation creation
- After major architectural changes
- Quarterly maintenance
- When adding multiple new services
- When refactoring service boundaries

**Pro Tip**: Run during off-hours or asynchronously
```

---

### Running Prompt 1B on Monorepo

**Two Options**:

#### Option A: System-Level Guides (Using MONOREPO_CONTEXT.md)
```
Input: MONOREPO_CONTEXT.md
Output: 7 guides about the entire system
- Getting started with monorepo
- System architecture overview
- Common workflows (adding services, etc.)
- Service catalog
- Shared packages guide
- Deployment procedures
- Monorepo navigation

Best for: New team members, system-level understanding
```

#### Option B: Service-Specific Guides (Using SERVICE_CONTEXT.md)
```
Input: SERVICE_CONTEXT_auth.md
Output: 7 guides about auth-service specifically
- Getting started with auth-service
- Auth-service architecture
- Common auth workflows
- Auth API reference
- Auth database guide
- Auth deployment
- Auth codebase map

Best for: Team working on specific service
```

**Recommendation**: Do both! System guides + guides for critical services

---

### Running Prompt 1C on Monorepo

**Two Approaches**:

#### Approach A: Whole System Audit
```
Input: MONOREPO_CONTEXT.md
Output: SYSTEM_QUALITY_AUDIT.md

Analyzes:
- Cross-cutting concerns
- Shared package quality
- Inter-service communication patterns
- System-wide anti-patterns
- Overall architecture issues

Time: 90-120 minutes
```

#### Approach B: Per-Service Audit
```
Input: SERVICE_CONTEXT_[name].md
Output: SERVICE_QUALITY_AUDIT_[name].md

Analyzes:
- Service-specific code quality
- Service's internal architecture
- Service's database design
- Service's API design

Time: 60-90 minutes per service
```

**Recommendation**: 
1. Run system audit first (find cross-cutting issues)
2. Run per-service audits for critical services
3. Prioritize issues across entire system

---

### Running Prompt 1D on Monorepo

**Strategy**:

```
1. If using system audit:
   Input: MONOREPO_CONTEXT.md + SYSTEM_QUALITY_AUDIT.md
   Output: SYSTEM_REFACTORING_PLAN.md
   
   Plan includes:
   - Cross-service refactoring
   - Shared package improvements
   - System architecture changes
   - Coordinated deployment strategies

2. If using per-service audits:
   Input: SERVICE_CONTEXT.md + SERVICE_QUALITY_AUDIT.md
   Output: SERVICE_REFACTORING_PLAN_[name].md
   
   Plan includes:
   - Service-specific improvements
   - Independent deployment
   - Service boundaries
```

**Recommendation**: Have both system plan + service plans

---

### Running Prompt 2 on Monorepo

**Challenge**: Can't run entire monorepo at once (too many services)

**Solution**: Prioritized approach

```
Phase 1: Core Services (Week 1)
- Run Prompt 2 on auth-service
- Run Prompt 2 on order-service
- Run Prompt 2 on payment-service
Output: Runtime verification for critical path

Phase 2: Frontend Apps (Week 2)
- Run Prompt 2 on web-app
- Run Prompt 2 on admin-dashboard
Output: End-to-end user flows verified

Phase 3: Supporting Services (Week 3+)
- Run Prompt 2 on notification-service
- Run Prompt 2 on analytics-service
Output: Complete system verification
```

**Time**: 2-4 hours per service = 10-20+ hours total for medium monorepo

---

## 💡 Best Practices for Monorepo Documentation

### 1. Start with System Overview
```
Week 1: Run Prompt 1A-Mono
→ Get MONOREPO_CONTEXT.md
→ Share with entire org
```

### 2. Document Critical Services Deeply
```
Week 2-3: Run Prompt 1A on 3-5 most critical services
→ Get detailed service documentation
→ Team leads can use this
```

### 3. Maintain System-Level Docs
```
Quarterly: Re-run Prompt 1A-Mono
→ Keep system architecture up to date
→ Catch drift early
```

### 4. Service Teams Own Service Docs
```
Ongoing: Each team maintains their service docs
→ Run Prompt 1C quarterly per service
→ Track technical debt per service
```

### 5. Coordinate Refactoring
```
When planning changes:
1. Check MONOREPO_CONTEXT.md for impact
2. Run Prompt 1C on affected services
3. Create coordinated refactoring plan
4. Deploy in correct order
```

---

## 🎓 Learning Paths

### For New Developer (First Week)

**Day 1**: System Understanding
```
1. Read docs/system/MONOREPO_CONTEXT.md (1 hour)
   - Understand overall architecture
   - See all services and their purposes
   - Learn communication patterns

2. Read docs/system/guides/01-monorepo-overview.md (30 min)
   - Get high-level context
   
3. Read docs/system/guides/03-getting-started.md (30 min)
   - Setup instructions
```

**Day 2**: Setup and Exploration
```
1. Follow getting started guide (2-4 hours)
   - Install dependencies
   - Start services locally
   - Verify everything works

2. Explore running system (2 hours)
   - Make test API calls
   - Browse admin dashboard
   - See services interact
```

**Day 3+**: Team-Specific Onboarding
```
1. Read docs/[your-service]/SERVICE_CONTEXT.md (1 hour)
   - Deep dive into your service

2. Read service-specific guides (2 hours)
   - Learn your service's architecture
   - Understand your APIs
   - Learn deployment procedures

3. Make first contribution (rest of week)
   - Fix a small bug
   - Add a feature
   - Submit PR
```

---

### For Tech Lead (System Architect Role)

**Focus**: Understanding cross-service dependencies

```
Week 1: System Analysis
- Read MONOREPO_CONTEXT.md thoroughly
- Study service dependency graph
- Review inter-service communication patterns
- Check shared package usage

Week 2: Quality Assessment
- Run Prompt 1C on entire system
- Review system-wide technical debt
- Identify cross-cutting concerns
- Prioritize improvements

Week 3-4: Planning
- Run Prompt 1D for system refactoring plan
- Coordinate with service teams
- Plan refactoring phases
- Set up tracking
```

---

### For Service Team Lead

**Focus**: Deep understanding of owned service + context

```
Week 1: Context
- Read MONOREPO_CONTEXT.md (system context)
- Read SERVICE_CONTEXT for your service
- Understand dependencies
- Map upstream/downstream services

Week 2: Quality
- Run Prompt 1C on your service
- Review audit results with team
- Run Prompt 1D for refactoring plan
- Prioritize work

Week 3+: Improvement
- Execute refactoring plan
- Track progress
- Update documentation
- Coordinate with dependent services
```

---

## 🔄 Maintenance Schedule

### Weekly
- Update service README files when changes made
- Document new endpoints in API docs
- Update deployment notes

### Monthly
- Run Prompt 1C on recently modified services
- Review technical debt
- Update refactoring plans

### Quarterly
- Re-run Prompt 1A-Mono (system overview)
- Re-run Prompt 1A on critical services
- Run Prompt 2 on core services
- Review and publish updates

### Annually
- Complete documentation refresh
- Re-run all prompts
- Archive old versions
- Plan documentation improvements

---

## 📊 Success Metrics

### Documentation Coverage
- [ ] System overview complete (MONOREPO_CONTEXT.md)
- [ ] All services cataloged
- [ ] All shared packages documented
- [ ] Service dependencies mapped
- [ ] Getting started guide tested

### Team Productivity
- [ ] New dev onboarding: < 2 days (down from 1-2 weeks)
- [ ] Cross-team collaboration improved
- [ ] Reduced "who owns this?" questions
- [ ] Faster incident response (know service boundaries)

### Code Quality
- [ ] Technical debt per service tracked
- [ ] Cross-service anti-patterns identified
- [ ] Refactoring plans in place
- [ ] Progress measured quarterly

---

## 🆘 Common Challenges & Solutions

### Challenge 1: "Documentation is overwhelming"
**Problem**: MONOREPO_CONTEXT.md is 20,000 words

**Solution**: 
- Create executive summary at top
- Use hybrid approach (system + service docs)
- Create navigation guides by role
- Build internal search

---

### Challenge 2: "Docs get out of sync quickly"
**Problem**: 50 services, docs lag behind code

**Solution**:
- Service teams own service docs
- Automate what you can (API specs → docs)
- Quarterly regeneration cadence
- Make docs part of PR checklist

---

### Challenge 3: "Don't know which services changed"
**Problem**: Can't tell if re-running prompts needed

**Solution**:
- Use git to detect changes
- Trigger Prompt 1A-Mono when:
  - New service added
  - Service removed
  - Major refactoring
- Use build system to detect affected services

---

### Challenge 4: "Takes too long to document everything"
**Problem**: 50 services × 2 hours = 100 hours

**Solution**:
- Prioritize critical path (10 most important services)
- Use system-level docs for overview
- Document on-demand as teams need
- Parallel work: different teams document their services

---

## 🎯 Recommended Strategy by Monorepo Size

### Small Monorepo (2-10 services)
```
✅ Do:
- Run Prompt 1A-Mono (unified approach)
- Run Prompt 1B for system guides
- Run Prompt 1C for system audit
- Run Prompt 1D for system refactoring plan
- Run Prompt 2 on all services

⏱️ Time: 1-2 days total
💰 ROI: Immediate
```

### Medium Monorepo (10-30 services)
```
✅ Do:
- Run Prompt 1A-Mono (system overview)
- Run Prompt 1A on 5-10 critical services
- Run Prompt 1B on system + critical services
- Run Prompt 1C on system + critical services
- Run Prompt 1D for coordinated refactoring
- Run Prompt 2 on core request path

⏱️ Time: 3-5 days spread over 2-3 weeks
💰 ROI: Within 1-2 quarters
```

### Large Monorepo (30+ services)
```
✅ Do:
- Run Prompt 1A-Mono (system overview)
- Per-team: Run Prompt 1A on owned services
- Create system guides (Prompt 1B on monorepo)
- Per-team: Run Prompt 1C + 1D on owned services
- Run Prompt 2 on critical path services only

⏱️ Time: 2-3 weeks, distributed across teams
💰 ROI: Within 2-4 quarters

📌 Key: Distribute work across teams
```

---

## 📝 Summary

| Scenario | Recommended Approach | Primary Prompt | Output |
|----------|---------------------|----------------|--------|
| Small monorepo, tight integration | Unified | 1A-Mono | MONOREPO_CONTEXT.md |
| Large monorepo, loose coupling | Per-service | 1A per service | Multiple contexts |
| Medium monorepo, mixed | Hybrid | 1A-Mono + 1A | System + service docs |
| Need relationships mapped | Unified or Hybrid | 1A-Mono | Dependency graphs |
| Service teams work independently | Per-service | 1A per service | Team-owned docs |

**Most Common Recommendation**: **Hybrid Approach** (Prompt 1A-Mono + Prompt 1A on critical services)

**Next Step**: Determine your monorepo size and coupling level, then choose your approach and start with [Prompt 1A-Mono](prompt_1a_mono_monorepo_context.md)!
