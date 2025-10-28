# Task 02: Directory Structure Mapping

## Prerequisites
- Read: `shared_instructions.md`
- Access to project root directory
- File system traversal capabilities

## Time Estimate
10 minutes

## Objective
Create a comprehensive directory structure map with annotations that will be referenced by subsequent tasks. This task is critical as it prevents later tasks from needing to re-scan the filesystem.

## Dependencies
- **GENERATES**: Directory tree, file counts, path references (CRITICAL for Tasks 04, 05, 06, 08, 09, 10)
- **CONSUMES**: None

## Instructions

### Step 1: Scan Directory Structure
Traverse the project directory to identify:
- All folders and their purposes
- File counts per directory
- Key file types in each directory
- Nesting depth (typically show 2-3 levels)

### Step 2: Identify Key Directories
Common directories to look for:
- Source code: `src/`, `app/`, `lib/`
- Tests: `tests/`, `test/`, `__tests__/`, `spec/`
- Configuration: `config/`, `configs/`
- Build output: `dist/`, `build/`, `out/`
- Dependencies: `node_modules/`, `vendor/`, `.venv/`
- Documentation: `docs/`, `documentation/`
- Scripts: `scripts/`, `bin/`
- Database: `migrations/`, `seeders/`
- Public/static assets: `public/`, `static/`, `assets/`

### Step 3: Annotate Each Directory
For each directory, provide:
- Purpose/description in `# [brackets]`
- File count (e.g., "15 files", "8 components")
- Specific roles (e.g., "REST endpoints", "Data models")

### Step 4: Exclude Noise
Do NOT include in the tree:
- `node_modules/`, `vendor/`, `.venv/` (just mention their presence)
- `.git/` (just mention if present)
- IDE folders (`.idea/`, `.vscode/`)
- Build artifacts unless relevant

### Step 5: Count Files by Category
Scan and count:
- Total files in project
- Source code files (by extension)
- Test files (in test directories or *test.*, *spec.*)
- Configuration files (*.json, *.yaml, *.config.*)
- Documentation files (*.md, *.txt in docs/)

### Step 6: Estimate Lines of Code
If possible, get approximate total:
- Use `wc -l` or similar
- Or provide estimate based on file counts
- Or mark as [RUNTIME VERIFICATION NEEDED]

## Output Format

Generate the following markdown section:

```markdown
## Directory Structure

### Project Tree
```tree
project-root/
├── src/                          # [Main source code]
│   ├── api/                      # [REST API endpoints - X files]
│   │   ├── controllers/          # [Request handlers - Y files]
│   │   ├── routes/              # [Route definitions - Z files]
│   │   └── middleware/          # [Express middleware - N files]
│   ├── services/                # [Business logic layer - X files]
│   ├── models/                  # [Data models/entities - X files]
│   ├── repositories/            # [Data access layer - X files]
│   ├── utils/                   # [Helper functions - X files]
│   └── config/                  # [App configuration - X files]
├── tests/                       # [Test suite - X files]
│   ├── unit/                    # [Unit tests - X files]
│   ├── integration/             # [Integration tests - X files]
│   └── fixtures/                # [Test data and mocks]
├── config/                      # [Environment configs - X files]
├── migrations/                  # [Database migrations - X files]
├── scripts/                     # [Utility scripts - X files]
├── public/                      # [Static assets - X files]
├── docs/                        # [Documentation - X files]
├── .github/                     # [GitHub workflows]
│   └── workflows/               # [CI/CD pipelines - X files]
├── package.json                 # [Dependencies and scripts]
├── .env.example                 # [Environment variable template]
├── Dockerfile                   # [Container configuration]
├── docker-compose.yml           # [Local development setup]
└── README.md                    # [Project documentation]
```

### Key Statistics
- **Total Files**: [count]
- **Source Files**: [count of .js/.py/.java files]
  - JavaScript/TypeScript: [count]
  - Python: [count]
  - Java: [count]
  - Other: [count]
- **Test Files**: [count]
- **Configuration Files**: [count]
- **Documentation Files**: [count]
- **Total Lines of Code**: [approximate LOC or "See analysis command"]

### Analysis Commands
```bash
# Count total files
find . -type f | wc -l

