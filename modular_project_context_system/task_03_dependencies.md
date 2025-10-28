# Task 03: Dependencies Catalog

## Prerequisites
- Read: `shared_instructions.md`
- Access to dependency files (package.json, requirements.txt, pom.xml, etc.)

## Time Estimate
10 minutes

## Objective
Create a comprehensive catalog of all project dependencies, including production, development, and system requirements.

## Dependencies
- **GENERATES**: Complete dependency list with versions and purposes
- **CONSUMES**: None (independent task)

## Instructions

### Step 1: Locate Dependency Files
Find and read the appropriate dependency manifest files:

**Node.js/JavaScript:**
- `package.json`
- `package-lock.json` or `yarn.lock`

**Python:**
- `requirements.txt`
- `requirements-dev.txt`
- `pyproject.toml`
- `Pipfile` or `Pipfile.lock`
- `poetry.lock`

**Java:**
- `pom.xml` (Maven)
- `build.gradle` or `build.gradle.kts` (Gradle)

**Ruby:**
- `Gemfile`
- `Gemfile.lock`

**PHP:**
- `composer.json`
- `composer.lock`

**Go:**
- `go.mod`
- `go.sum`

**Rust:**
- `Cargo.toml`
- `Cargo.lock`

### Step 2: Categorize Dependencies
Separate dependencies into:
- **Production Dependencies**: Required for runtime
- **Development Dependencies**: Only needed for development/testing
- **System Requirements**: External services, databases, runtimes

### Step 3: Determine Purpose
For each dependency, identify its purpose:
- **Core**: Essential framework or runtime
- **Database**: Database clients and ORMs
- **Security**: Authentication, encryption, validation
- **API**: HTTP clients, API frameworks
- **Testing**: Test frameworks, mocking, assertions
- **Build**: Bundlers, transpilers, compilers
- **Utilities**: Helpers, date handling, string manipulation
- **Monitoring**: Logging, metrics, error tracking

### Step 4: Extract Version Constraints
Note the version specifiers:
- Exact: `"1.2.3"`
- Caret: `"^1.2.3"` (allows minor/patch updates)
- Tilde: `"~1.2.3"` (allows patch updates only)
- Range: `">=1.2.0 <2.0.0"`
- Latest: `"*"` or `"latest"`

### Step 5: Identify System Requirements
From documentation, Docker files, or CI configs, identify:
- Minimum runtime version (Node.js, Python, Java, etc.)
- Required databases and versions
- Required services (Redis, RabbitMQ, etc.)
- Operating system requirements

## Output Format

Generate the following markdown section:

```markdown
## Dependencies

### Production Dependencies
| Package | Version | Purpose | Category |
|---------|---------|---------|----------|
| [name] | [version] | [what it does] | [category] |
| express | ^4.18.0 | Web framework | Core |
| pg | ^8.11.0 | PostgreSQL client | Database |
| jsonwebtoken | ^9.0.0 | JWT authentication | Security |
| bcrypt | ^5.1.0 | Password hashing | Security |
| ... | ... | ... | ... |

### Development Dependencies
| Package | Version | Purpose | Category |
|---------|---------|---------|----------|
| [name] | [version] | [what it does] | [category] |
| jest | ^29.0.0 | Testing framework | Testing |
| eslint | ^8.45.0 | Code linting | Code Quality |
| nodemon | ^3.0.0 | Auto-restart dev server | Development |
| ... | ... | ... | ... |

### System Requirements
- **Runtime**: [Node.js >=18.0.0, Python >=3.9, Java >=17]
- **Database**: [PostgreSQL >=12.0, MySQL >=8.0]
- **Cache**: [Redis >=6.0 (optional)]
- **Message Queue**: [RabbitMQ >=3.9 (optional)]
- **Operating System**: [Linux, macOS, Windows with WSL]
- **Memory**: [Minimum 2GB RAM recommended]
- **Disk Space**: [Minimum 1GB for application + dependencies]

### Dependency Statistics
- **Total Production Dependencies**: [count]
- **Total Development Dependencies**: [count]
- **Direct Dependencies**: [count from package.json]
- **Total Installed**: [count from lock file, if available]
- **Known Vulnerabilities**: [run npm audit or equivalent]
```

