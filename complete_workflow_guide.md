# Complete Documentation Workflow

This guide explains how Prompts 1A, 1B, and 2 work together to create comprehensive documentation for any undocumented codebase.

## Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                    UNDOCUMENTED CODEBASE                        │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ Static Analysis
                              ▼
                    ┌──────────────────┐
                    │   PROMPT 1A      │
                    │ Context Builder  │
                    └──────────────────┘
                              │
                              │ Outputs: PROJECT_CONTEXT.md
                              │ (Machine-readable, structured facts)
                              │
                    ┌─────────┴─────────┐
                    │                   │
                    ▼                   ▼
        ┌──────────────────┐  ┌──────────────────┐
        │   PROMPT 1B      │  │   PROMPT 2       │
        │Documentation Gen │  │Runtime Analysis  │
        └──────────────────┘  └──────────────────┘
                    │                   │
                    │                   │ Requires: Running app
                    │                   │ + PROJECT_CONTEXT.md
                    ▼                   ▼
        ┌──────────────────┐  ┌──────────────────┐
        │ 7 Human Guides   │  │ 6 Verified Docs  │
        │ - Getting Started│  │ - Setup Report   │
        │ - Architecture   │  │ - Runtime Logs   │
        │ - Workflows      │  │ - Performance    │
        │ - API Reference  │  │ - Integrations   │
        │ - Database       │  │ - Diagrams       │
        │ - Operations     │  │ - Findings       │
        │ - Codebase Map   │  │                  │
        └──────────────────┘  └──────────────────┘
```

## The Three-Prompt System (Now Four for Monorepos!)

### Why Split Into Multiple Prompts?

1. **Separation of Concerns**
   - Prompt 1A: Extract facts (what exists)
   - Prompt 1B: Explain and teach (how to use)
   - Prompt 2: Verify and measure (how it actually works)

2. **Reusability**
   - PROJECT_CONTEXT.md can feed other AI agents
   - Can regenerate human docs without re-analyzing code
   - Can run runtime analysis independently

3. **Different Requirements**
   - 1A: No code execution needed
   - 1B: No code execution needed
   - 2: Requires running application

4. **Incremental Value**
   - Get useful docs from 1A+1B immediately
   - Add runtime verification later when ready

---

## Prompt 1A: Context Builder

### Purpose
Create a **single, comprehensive, machine-readable** context file that captures all technical facts about the codebase.

### Characteristics
- **Format**: Structured markdown with tables
- **Audience**: LLMs and AI agents
- **Style**: Factual, concise, parseable
- **Size**: 5,000-10,000 words
- **Execution Time**: 60-90 minutes

### What It Captures
- Project identity and tech stack
- Complete directory structure
- All dependencies
- Architecture layers
- Complete data model
- All API endpoints
- Component catalog
- External integrations
- Configuration requirements
- Critical workflow traces
- Deployment context
- Testing infrastructure
- Known issues

### Output
**1 file**: `PROJECT_CONTEXT.md`

### When to Use
- Single application or service
- Traditional monolithic architecture
- Microservice (documenting one service)
- Starting documentation for first time
- Feeding context to coding assistants
- Creating RAG knowledge base
- When codebase structure changes significantly

### Example Section
```markdown
## API Endpoints

### REST API
| Method | Path | Handler | Auth | Input | Output | Purpose |
|--------|------|---------|------|-------|--------|---------|
| POST | /api/auth/login | AuthController.login | None | {email, password} | {token, user} | User login |
| GET | /api/users/:id | UserController.show | JWT | path:id | {user} | Get user by ID |
```

---

## Prompt 1A-Mono: Monorepo Context Builder ⭐ NEW

### Purpose
Create a **comprehensive context document for monorepos** that captures not just individual services, but their **relationships, dependencies, and interactions**.

### Characteristics
- **Format**: Structured markdown with dependency graphs
- **Audience**: LLMs and teams working on multi-service systems
- **Style**: System-level and relationship-focused
- **Size**: 10,000-20,000 words
- **Execution Time**: 90-120 minutes

### What It Captures (Beyond Prompt 1A)
- **All apps and services** in the monorepo
- **Service-to-service dependencies** and communication
- **Shared packages** and their consumers
- **Inter-service data flow** and event patterns
- **Deployment dependencies** and order
- **Monorepo tooling** (Nx, Turborepo, Lerna, etc.)
- **Cross-cutting concerns** (auth, logging, tracing)
- **Build graph** and dependency chains
- **Shared infrastructure** and configuration

### Output
**1 file**: `MONOREPO_CONTEXT.md`

### When to Use
- **Multiple apps/services** in one repository
- **Microservices architecture** in monorepo
- **Shared component libraries** across apps
- Services that **call each other's APIs**
- Need to understand **deployment order**
- Planning **cross-service refactoring**
- Need **system-level documentation**

### Example Sections Unique to Monorepo

#### Service Inventory
```markdown
### Service 1: auth-service
**Type**: Backend Service
**Technology**: Node.js + Express
**Purpose**: User authentication