# Count source files by type
find ./src -name "*.js" | wc -l
find ./src -name "*.py" | wc -l

# Count total lines of code (excluding node_modules)
find ./src -name "*.js" -exec wc -l {} + | tail -1
```
```

## Annotation Guidelines

### Good Annotations
- `src/api/` → `# [REST API endpoints - 15 files]`
- `src/models/` → `# [Data models - 8 entities]`
- `tests/unit/` → `# [Unit tests - 78 files, ~45% coverage]`
- `migrations/` → `# [Database migrations - 23 files]`

### Bad Annotations
- `src/api/` → `# [API stuff]` (too vague)
- `src/models/` → `# [Models]` (no count, no specifics)
- `tests/` → `# [Tests]` (no breakdown)

## Quality Checklist
- [ ] All major directories are shown (not just top-level)
- [ ] Each directory has a descriptive annotation
- [ ] File counts are provided for key directories
- [ ] Source code directories show depth (controllers, routes, etc.)
- [ ] Test directory structure is shown
- [ ] Config files are identified
- [ ] Database-related folders (migrations, seeders) are shown
- [ ] CI/CD folders are identified if present
- [ ] Key Statistics section has actual numbers (not templates)

## Common Patterns

### Node.js/Express Project
```tree
project/
├── src/
│   ├── api/          # [Controllers and routes]
│   ├── services/     # [Business logic]
│   ├── models/       # [Data models]
│   └── middleware/   # [Express middleware]
├── tests/
├── config/
└── package.json
```

### Python/Django Project
```tree
project/
├── app/
│   ├── models.py     # [Data models]
│   ├── views.py      # [View handlers]
│   ├── urls.py       # [URL routing]
│   └── serializers.py # [API serializers]
├── tests/
├── migrations/
├── settings/
└── manage.py
```

### Java/Spring Boot Project
```tree
project/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/company/
│   │   │       ├── controller/  # [REST controllers]
│   │   │       ├── service/     # [Business logic]
│   │   │       ├── repository/  # [Data access]
│   │   │       └── entity/      # [JPA entities]
│   │   └── resources/
│   │       ├── application.yml
│   │       └── db/migration/    # [Flyway migrations]
│   └── test/
├── pom.xml
└── Dockerfile
```

## File Count Methods

### Method 1: Simple Count
```bash
# Count files in directory
ls -1 src/api/ | wc -l
```

### Method 2: Recursive Count
```bash
# Count all JavaScript files in src/
find src/ -name "*.js" | wc -l
```

### Method 3: With Details
```bash
# Get detailed file statistics
tree src/ --du -h
```

## Special Cases

### Monorepo Structure
If the project is a monorepo:
```tree
project/
├── packages/
│   ├── api/          # [Backend API - 450 files]
│   ├── web/          # [Frontend web - 320 files]
│   └── mobile/       # [Mobile app - 280 files]
├── shared/           # [Shared libraries]
└── tools/            # [Build tools]
```

### Microservices Structure
If multiple services:
```tree
project/
├── services/
│   ├── auth/         # [Authentication service - 120 files]
│   ├── orders/       # [Order service - 180 files]
│   └── payments/     # [Payment service - 150 files]
├── shared/
└── infrastructure/
```

## Example Output

