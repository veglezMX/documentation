# Task 02: Repository Structure Mapping

## Objective
Create a comprehensive directory tree with annotations showing what each major directory contains and how the monorepo is organized.

## Prerequisites
- [ ] Read `shared_instructions.md` completely
- [ ] Task 01 complete (recommended for context)

## Scope
This task maps the **physical directory structure** of the monorepo. It does NOT profile individual packages (that's Task 03). Focus on the high-level organization and categorization.

## Time Estimate
20-30 minutes

---

## Instructions

### Step 1: Generate Directory Tree (10 minutes)

**Option A: Using tree command (if available)**
```bash
# Install tree if needed
# Linux: sudo apt-get install tree
# Mac: brew install tree

# Generate tree (adjust depth as needed)
tree -L 3 -d                    # Directories only, 3 levels deep
tree -L 2 -d -I 'node_modules|.git|dist|build'  # Exclude common dirs
```

**Option B: Using find command**
```bash
# Generate directory listing
find . -maxdepth 3 -type d -not -path '*/node_modules/*' -not -path '*/.git/*' | sort

# More readable format
ls -R | grep ":$" | sed -e 's/:$//' -e 's/[^-][^\/]*\//--/g' -e 's/^/  /'
```

**Option C: Manual exploration**
```bash
ls -la                          # Root level
ls -d */                        # Top-level directories
ls -d apps/*/                   # Apps subdirectories
ls -d services/*/               # Services subdirectories
ls -d packages/*/               # Packages subdirectories
```

---

### Step 2: Annotate Each Directory (10 minutes)

For each major directory, determine:
1. **What it contains** (apps, services, packages, tools, etc.)
2. **Technology used** (check for package.json, pyproject.toml, pom.xml, etc.)
3. **Purpose** (what is this directory for?)

```bash
# Quick check for directory contents
ls apps/web-app/                # See structure
cat apps/web-app/package.json | grep "name\|description"  # Get name and desc

# Check technology
cat apps/web-app/package.json | grep "next\|react\|vue\|angular"  # Frontend framework
cat services/auth/package.json | grep "express\|fastapi\|spring"  # Backend framework
```

**For each directory, note**:
- Directory path
- Type (App/Service/Package/Tool/Infrastructure/Docs)
- Technology (Next.js, Express, React, Python, etc.)
- Brief purpose (1 line)

---

### Step 3: Categorize Packages (5 minutes)

Group directories by their role:
- **Applications** - User-facing apps (web, mobile, desktop)
- **Services** - Backend services/microservices
- **Shared Libraries** - Reusable packages
- **Tools** - Development tooling, scripts, generators
- **Infrastructure** - IaC, Docker, Kubernetes configs
- **Documentation** - Docs, guides, examples

Create a summary table with counts per category.

---

### Step 4: Identify Common Patterns (5 minutes)

Look for organizational patterns:
- **Workspace-based**: Uses workspaces feature of package manager
- **Directory conventions**: Standard naming (apps/, services/, packages/)
- **Language separation**: Directories by language (go/, python/, node/)
- **Feature-based**: Directories by business domain (auth/, orders/, payments/)
- **Custom structure**: Non-standard organization

---

## Output Format

Create file: `task_02_repository_structure_OUTPUT.md`

````markdown
# MONOREPO CONTEXT - Task 02 Output

## Repository Structure

### Complete Directory Tree

```tree
[repository-root]/
  ├── apps/                           # User-facing applications
  │   ├── web-app/                   # [Next.js 14] Customer web portal
  │   ├── admin-dashboard/           # [React 18 + Vite] Internal admin tool
  │   ├── mobile-app/                # [React Native] Mobile application
  │   └── marketing-site/            # [Astro 3] Marketing website
  │
  ├── services/                       # Backend microservices
  │   ├── auth-service/              # [Node.js/Express] Authentication service
  │   ├── order-service/             # [Python/FastAPI] Order management
  │   ├── payment-service/           # [Node.js/Express] Payment processing
  │   ├── notification-service/      # [Python/Celery] Notification delivery
  │   └── analytics-service/         # [Go] Analytics data processing
  │
  ├── packages/                       # Shared libraries
  │   ├── ui-components/             # [React + TypeScript] Shared UI library
  │   ├── api-client/                # [TypeScript] Type-safe API client
  │   ├── types/                     # [TypeScript] Shared type definitions
  │   ├── utils/                     # [TypeScript] Common utilities
  │   ├── config/                    # [JavaScript] Shared configuration
  │   └── design-system/             # [React/Storybook] Design system
  │
  ├── infrastructure/                 # Infrastructure as Code
  │   ├── terraform/                 # Terraform configurations
  │   │   ├── modules/              # Reusable Terraform modules
  │   │   └── environments/         # Environment-specific configs
  │   ├── kubernetes/                # Kubernetes manifests
  │   │   ├── base/                 # Base configurations
  │   │   └── overlays/             # Environment overlays (kustomize)
  │   └── docker/                    # Shared Dockerfiles
  │
  ├── tools/                          # Development tools
  │   ├── scripts/                   # Build/deployment scripts
  │   ├── generators/                # Code generators (Nx/Plop)
  │   └── cli/                       # Internal CLI tools
  │
  ├── docs/                           # Documentation
  │   ├── architecture/              # Architecture docs
  │   ├── guides/                    # Development guides
  │   └── api/                       # API documentation
  │
  ├── tests/                          # Shared tests
  │   └── e2e/                       # End-to-end tests
  │
  └── [Root Config Files]            # Workspace configuration
      ├── package.json               # Root package.json
      ├── nx.json / turbo.json       # Build system config
      ├── tsconfig.json              # TypeScript config
      └── docker-compose.yml         # Local development setup
```

---

## Package Categorization

| Category | Count | Location | Purpose |
|----------|-------|----------|---------|
| Applications | 4 | `apps/` | User-facing applications |
| Services | 5 | `services/` | Backend microservices |
| Shared Libraries | 6 | `packages/` | Reusable code packages |
| Tools | 3 | `tools/` | Development tooling |
| Infrastructure | 3 | `infrastructure/` | IaC and deployment configs |
| Documentation | 1 | `docs/` | Project documentation |

**Total Directories Analyzed**: [Total count]

---

## Directory Details

### Applications (`apps/`)

| Directory | Technology | Purpose | Entry Point |
|-----------|------------|---------|-------------|
| web-app | Next.js 14 + TypeScript | Customer web portal | src/pages/_app.tsx |
| admin-dashboard | React 18 + Vite | Admin tool | src/main.tsx |
| mobile-app | React Native | Mobile app | App.tsx |
| marketing-site | Astro 3 | Marketing website | src/pages/index.astro |

### Services (`services/`)

| Directory | Technology | Purpose | Entry Point |
|-----------|------------|---------|-------------|
| auth-service | Node.js 18 + Express + TS | Authentication | src/server.ts |
| order-service | Python 3.11 + FastAPI | Order management | main.py |
| payment-service | Node.js 18 + Express + TS | Payment processing | src/server.ts |
| notification-service | Python 3.11 + Celery | Notifications | worker.py |
| analytics-service | Go 1.21 | Analytics | main.go |

### Shared Libraries (`packages/`)

| Directory | Technology | Purpose | Main Export |
|-----------|------------|---------|-------------|
| ui-components | React + TypeScript | UI component library | src/index.ts |
| api-client | TypeScript + Axios | API client | src/index.ts |
| types | TypeScript | Type definitions | src/index.ts |
| utils | TypeScript | Utility functions | src/index.ts |
| config | JavaScript | Shared config | index.js |
| design-system | React + Storybook | Design system | src/index.ts |

### Infrastructure (`infrastructure/`)

| Directory | Technology | Purpose |
|-----------|------------|---------|
| terraform/ | Terraform HCL | Infrastructure as Code |
| kubernetes/ | Kubernetes YAML | K8s configurations |
| docker/ | Dockerfile | Container definitions |

### Tools (`tools/`)

| Directory | Technology | Purpose |
|-----------|------------|---------|
| scripts/ | Bash/Node.js | Build/deployment scripts |
| generators/ | Nx/Plop | Code generators |
| cli/ | Node.js/TypeScript | Internal CLI tools |

---

## Organizational Patterns

**Primary Pattern**: Directory-by-type (apps, services, packages)

**Characteristics**:
- ✓ Clear separation of concerns
- ✓ Apps and services in separate top-level directories
- ✓ Shared code in `packages/` directory
- ✓ Infrastructure separate from application code
- ✓ Standard naming conventions

**Workspace Configuration**:
- [ ] Uses npm/yarn/pnpm workspaces
- [ ] Workspace roots: apps/*, services/*, packages/*
- [ ] Defined in: [package.json / pnpm-workspace.yaml / etc.]

---

## Technology Distribution

**By Directory Type**:
- **Apps**: Primarily TypeScript + Modern frameworks (Next.js, React, Astro)
- **Services**: Mixed (Node.js/TypeScript, Python, Go)
- **Packages**: All TypeScript for type safety
- **Infrastructure**: HCL (Terraform), YAML (K8s), Dockerfile

**Languages Present**:
1. TypeScript/JavaScript - Primary (apps + most services + all packages)
2. Python - Secondary (2 services)
3. Go - Minor (1 service)
4. HCL - Infrastructure
5. YAML - Configuration

---

## Notable Observations

[Document any interesting patterns, anomalies, or organizational decisions]

**Examples**:
- Services use multiple languages (polyglot architecture)
- All frontend code uses TypeScript for consistency
- Infrastructure is colocated with application code
- E2E tests are in separate root directory (not per-app)
- [Add actual observations here]

---

## Missing or Non-Standard Directories

[Note any expected directories that are missing or have non-standard names]

**Examples**:
- No `libs/` directory (uses `packages/` instead)
- No root `Dockerfile` (individual services have own Dockerfiles)
- No `scripts/` at root level (in `tools/scripts/` instead)
````

---

## Quality Checklist

Before marking this task complete:

- [ ] Directory tree is accurate and up-to-date
- [ ] All major directories are annotated with technology and purpose
- [ ] Package categorization table is complete
- [ ] Directory details tables are filled with real data
- [ ] Technology stack per directory is noted
- [ ] Organizational pattern is identified
- [ ] Notable observations are documented
- [ ] All paths are actual paths from the repository
- [ ] No placeholder text or [brackets] in output

---

## Common Issues & Solutions

**Issue**: Tree is too large (1000+ directories)
**Solution**: 
- Limit depth: `tree -L 2 -d`
- Show only major directories
- Note in output that full tree was truncated

**Issue**: Inconsistent directory naming
**Solution**: 
- Document the actual naming used
- Note inconsistencies in observations
- Don't impose a standard, document what exists

**Issue**: Nested monorepos (monorepo within monorepo)
**Solution**: 
- Note the nesting structure
- Document each level separately
- Explain the relationship

**Issue**: Mixed organization (some by type, some by feature)
**Solution**: 
- Document the mixed pattern
- Explain rationale if evident
- Note this in organizational patterns section

---

## Tips for Large Monorepos

For monorepos with 50+ packages:
1. **Focus on top-level structure** - Don't document every subfolder
2. **Sample representative packages** - Detail a few from each category
3. **Use summary tables** - Lists are more maintainable than trees
4. **Note patterns** - Document conventions rather than listing everything

---

**Next Step**: Proceed to Task 03 (Service/App Inventory)

**Note**: The structure map created in this task will be referenced by:
- Task 03 (knows where to find packages)
- Task 06 (infrastructure locations)
- Task 10 (operational procedures)