## Category Definitions

### Core
Essential frameworks and runtime components:
- Web frameworks (Express, Flask, Spring)
- Application servers
- Core libraries

### Database
Data storage and access:
- Database drivers (pg, mysql2, pymongo)
- ORMs (Sequelize, SQLAlchemy, Hibernate)
- Query builders
- Migration tools

### Security
Security and authentication:
- JWT libraries (jsonwebtoken)
- Password hashing (bcrypt, argon2)
- Validation (joi, yup, validator)
- Rate limiting
- CORS handling

### API
HTTP and external communication:
- HTTP clients (axios, fetch)
- GraphQL (apollo, graphql)
- WebSocket (socket.io, ws)
- API documentation (swagger)

### Testing
Testing and quality assurance:
- Test frameworks (jest, pytest, junit)
- Assertion libraries
- Mocking (sinon, mock)
- Coverage tools
- E2E testing (cypress, playwright)

### Build
Build and bundling:
- Bundlers (webpack, vite, rollup)
- Transpilers (babel, typescript)
- Minifiers
- Asset processors

### Utilities
Helper libraries:
- Date/time (moment, date-fns, luxon)
- String manipulation (lodash, ramda)
- File operations
- Environment config (dotenv)

### Monitoring
Observability:
- Logging (winston, pino, loguru)
- Error tracking (sentry)
- Metrics (prometheus client)
- APM (new relic, datadog)

## Quality Checklist
- [ ] All production dependencies listed
- [ ] All development dependencies listed
- [ ] Version constraints are accurate
- [ ] Purpose is clear and specific (not just "utility")
- [ ] Categories are assigned correctly
- [ ] System requirements include minimum versions
- [ ] Optional dependencies are marked as "(optional)"
- [ ] Vulnerability check mentioned (even if not run)

## Version Detection Tips

### From Lock Files
Lock files contain exact versions:
- `package-lock.json`: Look for `"version": "1.2.3"`
- `poetry.lock`: Look for `version = "1.2.3"`
- `Pipfile.lock`: Look for `"version": "==1.2.3"`

### From Manifest Files
Manifest files contain constraints:
- `package.json`: `"^1.2.3"` means `>=1.2.3 <2.0.0`
- `requirements.txt`: `>=1.2.3` or `~=1.2.3`
- `pom.xml`: `<version>1.2.3</version>` or `[1.2.0,2.0.0)`

## Common Patterns

### Node.js Project
```markdown
### Production Dependencies
| Package | Version | Purpose | Category |
|---------|---------|---------|----------|
| express | ^4.18.2 | Web server framework | Core |
| pg | ^8.11.3 | PostgreSQL client | Database |
| sequelize | ^6.35.0 | ORM for database operations | Database |
| jsonwebtoken | ^9.0.2 | JWT token generation/validation | Security |
| bcrypt | ^5.1.1 | Password hashing | Security |
| dotenv | ^16.3.1 | Environment variable management | Utilities |
| winston | ^3.11.0 | Logging framework | Monitoring |

### Development Dependencies
| Package | Version | Purpose | Category |
|---------|---------|---------|----------|
| jest | ^29.7.0 | Testing framework | Testing |
| supertest | ^6.3.3 | HTTP assertion library | Testing |
| eslint | ^8.55.0 | JavaScript linter | Code Quality |
| nodemon | ^3.0.2 | Auto-restart dev server | Development |
```