**Dependencies**:
- Internal: @monorepo/types, @monorepo/utils
- Services: notification-service (calls via queue)
- External: PostgreSQL, Redis

**Exposed APIs**: REST at http://auth-service:3000
**Events Published**: user.registered, user.login
```

#### Service Dependency Graph
```mermaid
graph TB
    WA[web-app] --> AS[auth-service]
    WA --> OS[order-service]
    OS --> PS[payment-service]
    OS --> NS[notification-service]
```

#### Deployment Order
```markdown
1. Shared packages (@monorepo/types, @monorepo/utils)
2. Backend services (auth → order → payment)
3. Frontend apps (web-app, admin-dashboard)
```

### Differences from Prompt 1A

| Aspect | Prompt 1A | Prompt 1A-Mono |
|--------|-----------|----------------|
| Scope | Single service | Multiple services |
| Focus | Internal architecture | Inter-service relationships |
| Dependencies | External only | Internal + external |
| Deployment | Single unit | Coordinated deployment |
| Communication | N/A | REST/events/queues mapped |
| Size | 5-10k words | 10-20k words |
| Time | 60-90 min | 90-120 min |

### When to Use Which

```
Is your repo a monorepo?
├─ NO → Use Prompt 1A
└─ YES → How many services?
    ├─ 2-10 → Use Prompt 1A-Mono (unified)
    ├─ 10-30 → Use both (1A-Mono + 1A on critical services)
    └─ 30+ → Use Prompt 1A per service + optional 1A-Mono
```

See [Monorepo Strategy Guide](monorepo_strategy_guide.md) for detailed decision matrix.

---

## Prompt 1B: Documentation Generator

### Purpose
Transform PROJECT_CONTEXT.md into **narrative, human-friendly documentation** organized by user needs and journeys.

### Characteristics
- **Format**: Narrative prose with examples
- **Audience**: Humans (developers, PMs, DevOps)
- **Style**: Educational, friendly, practical
- **Size**: 20,000-35,000 words total (across 7 docs)
- **Execution Time**: 90-120 minutes

### What It Creates
1. **Getting Started** - Onboarding new developers
2. **Architecture Guide** - System design and patterns
3. **Common Workflows** - Task-oriented how-tos
4. **API Reference** - Complete API documentation
5. **Database Guide** - Data layer documentation
6. **Operations Guide** - Deployment and DevOps
7. **Codebase Map** - Navigation reference

### Output
**7 files** in `/guides/` directory

### When to Use
- After running Prompt 1A
- When you need human-readable documentation
- For developer onboarding
- For stakeholder communication
- When PROJECT_CONTEXT.md is updated

### Key Difference from 1A
| Aspect | Prompt 1A | Prompt 1B |
|--------|-----------|-----------|
| Format | Tables, lists | Narrative prose |
| Examples | Minimal | Extensive |
| Explanation | None | Detailed |
| Organization | By code structure | By user journey |
| Diagrams | Listed | Embedded and explained |

### Example Transformation

**Prompt 1A Output (Context)**:
```markdown
Component: AuthService
Location: src/services/AuthService.js
Methods: login(email, password) -> {token, user}
```

**Prompt 1B Output (Guide)**:
```markdown
## Understanding Authentication

When a user logs in, our AuthService handles the entire process:

1. **Receive Credentials**: The API receives email and password
2. **Find User**: We look up the user in our database
3. **Verify Password**: Using bcrypt, we check if the password matches
4. **Generate Token**: Create a JWT token that expires in 24 hours
5. **Return**: Send back both the token and user info

