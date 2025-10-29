# Task 03: Service/App Inventory

## Objective
Create detailed profiles for EACH application, service, and shared package in the monorepo.

## Prerequisites
- [ ] Read `shared_instructions.md` completely
- [ ] Task 02 complete (repository structure map)

## Scope
This is the **MOST DETAILED** task. Profile every app, service, and package with their dependencies, APIs, and configurations. This task's output feeds into Tasks 04, 05, 07, 08, and 09.

## Time Estimate
30-90 minutes (depends on number of packages)
- Small monorepo (5-10 packages): 30 min
- Medium monorepo (10-30 packages): 60 min
- Large monorepo (30+ packages): 90+ min

---

## Instructions

### Strategy for Large Monorepos
If 30+ packages exist:
1. Profile the 10-15 most important packages in detail
2. Summarize less critical packages in tables
3. Note that analysis is a representative sample

### For EACH Package, Document:

#### Basic Information
```bash
cd [package-directory]
cat package.json | grep -E "name|version|description"  # JS/TS
cat pyproject.toml | grep -E "name|version|description"  # Python
cat pom.xml | grep -E "<artifactId>|<version>"  # Java
```

#### Entry Points
```bash
# JavaScript/TypeScript
cat package.json | grep -E "main|module|exports|bin"

# Python
cat setup.py | grep entry_points
cat pyproject.toml | grep -A 5 "scripts"

# Check for server files
ls src/server.* src/main.* src/index.* App.* 2>/dev/null
```

#### Dependencies
```bash
# Internal dependencies (same monorepo)
cat package.json | grep "@monorepo\|@workspace"

# External dependencies
cat package.json | jq '.dependencies' 2>/dev/null
cat requirements.txt 2>/dev/null
cat pom.xml | grep -A 100 "<dependencies>"
```

#### Configuration Files
```bash
# Look for config files
ls .env* *.config.* tsconfig.json next.config.js vite.config.ts 2>/dev/null
```

#### Build Output
```bash
# Check package.json scripts
cat package.json | jq '.scripts'

# Check for build directories
ls -d dist/ build/ .next/ out/ target/ 2>/dev/null
```

---

## Output Format

Create file: `task_03_service_app_inventory_OUTPUT.md`

````markdown
# MONOREPO CONTEXT - Task 03 Output

## Applications Inventory

### App 1: [App Name]
**Type**: Application (Frontend/Mobile/Desktop)  
**Location**: `[path]`  
**Technology**: [Framework] + [Language]  
**Purpose**: [One-line description]

**Entry Points**:
- Main: `[path to main file]`
- Routes: `[path to routes directory]`
- API Routes: `[path if applicable]`

**Dependencies**:
- **Internal Packages**:
  - `@monorepo/[package1]` - [Purpose]
  - `@monorepo/[package2]` - [Purpose]
- **Internal Services** (called by this app):
  - `[service-name]` (REST/GraphQL) - [Purpose]
- **External Dependencies** (key ones):
  - [library]@[version]
  - [framework]@[version]

**Exposed APIs/Interfaces**:
- [If app exposes APIs, document here]
- [Or] None (frontend app)

**Configuration**:
- Environment files: `.env.local`, `.env.production`
- Config files: `[list key config files]`

**Build Output**: `[directory]` ([static/SSR/hybrid])

**Deployment**: [Platform - Vercel/Netlify/K8s/etc.]

**Port (local dev)**: [port number]

---

[Repeat for all apps]

---

## Services Inventory

### Service 1: [Service Name]
**Type**: Backend Service (Microservice/API/Worker)  
**Location**: `[path]`  
**Technology**: [Framework] + [Language] + [Version]  
**Purpose**: [One-line description]

**Entry Points**:
- Main: `[path to main file]`
- Routes/Controllers: `[path]`

**Dependencies**:
- **Internal Packages**:
  - `@monorepo/[package]` - [Purpose]