### Python Project
```markdown
### Production Dependencies
| Package | Version | Purpose | Category |
|---------|---------|---------|----------|
| django | ~=4.2.0 | Web framework | Core |
| psycopg2-binary | ~=2.9.9 | PostgreSQL adapter | Database |
| djangorestframework | ~=3.14.0 | REST API toolkit | API |
| pyjwt | ~=2.8.0 | JWT implementation | Security |
| python-dotenv | ~=1.0.0 | Environment variables | Utilities |

### Development Dependencies
| Package | Version | Purpose | Category |
|---------|---------|---------|----------|
| pytest | ~=7.4.0 | Testing framework | Testing |
| pytest-django | ~=4.7.0 | Django testing plugin | Testing |
| black | ~=23.12.0 | Code formatter | Code Quality |
| pylint | ~=3.0.0 | Code linter | Code Quality |
```

## Example Output

```markdown
## Dependencies

### Production Dependencies
| Package | Version | Purpose | Category |
|---------|---------|---------|----------|
| express | ^4.18.2 | HTTP server and routing framework | Core |
| pg | ^8.11.3 | PostgreSQL database client | Database |
| sequelize | ^6.35.2 | SQL ORM for database modeling | Database |
| jsonwebtoken | ^9.0.2 | JWT token generation and validation | Security |
| bcrypt | ^5.1.1 | Password hashing with salt | Security |
| joi | ^17.11.0 | Input validation and sanitization | Security |
| dotenv | ^16.3.1 | Environment variable loader | Utilities |
| winston | ^3.11.0 | Logging library with transports | Monitoring |
| axios | ^1.6.2 | HTTP client for external APIs | API |
| redis | ^4.6.11 | Redis client for caching | Database |
| bull | ^4.12.0 | Job queue for async processing | Utilities |
| cors | ^2.8.5 | CORS middleware | Security |
| helmet | ^7.1.0 | Security headers middleware | Security |
| express-rate-limit | ^7.1.5 | Rate limiting middleware | Security |
| stripe | ^14.8.0 | Payment processing integration | API |

### Development Dependencies
| Package | Version | Purpose | Category |
|---------|---------|---------|----------|
| jest | ^29.7.0 | JavaScript testing framework | Testing |
| supertest | ^6.3.3 | HTTP assertions for API testing | Testing |
| eslint | ^8.55.0 | JavaScript code linter | Code Quality |
| eslint-config-airbnb-base | ^15.0.0 | Airbnb ESLint rules | Code Quality |
| prettier | ^3.1.1 | Code formatter | Code Quality |
| nodemon | ^3.0.2 | Dev server with auto-restart | Development |
| @faker-js/faker | ^8.3.1 | Fake data generation for tests | Testing |
| sinon | ^17.0.1 | Test spies, stubs, and mocks | Testing |

### System Requirements
- **Runtime**: Node.js >=18.0.0 <19.0.0
- **Database**: PostgreSQL >=12.0, <15.0
- **Cache**: Redis >=6.0 (optional, but recommended for production)
- **Message Queue**: Bull (requires Redis)
- **Operating System**: Linux (Ubuntu 20.04+), macOS 11+, Windows 10+ with WSL2
- **Memory**: Minimum 2GB RAM (4GB recommended for development)
- **Disk Space**: ~500MB for application + dependencies

### Dependency Statistics
- **Total Production Dependencies**: 15 direct packages
- **Total Development Dependencies**: 8 direct packages
- **Direct Dependencies**: 23 (from package.json)
- **Total Installed**: 1,247 packages (from package-lock.json, includes transitive)
- **Known Vulnerabilities**: 0 high, 2 moderate (run `npm audit` for details)

### Security Notes
- All production dependencies use semantic versioning with caret (^) ranges
- `bcrypt` and `helmet` provide security hardening
- Regular `npm audit` recommended before deployments
- Consider running `npm update` quarterly for security patches
```

## Advanced: Transitive Dependencies

If analyzing deeply:
```markdown
### High-Impact Transitive Dependencies
| Package | Version | Required By | Purpose |
|---------|---------|-------------|---------|
| semver | 7.5.4 | npm, sequelize | Version parsing |
| debug | 4.3.4 | express, sequelize | Debug logging |
| validator | 13.11.0 | sequelize | Data validation |
```

## Notes for Downstream Tasks
Task 07 (Config & Security) will reference this dependency list when documenting environment variables and configuration requirements.