**Example**:
```javascript
const authService = new AuthService();
const result = await authService.login('user@example.com', 'password123');
console.log(result);
// {
//   token: 'eyJhbGciOiJIUzI1NiIs...',
//   user: { id: 1, email: 'user@example.com', name: 'John Doe' }
// }
```
```

---

## Prompt 2: Runtime Analysis

### Purpose
**Verify and expand** understanding through actual code execution, log analysis, and performance testing.

### Characteristics
- **Format**: Verified facts + performance data
- **Audience**: Technical staff needing accuracy
- **Style**: Evidence-based, measured
- **Size**: 15,000-25,000 words total
- **Execution Time**: 120-180 minutes

### Prerequisites
- PROJECT_CONTEXT.md (from Prompt 1A)
- Access to codebase with execution permissions
- Ability to run the application

### What It Verifies
- Actual startup sequence
- Real configuration requirements
- Measured performance metrics
- Actual database queries
- Real external API calls
- True integration behavior
- Observed error handling
- Measured resource usage

### What It Creates
1. **Setup Verification** - What actually works
2. **Runtime Behavior** - How it really starts
3. **Request Flow Analysis** - Actual performance
4. **Integration Deep-Dive** - Real API behavior
5. **Technical Diagrams** - Visual architecture
6. **Findings Summary** - Corrections & recommendations

### Output
**6 files** + diagram sources in `/runtime-analysis/`

### When to Use
- After running Prompts 1A and 1B
- When you can actually run the application
- For performance baseline establishment
- For production readiness assessment
- Quarterly for regression detection

### What Gets Corrected
Common differences between static analysis and runtime:
- ✗ Static: "Uses PostgreSQL"
  ✓ Runtime: "Uses PostgreSQL 14.5 with specific connection pooling settings"
  
- ✗ Static: "Endpoint responds with user data"
  ✓ Runtime: "Endpoint responds in 120-250ms with cached data, 400-600ms without cache"
  
- ✗ Static: "Integrates with Stripe"
  ✓ Runtime: "Stripe calls timeout after 30s, retry 3x with exponential backoff, fallback to queue"

---

## Complete Workflow

### Phase 1: Initial Static Analysis (Choose Your Path)

#### For Single Projects
**Time**: 2-3 hours  
**Requires**: Access to codebase (read-only)

1. Run **Prompt 1A** on the codebase
2. Review `PROJECT_CONTEXT.md` for completeness
3. Mark any obvious gaps or questions

#### For Monorepos ⭐
**Time**: 2-4 hours  
**Requires**: Access to entire monorepo

**Option A: Unified Approach** (Small-medium monorepos)
1. Run **Prompt 1A-Mono** on entire monorepo
2. Review `MONOREPO_CONTEXT.md`
3. Verify service relationships are captured

**Option B: Hybrid Approach** (Large monorepos)
1. Run **Prompt 1A-Mono** for system overview
2. Run **Prompt 1A** on 3-5 critical services
3. Review both system and service contexts

### Phase 2: Human Documentation
**Time**: 2-3 hours  
**Requires**: PROJECT_CONTEXT.md

1. Run **Prompt 1B** with PROJECT_CONTEXT.md as input
2. Review all 7 generated guides
3. Make minor edits for accuracy
4. Publish to team

**At this point, you have usable documentation!**

### Phase 3: Runtime Verification (Optional but Recommended)
**Time**: 3-4 hours  
**Requires**: Running application + PROJECT_CONTEXT.md

1. Set up application locally or in test environment
2. Run **Prompt 2** with code execution enabled
3. Review verification results
4. Update Prompt 1B docs with corrections
5. Update PROJECT_CONTEXT.md with verified facts

**Now you have complete, verified documentation!**

---

## When to Regenerate

### Regenerate PROJECT_CONTEXT.md (Prompt 1A) when:
- Major architectural changes
- New modules or services added
- Database schema significantly changed
- API surface area changed substantially
- Framework or major dependency upgraded
- **Frequency**: Quarterly or after major releases

### Regenerate Guides (Prompt 1B) when:
- PROJECT_CONTEXT.md is regenerated
- Significant new features added
- User feedback indicates confusion
- Onboarding process changes
- **Frequency**: After 1A regeneration or as needed

### Rerun Runtime Analysis (Prompt 2) when:
- Performance issues reported
- New integrations added
- Infrastructure changes
- Major version updates
- **Frequency**: Quarterly for health checks

---

## Folder Structure Recap

```
project-documentation/
├── README.md                          # Navigation hub
│
├── context/                           # From Prompt 1A
│   └── PROJECT_CONTEXT.md            # Machine-readable facts
│
├── guides/                            # From Prompt 1B
│   ├── 01-getting-started.md
│   ├── 02-architecture-guide.md
│   ├── 03-common-workflows.md
│   ├── 04-api-reference.md
│   ├── 05-database-guide.md
│   ├── 06-operations-guide.md
│   └── 07-codebase-map.md
│
└── runtime-analysis/                  # From Prompt 2
    ├── 08-setup-verification.md
    ├── 09-runtime-behavior.md
    ├── 10-request-flow-analysis.md
    ├── 11-integration-deep-dive.md
    ├── 12-technical-diagrams.md
    ├── 13-findings-summary.md
    └── diagrams/
        ├── *.mermaid                  # Diagram sources
        └── *.png                      # Rendered diagrams (optional)
