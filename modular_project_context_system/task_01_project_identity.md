# Task 01: Project Identity

## Prerequisites
- Read: `shared_instructions.md`
- Access to project root directory
- Access to package.json, pom.xml, or equivalent project files

## Time Estimate
5 minutes

## Objective
Extract and document the project's basic identity and technology stack.

## Dependencies
- **GENERATES**: Project metadata, technology stack
- **CONSUMES**: None (foundational task)

## Instructions

### Step 1: Locate Project Files
Identify and read:
- `package.json` (Node.js)
- `pom.xml` or `build.gradle` (Java)
- `Cargo.toml` (Rust)
- `setup.py` or `pyproject.toml` (Python)
- `composer.json` (PHP)
- `.git/config` (for repository URL)

### Step 2: Extract Project Identity
From the project files, extract:
- Project name
- Primary programming language and version
- Main framework and version
- Repository URL (if available)
- Last commit date or most recent file modification

### Step 3: Determine Project Type
Analyze the codebase to classify as:
- `web_app` - Full-stack web application
- `mobile_app` - Mobile application
- `api` - Backend API only
- `cli_tool` - Command-line tool
- `library` - Reusable library/package
- `microservice` - Single-purpose service
- `monolith` - Large monolithic application

### Step 4: Document Technology Stack
Identify and document:

**Runtime:**
- Programming language and minimum version
- Framework name and version
- Package manager in use

**Data Storage:**
- Primary database (look for: PostgreSQL, MongoDB, MySQL, SQLite, etc.)
- Cache system (Redis, Memcached, or none)
- Object storage (S3, MinIO, filesystem)
- Search engine (Elasticsearch, Algolia, or none)

**Infrastructure:**
- Container system (Docker files present?)
- Orchestration (Kubernetes, Docker Compose files?)
- CI/CD (GitHub Actions, GitLab CI, Jenkins configs?)
- Cloud provider (AWS, GCP, Azure, or on-premise)

**Frontend (if applicable):**
- Frontend framework (React, Vue, Angular, none)
- Build tool (Webpack, Vite, Rollup)
- UI library (Material-UI, Bootstrap, Tailwind, none)

### Step 5: Check for Version Information
Look for version indicators in:
- Lock files (package-lock.json, yarn.lock, poetry.lock)
- Docker files (FROM statements)
- CI/CD configs (runtime versions)
- README or documentation

## Output Format

Generate the following markdown section:

```markdown
# PROJECT CONTEXT

## Project Identity
- **Name**: [exact name from package.json or equivalent]
- **Type**: [web_app|mobile_app|api|cli_tool|library|microservice|monolith]
- **Primary Language**: [Language X.Y.Z]
- **Framework**: [Framework Name X.Y]
- **Repository**: [git remote URL or "Not configured"]
- **Last Updated**: [YYYY-MM-DD or "Unable to determine"]

## Technology Stack

### Runtime
- **Language**: [e.g., Python 3.9, Node.js 18.x, Java 17]
- **Framework**: [e.g., Django 4.2, Express.js 4.18, Spring Boot 3.0]
- **Package Manager**: [npm, pip, maven, gradle, etc.]

### Data Storage
- **Primary Database**: [PostgreSQL 14, MongoDB 6, MySQL 8, none detected]
- **Cache**: [Redis, Memcached, in-memory, none]
- **Object Storage**: [S3, MinIO, local filesystem, none]
- **Search Engine**: [Elasticsearch, Algolia, none]

### Infrastructure
- **Container**: [Docker, none]
- **Orchestration**: [Kubernetes, Docker Compose, none]
- **CI/CD**: [GitHub Actions, GitLab CI, Jenkins, none detected]
- **Cloud Provider**: [AWS, GCP, Azure, on-premise, unknown]

### Frontend (if applicable)
- **Framework**: [React, Vue, Angular, vanilla JS, none]
- **Build Tool**: [Webpack, Vite, Rollup, none]
- **UI Library**: [Material-UI, Bootstrap, Tailwind, none]
```

## Detection Rules

### Database Detection
Look for imports/dependencies:
- `pg`, `postgres`, `postgresql` → PostgreSQL
- `mysql`, `mysql2` → MySQL
- `mongodb`, `mongoose` → MongoDB
- `sqlite3` → SQLite
- `redis` → Redis cache

### Framework Detection
Look for dependencies:
- `express` → Express.js
- `django` → Django
- `flask` → Flask
- `spring-boot` → Spring Boot
- `rails` → Ruby on Rails
- `laravel` → Laravel

### Frontend Detection
Look for:
- `react`, `react-dom` → React
- `vue` → Vue.js
- `@angular/core` → Angular
- `webpack` → Webpack
- `vite` → Vite

## Quality Checklist
- [ ] Project name is exact (not guessed)
- [ ] Language version is specified (not just "Python")
- [ ] Framework version is specified (not just "Express")
- [ ] All "none" entries are verified (not assumed)
- [ ] Repository URL is actual URL or explicitly marked as missing
- [ ] Date is in YYYY-MM-DD format or marked as unknown

## Common Issues

**Issue**: Cannot find project name
**Solution**: Check for folder name, git config, or mark as "[Project Name Unknown]"

**Issue**: Multiple frameworks detected
**Solution**: List the primary/main framework, note others in a comment

**Issue**: Version numbers not found
**Solution**: Use "latest" or "version not specified" with [RUNTIME VERIFICATION NEEDED]

## Example Output

```markdown
# PROJECT CONTEXT

## Project Identity
- **Name**: ecommerce-api
- **Type**: api
- **Primary Language**: Node.js 18.16.0
- **Framework**: Express.js 4.18.2
- **Repository**: https://github.com/company/ecommerce-api.git
- **Last Updated**: 2024-09-24

## Technology Stack

### Runtime
- **Language**: Node.js 18.16.0
- **Framework**: Express.js 4.18.2
- **Package Manager**: npm 9.5.1

### Data Storage
- **Primary Database**: PostgreSQL 14
- **Cache**: Redis 7.0
- **Object Storage**: AWS S3
- **Search Engine**: none

### Infrastructure
- **Container**: Docker
- **Orchestration**: Docker Compose (dev), AWS ECS (prod)
- **CI/CD**: GitHub Actions
- **Cloud Provider**: AWS

### Frontend (if applicable)
- **Framework**: none (API only)
- **Build Tool**: none
- **UI Library**: none
```