```markdown
## Directory Structure

### Project Tree
```tree
ecommerce-api/
├── src/                              # [Main application source]
│   ├── api/                          # [REST API layer - 45 files]
│   │   ├── controllers/              # [Request handlers - 15 files]
│   │   ├── routes/                   # [Route definitions - 12 files]
│   │   ├── middleware/               # [Auth, validation, logging - 8 files]
│   │   └── validators/               # [Input validation schemas - 10 files]
│   ├── services/                     # [Business logic - 18 files]
│   ├── models/                       # [Sequelize models - 12 entities]
│   ├── repositories/                 # [Data access abstraction - 12 files]
│   ├── utils/                        # [Helper utilities - 15 files]
│   ├── lib/                          # [Third-party integrations - 8 files]
│   ├── config/                       # [App configuration - 5 files]
│   └── server.js                     # [Application entry point]
├── tests/                            # [Test suite - 156 files]
│   ├── unit/                         # [Unit tests - 98 files]
│   │   ├── services/                 # [Service tests - 18 files]
│   │   ├── repositories/             # [Repository tests - 12 files]
│   │   └── utils/                    # [Utility tests - 15 files]
│   ├── integration/                  # [Integration tests - 45 files]
│   │   ├── api/                      # [API endpoint tests - 30 files]
│   │   └── database/                 # [Database operation tests - 15 files]
│   └── fixtures/                     # [Test data - 13 files]
├── config/                           # [Environment configurations - 4 files]
│   ├── database.js                   # [Database connection config]
│   ├── redis.js                      # [Cache configuration]
│   └── aws.js                        # [AWS services configuration]
├── migrations/                       # [Sequelize migrations - 28 files]
├── seeders/                          # [Database seed data - 5 files]
├── scripts/                          # [Utility scripts - 7 files]
│   ├── deploy.sh                     # [Deployment script]
│   └── backup-db.sh                  # [Database backup]
├── docs/                             # [Documentation - 8 files]
│   ├── API.md                        # [API documentation]
│   └── ARCHITECTURE.md               # [Architecture overview]
├── .github/                          # [GitHub configuration]
│   └── workflows/                    # [CI/CD pipelines - 3 files]
│       ├── test.yml                  # [Test workflow]
│       ├── deploy-staging.yml        # [Staging deployment]
│       └── deploy-production.yml     # [Production deployment]
├── logs/                             # [Application logs - ignored in git]
├── package.json                      # [Dependencies and scripts]
├── package-lock.json                 # [Locked dependency versions]
├── .env.example                      # [Environment variable template]
├── .eslintrc.js                      # [ESLint configuration]
├── .prettierrc                       # [Prettier configuration]
├── jest.config.js                    # [Jest test configuration]
├── Dockerfile                        # [Docker container definition]
├── docker-compose.yml                # [Local development setup]
├── .dockerignore                     # [Docker ignore rules]
├── .gitignore                        # [Git ignore rules]
└── README.md                         # [Project documentation]

node_modules/                         # [Dependencies - 1,247 packages, not shown]
```

### Key Statistics
- **Total Files**: 287 (excluding node_modules)
- **Source Files**: 128
  - JavaScript: 125 files
  - JSON: 3 files
- **Test Files**: 156 (54% of source files)
- **Configuration Files**: 12
- **Documentation Files**: 8
- **Total Lines of Code**: ~18,500 (estimated)
  - Source: ~12,000 lines
  - Tests: ~6,500 lines

### Analysis Commands
```bash
# Count total files (excluding node_modules)
find . -type f -not -path "./node_modules/*" | wc -l

# Count JavaScript source files
find ./src -name "*.js" | wc -l

# Count test files
find ./tests -name "*.js" | wc -l

# Estimate lines of code in source
find ./src -name "*.js" -exec wc -l {} + | tail -1

# Estimate lines of code in tests
find ./tests -name "*.js" -exec wc -l {} + | tail -1
```
```

## Notes for Downstream Tasks

Tasks 04, 05, 06, 08, 09, and 10 will reference this directory structure. They should:
- Use the exact paths shown here (e.g., `src/api/controllers/`)
- Reference the file counts shown here (e.g., "15 controllers" from this output)
- Not re-scan the filesystem
- Quote this output when referring to locations