```

---

## Use Cases

### Use Case 1: New Project Documentation
**Scenario**: You inherit a 2-year-old project with no docs

**Steps**:
1. Run Prompt 1A → Get PROJECT_CONTEXT.md
2. Run Prompt 1B → Get 7 human guides
3. Review and publish (Day 1 complete!)
4. When ready, run Prompt 2 → Get verified docs

**Timeline**: Usable docs in 4-6 hours

### Use Case 2: Feeding AI Coding Assistant
**Scenario**: You want Claude/Copilot to understand your codebase

**Steps**:
1. Run Prompt 1A → Get PROJECT_CONTEXT.md
2. Feed PROJECT_CONTEXT.md to your AI assistant
3. AI now understands architecture, patterns, conventions

**Benefit**: Better, more contextual code suggestions

### Use Case 3: Onboarding New Developers
**Scenario**: New developer starting Monday

**Steps**:
1. Share `01-getting-started.md` before they start
2. Have them follow it on Day 1
3. Reference other guides as they work
4. Use `07-codebase-map.md` for navigation

**Timeline**: Productive within 1 day instead of 1 week

### Use Case 4: Pre-Production Audit
**Scenario**: Preparing for launch, need to verify everything

**Steps**:
1. Run Prompt 1A + 1B if not done
2. Run Prompt 2 in staging environment
3. Review `13-findings-summary.md` for issues
4. Fix critical issues before production
5. Use `12-technical-diagrams.md` for architecture review

**Benefit**: Catch issues before production

### Use Case 5: Technical Debt Assessment
**Scenario**: Need to plan refactoring work

**Steps**:
1. Run all three prompts
2. Review known issues in PROJECT_CONTEXT.md
3. Review findings in `13-findings-summary.md`
4. Prioritize technical debt

**Benefit**: Data-driven technical debt backlog

---

### Use Case 6: Monorepo System Documentation ⭐
**Scenario**: Multiple services in monorepo, need to understand how they work together

**Steps**:
1. Run Prompt 1A-Mono on monorepo (2 hours)
2. Get MONOREPO_CONTEXT.md with:
   - All services cataloged
   - Dependencies mapped
   - Communication patterns documented
3. Run Prompt 1B for system guides (2 hours)
4. Share with entire org

**Timeline**: System documentation in 4-5 hours  
**Benefit**: Everyone understands the system architecture

---

### Use Case 7: New Service in Monorepo ⭐
**Scenario**: Adding notification-service to existing monorepo

**Steps**:
1. Read MONOREPO_CONTEXT.md to understand:
   - Existing service patterns
   - Shared packages available
   - Communication protocols
   - Deployment procedures
2. Create new service following patterns
3. Re-run Prompt 1A-Mono (2 hours)
4. Update documentation

**Timeline**: Documentation updated in 2 hours  
**Benefit**: New service documented and integrated properly

---

### Use Case 8: Cross-Service Refactoring ⭐
**Scenario**: Need to change how auth works across all services

**Steps**:
1. Review MONOREPO_CONTEXT.md for impact
   - Find all services using auth
   - Check shared auth packages
2. Run Prompt 1C on affected services
3. Run Prompt 1D for coordinated refactoring plan
4. Plan deployment order
5. Execute changes

**Timeline**: Planning takes 1 day  
**Benefit**: Coordinated refactoring with clear deployment strategy

---

## Best Practices

### DO ✅
- Run Prompt 1A first, always
- Review PROJECT_CONTEXT.md for accuracy
- Customize Prompt 1B output for your team's style
- Run Prompt 2 when you can actually execute code
- Version control all documentation
- Update docs when architecture changes
- Link between documents frequently

### DON'T ❌
- Skip Prompt 1A and go straight to 1B
- Copy-paste tables from 1A into human docs
- Run Prompt 2 without 1A context
- Let docs get stale (regenerate quarterly)
- Over-customize prompts initially
- Ignore findings from runtime analysis

---

## Maintenance Schedule

### Weekly
- Fix typos and minor errors as discovered
- Update examples if API changes

### Monthly  
- Review developer feedback
- Update troubleshooting sections
- Add new common workflows

### Quarterly
- Regenerate PROJECT_CONTEXT.md (Prompt 1A)
- Regenerate guides if context changed (Prompt 1B)
- Rerun runtime analysis (Prompt 2)
- Review all findings and update code

### After Major Changes
- Regenerate affected sections
- Update cross-references
- Verify examples still work

---

## Measuring Success

### Documentation Quality Metrics

**Coverage**:
- [ ] All API endpoints documented
- [ ] All database tables documented
- [ ] All external integrations documented
- [ ] All environment variables documented
- [ ] Setup guide tested by new developer

**Usability**:
- [ ] New developer can set up in <1 hour
- [ ] API consumers can integrate in <1 day
- [ ] Team references docs regularly
- [ ] Docs linked in pull requests
- [ ] Troubleshooting guide reduces support questions

**Accuracy**:
- [ ] Runtime verification completed (Prompt 2)
- [ ] No major discrepancies between docs and code
- [ ] Performance metrics documented
- [ ] Error scenarios documented

**Maintenance**:
- [ ] Docs updated within 1 week of changes
- [ ] Quarterly regeneration scheduled
- [ ] Team owns documentation
- [ ] Docs in version control

---

## Troubleshooting

### Problem: Prompt 1A takes too long
**Solution**: Break into smaller chunks, analyze major modules first

### Problem: PROJECT_CONTEXT.md is too large
**Solution**: Split into multiple context files by domain (auth, orders, payments)

### Problem: Prompt 1B docs don't match team style
**Solution**: Edit the prompt to specify your team's writing style and conventions

### Problem: Can't run Prompt 2 (no access to running app)
**Solution**: 1A + 1B still provide 80% value. Run Prompt 2 later when possible.

### Problem: Docs get out of sync with code
**Solution**: 
- Add docs update to definition of done
- Set quarterly regeneration calendar reminder
- Link docs in PR templates

---

## Advanced Techniques

### Technique 1: Multi-Repository Documentation
For microservices:
1. Run Prompt 1A on each service
2. Create one PROJECT_CONTEXT.md per service
3. Run Prompt 1B to create service-specific guides
4. Create one overview document linking all services

### Technique 2: Progressive Documentation
For large codebases:
1. Run Prompt 1A on core modules first
2. Generate initial docs with Prompt 1B
3. Incrementally add secondary modules
4. Regenerate as coverage grows

### Technique 3: Specialized Documentation
Create custom prompts for:
- Security audit documentation
- Performance optimization guide
- Migration guide from old to new
- API versioning guide

### Technique 4: Continuous Documentation
In CI/CD pipeline:
1. On major merge, trigger Prompt 1A
2. Generate updated PROJECT_CONTEXT.md
3. Commit to docs repo
4. Trigger Prompt 1B regeneration
5. Deploy updated docs site

---

## ROI Calculation

### Time Investment
- Initial setup: 6-8 hours (Prompts 1A + 1B + review)
- Runtime verification: 3-4 hours (Prompt 2)
- Quarterly maintenance: 2-3 hours
- **Total Year 1**: ~25-30 hours

### Time Saved
- New developer onboarding: 3-4 days → 1 day = **3 days saved per dev**
- Answering repeated questions: 2 hours/week → 0.5 hours/week = **1.5 hours saved per week**
- Debugging without context: 4 hours → 1 hour per issue = **3 hours saved per issue**
- Production issues: 50% faster resolution = **hours saved in incidents**

**Payback**: After 2-3 new developers or 1 major incident

---

## Conclusion

This three-prompt system provides:

1. **Immediate Value**: Usable docs in 4-6 hours (Prompts 1A + 1B)
2. **Verified Accuracy**: Runtime validation when ready (Prompt 2)
3. **Multiple Uses**: Context for AI, guides for humans, metrics for analysis
4. **Maintainable**: Can regenerate as code evolves
5. **Scalable**: Works for small projects to large systems

**Start with Prompt 1A today, and you'll have better documentation than 90% of projects by tomorrow.**
