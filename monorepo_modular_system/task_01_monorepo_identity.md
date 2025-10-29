# Task 01: Monorepo Identity & Type Detection

## Objective
Identify the monorepo tool, structure type, package manager, and high-level statistics about the repository.

## Prerequisites
- [ ] Read `shared_instructions.md` completely
- [ ] Have access to the monorepo codebase

## Scope
This task identifies **what kind of monorepo** this is, **what tools manage it**, and **how many packages** it contains. It does NOT analyze individual packages (that's Task 03).

## Time Estimate
20 minutes

---

## Instructions

### Step 1: Detect Monorepo Tool (5 minutes)

Check for monorepo management tool configuration files:

```bash
# Check for common monorepo tool configs
ls -la | grep -E "lerna.json|nx.json|pnpm-workspace.yaml|turbo.json|rush.json"

# Check package.json for workspace configuration
cat package.json | grep -E "workspaces"

# Check for Yarn workspaces
cat package.json | grep -A 10 "workspaces"

# Check for pnpm workspaces
cat pnpm-workspace.yaml 2>/dev/null

# Check for Nx
cat nx.json 2>/dev/null

# Check for Turborepo
cat turbo.json 2>/dev/null

# Check for Lerna
cat lerna.json 2>/dev/null

# Check for Rush
cat rush.json 2>/dev/null
```

**Document findings**:
- If config file exists: Note the tool name and version
- If multiple tools: Note which appears to be primary
- If no tool: Mark as "Manual workspace management"

---

### Step 2: Identify Package Manager (3 minutes)

```bash
# Check lock files
ls -la | grep -E "package-lock.json|yarn.lock|pnpm-lock.yaml"

# Check for pip (Python)
find . -name "requirements.txt" -o -name "Pipfile" -o -name "poetry.lock" | head -5

# Check for Maven (Java)
find . -name "pom.xml" | head -5

# Check for Gradle (Java/Kotlin)
find . -name "build.gradle" -o -name "build.gradle.kts" | head -5

# Check for Cargo (Rust)
find . -name "Cargo.toml" | head -5

# Check for Go modules
find . -name "go.mod" | head -5

# Check for Composer (PHP)
find . -name "composer.json" | head -5

# Check for Bundler (Ruby)
find . -name "Gemfile" | head -5
```

**Document**: Primary language(s) and package manager(s)

---

### Step 3: Count Packages (5 minutes)

```bash
# For JavaScript/TypeScript monorepos
find . -name "package.json" -not -path "*/node_modules/*" | wc -l

# For Python monorepos
find . -name "pyproject.toml" -o -name "setup.py" | wc -l

# For Java monorepos
find . -name "pom.xml" -not -path "*/target/*" | wc -l

# For Go monorepos
find . -name "go.mod" | wc -l
```

**Count and categorize** (estimate from directory names):
- Applications (user-facing)
- Services (backend/APIs)
- Shared libraries/packages
- Tools/utilities

```bash
# Common patterns
ls apps/ 2>/dev/null | wc -l          # Apps
ls services/ 2>/dev/null | wc -l     # Services
ls packages/ 2>/dev/null | wc -l     # Shared packages
ls libs/ 2>/dev/null | wc -l         # Libraries
```

---

### Step 4: Identify Structure Type (4 minutes)

Common patterns:
- **apps-and-packages**: Separate `apps/` and `packages/` directories
- **services**: Backend microservices in `services/` directory
- **packages-only**: All packages in `packages/` directory
- **multi-app**: Multiple apps with shared code
- **custom**: Non-standard organization

```bash
# Check directory structure
ls -d */ | head -20
```

---

### Step 5: Identify Build System (3 minutes)

```bash
# Check for build system configs
cat package.json | grep -E "\"build\"|\"scripts\""
cat nx.json 2>/dev/null
cat turbo.json 2>/dev/null

# Check for custom build scripts
find . -maxdepth 2 -name "build.sh" -o -name "build.js"
```

---

## Output Format

Create file: `task_01_monorepo_identity_OUTPUT.md`

```markdown
# MONOREPO CONTEXT - Task 01 Output

## Monorepo Identity

**Repository Name**: [Extract from package.json "name" field or git remote]

**Monorepo Tool**: 
- Tool: [Nx/Turborepo/Lerna/Yarn Workspaces/pnpm Workspaces/Rush/None]
- Version: [If available from config]
- Config File: [Path to config file]

**Structure Type**: [apps-and-packages/services/packages-only/multi-app/custom]

**Package Manager**: 
- Primary: [npm/yarn/pnpm/pip/maven/gradle/cargo/bundler/composer]
- Version: [If detectable]
- Lock File: [package-lock.json/yarn.lock/pnpm-lock.yaml/etc.]

**Build System**: 
- Tool: [Nx/Turborepo/custom scripts/none]
- Configuration: [Path to config file if applicable]

---

## Package Statistics

**Total Packages Found**: [Exact count]

**Breakdown**:
- **Applications**: [Count] - User-facing apps
- **Services**: [Count] - Backend services/microservices  
- **Shared Libraries**: [Count] - Reusable packages
- **Tools**: [Count] - Development tooling
- **Other**: [Count] - Uncategorized

**Detection Method**: 
- JavaScript/TS: Counted `package.json` files (excluding node_modules)
- [Or specify method for other languages]

---

## Repository Root Files

**Key Configuration Files Present**:
- [ ] package.json
- [ ] nx.json
- [ ] turbo.json
- [ ] lerna.json
- [ ] pnpm-workspace.yaml
- [ ] tsconfig.json (TypeScript projects)
- [ ] .gitignore
- [ ] README.md
- [ ] docker-compose.yml
- [ ] .github/workflows/ (CI/CD)

**Missing Standard Files**: [List any expected files not found]

---

## Language & Technology Detection

**Primary Language(s)**: 
- [Language 1]: [Percentage or "Primary"]
- [Language 2]: [Percentage or "Secondary"]

**Detection Method**: 
```bash
[Show actual command used]
```

---

## Notes

[Any observations, anomalies, or important context about this monorepo's setup]
```

---

## Quality Checklist

Before marking this task complete:

- [ ] Monorepo tool identified (or explicitly marked as "None")
- [ ] Package manager identified with lock file
- [ ] Total package count is an exact number (not estimate)
- [ ] Package breakdown adds up to total
- [ ] Structure type accurately describes organization
- [ ] Build system documented (or marked as "None")
- [ ] All data from actual file analysis (no placeholders)
- [ ] Key configuration files checklist completed
- [ ] Repository name extracted from actual source

---

## Common Issues & Solutions

**Issue**: Multiple monorepo tools detected (e.g., both Lerna and Nx)
**Solution**: Note both, identify which is primary based on scripts in package.json

**Issue**: Package count varies by method
**Solution**: Use most reliable method, note discrepancy in Notes section

**Issue**: No clear monorepo tool
**Solution**: Mark as "Manual workspace management" or "Custom solution"

**Issue**: Mixed language monorepo (JS + Python + Java)
**Solution**: Document all languages with their package managers

**Issue**: Cannot determine repository name
**Solution**: Use directory name or note "Name not found in configs"

---

## Example Output (Reference)

```markdown
# MONOREPO CONTEXT - Task 01 Output

## Monorepo Identity

**Repository Name**: acme-platform

**Monorepo Tool**: 
- Tool: Nx
- Version: 16.8.0
- Config File: nx.json

**Structure Type**: apps-and-packages

**Package Manager**: 
- Primary: pnpm
- Version: 8.7.0
- Lock File: pnpm-lock.yaml

**Build System**: 
- Tool: Nx
- Configuration: nx.json (build cache enabled)

---

## Package Statistics

**Total Packages Found**: 47

**Breakdown**:
- **Applications**: 6 - User-facing apps (3 web, 2 mobile, 1 admin)
- **Services**: 12 - Backend microservices
- **Shared Libraries**: 23 - Reusable packages
- **Tools**: 4 - Development tooling
- **Other**: 2 - Documentation packages

**Detection Method**: 
Counted `package.json` files excluding node_modules: `find . -name "package.json" -not -path "*/node_modules/*" | wc -l`

---

## Repository Root Files

**Key Configuration Files Present**:
- [x] package.json
- [x] nx.json
- [ ] turbo.json
- [ ] lerna.json
- [x] pnpm-workspace.yaml
- [x] tsconfig.json
- [x] .gitignore
- [x] README.md
- [x] docker-compose.yml
- [x] .github/workflows/

**Missing Standard Files**: 
- Dockerfile in root (services have individual Dockerfiles)
- .nvmrc (Node version not pinned)

---

## Language & Technology Detection

**Primary Language(s)**: 
- TypeScript/JavaScript: Primary (90% of packages)
- Python: Secondary (3 services)
- Go: Minor (1 service)

**Detection Method**: 
Analyzed package.json and pyproject.toml files across repository

---

## Notes

- Well-organized monorepo using modern tooling (Nx + pnpm)
- Strong TypeScript adoption across frontend and some backend
- Mixed language backend (mostly Node.js, some Python/Go)
- Active CI/CD setup (GitHub Actions workflows present)
```

---

**Next Step**: Proceed to Task 02 (Repository Structure Mapping)