- **Internal Services** (calls these services):
  - `[service-name]` (REST/gRPC/Queue) - [Purpose]
- **External Services**:
  - [Database] - [Purpose]
  - [Redis/RabbitMQ/etc.] - [Purpose]
  - [Third-party API] - [Purpose]
- **External Dependencies** (key ones):
  - [library]@[version]

**Exposed APIs**:
- Protocol: REST/gRPC/GraphQL
- Base URL: `http://[service-name]:[port]`
- Key Endpoints:
  - [METHOD] [PATH] - [Purpose]
  - [METHOD] [PATH] - [Purpose]

**Publishes Events** (if event-driven):
- `[event.name]` → [Event Bus/Queue]
- `[event.name]` → [Event Bus/Queue]

**Subscribes to Events**:
- `[event.name]` from [service-name]
- [Or] None

**Configuration**:
- Environment: `.env`, `.env.production`
- Config files: `[list]`

**Database**:
- Type: [PostgreSQL/MySQL/MongoDB/None]
- Database name: `[db_name]`
- Schema/Tables: `[list main tables]`
- Migrations: `[path to migrations]`

**Build Output**: Docker image `[image-name]:[tag]`

**Deployment**: [Kubernetes/ECS/Docker Compose]

**Health Check**: [GET /health or similar]

**Metrics**: [Prometheus /metrics or similar]

**Port**: [port number]

---

[Repeat for all services]

---

## Shared Libraries Inventory

### Package 1: @monorepo/[package-name]
**Type**: Shared Library ([React Components/Utils/Types/Config])  
**Location**: `[path]`  
**Technology**: [Language] + [Framework if applicable]  
**Purpose**: [One-line description]

**Exports**:
- [List main exports - components, functions, types]
- [If many, summarize categories]

**Used By**:
- `[app/service name]` - [Usage context]
- `[app/service name]` - [Usage context]

**Dependencies**:
- **Peer Dependencies**: [if applicable]
- **Dependencies**:
  - [library]@[version]

**Build Output**: [ESM/CJS/UMD] bundles

**Documentation**: [Storybook URL / README / None]

---

[Repeat for all shared packages]

---

## Summary Statistics

**Total Profiled**:
- Applications: [count]
- Services: [count]
- Shared Libraries: [count]

**Technology Breakdown**:
- TypeScript/JavaScript: [count] packages
- Python: [count] packages
- Go: [count] packages
- [Other languages]: [count] packages

**Most Depended-On Packages** (internal):
1. `@monorepo/[package]` - Used by [X] packages
2. `@monorepo/[package]` - Used by [Y] packages
3. `@monorepo/[package]` - Used by [Z] packages

---

## Notes

[Any observations about the package ecosystem]
- Patterns in naming or organization
- Gaps or missing packages
- Deprecated or unused packages
- Inconsistencies
````

---

## Quality Checklist

- [ ] Every app/service/package has a profile section
- [ ] All internal dependencies are noted (with @monorepo/ or similar)
- [ ] External service dependencies documented (DBs, APIs, caches)
- [ ] Entry points are actual file paths
- [ ] Technology versions included where available
- [ ] Purpose descriptions are clear and specific
- [ ] Build outputs and deployment targets noted
- [ ] Configuration files listed
- [ ] No placeholder text remains

---

## Common Issues & Solutions

**Issue**: Too many packages to profile in detail
**Solution**: Profile top 15 in detail, create summary table for rest

**Issue**: Can't determine what service calls what
**Solution**: Note as "Requires runtime analysis" for Task 04

**Issue**: Missing dependency information
**Solution**: Document what's visible, note gaps for verification

**Issue**: Deprecated or unused packages present
**Solution**: Still document them, note status in Notes section

---

**Next Tasks**: This output feeds into:
- Task 04 (Dependency Graph)
- Task 05 (Data Architecture)
- Task 07 (Technology Stack)
- Task 08 (Cross-Cutting Concerns)
- Task 09 (Deployment Strategy)
