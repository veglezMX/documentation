# Task 04: Architecture Structure

## Prerequisites
- Read: `shared_instructions.md`
- **REQUIRED**: Output from Task 02 (Directory Structure)
- Access to source code files

## Time Estimate
15 minutes

## Objective
Document the architectural pattern, layers, and components of the system, using the directory structure from Task 02 to identify component locations.

## Dependencies
- **GENERATES**: Architecture overview, layer definitions, entry points
- **CONSUMES**: Task 02 output (directory structure and file paths)

## Instructions

### Step 1: Identify Architectural Pattern
Analyze the codebase structure to determine the pattern:

**Layered Architecture:**
- Clear separation: presentation, business, data layers
- Common in: Enterprise apps, monoliths
- Indicators: separate `controllers/`, `services/`, `repositories/` folders

**Microservices:**
- Multiple independent services
- Indicators: `services/` folder with multiple projects, separate package.json per service

**Event-Driven:**
- Message queues, event handlers
- Indicators: `events/`, `handlers/`, queue libraries

**MVC (Model-View-Controller):**
- Models, views, controllers separation
- Indicators: `models/`, `views/`, `controllers/` folders

**Hexagonal/Ports & Adapters:**
- Core business logic isolated
- Indicators: `domain/`, `adapters/`, `ports/` folders

**Monolith:**
- Single deployment unit
- Indicators: all code in one repository, single entry point

### Step 2: Map Communication Style
Determine how components communicate:
- **REST**: HTTP endpoints with JSON
- **GraphQL**: GraphQL schema and resolvers
- **gRPC**: Protocol buffer definitions
- **Message Queue**: RabbitMQ, Kafka, Bull
- **Mixed**: Combination of above

### Step 3: Document Layers
For each architectural layer, extract:
- **Location**: Directories (from Task 02 output)
- **Components**: Count and types of files
- **Entry Point**: Main file that initializes the layer
- **Responsibilities**: What this layer does
- **Pattern**: Specific pattern used (e.g., Repository pattern, Service pattern)

### Step 4: Identify Entry Points
Find all application entry points:
- Main server file (e.g., `server.js`, `app.py`, `Main.java`)
- CLI entry points
- Worker/queue processors
- Scheduled jobs
- Migration runners

### Step 5: Document Component Counts
Reference Task 02 output for accurate counts:
- Number of route handlers
- Number of service classes
- Number of models
- Number of repositories
- Number of middleware

## Output Format

Generate the following markdown section:

```markdown
## Architecture Overview

### Pattern
- **Style**: [Layered|Microservices|Event-Driven|MVC|Hexagonal|Monolith|Custom]
- **Communication**: [REST|GraphQL|gRPC|Message Queue|Mixed]
- **Deployment Model**: [Single monolith|Multiple services|Serverless functions]

### Layers

#### 1. Presentation Layer
- **Location**: `[path from Task 02]`, `[path]`
- **Components**: [X] route handlers, [Y] middleware
- **Entry Point**: `[file path]`
- **Pattern**: [REST controllers|GraphQL resolvers|MVC controllers]
- **Responsibilities**: 
  - HTTP request/response handling
  - Request validation
  - Response formatting
  - Error handling

#### 2. Business Logic Layer
- **Location**: `[path from Task 02]`
- **Components**: [X] service classes
- **Pattern**: [Service-oriented|Domain-driven|Transaction Script]
- **Responsibilities**:
  - Business rule enforcement
  - Workflow orchestration
  - Transaction management
  - Integration coordination

#### 3. Data Access Layer
- **Location**: `[path from Task 02]`, `[path]`
- **Components**: [X] models, [Y] repositories
- **Pattern**: [Repository|Active Record|Data Mapper]
- **ORM/Library**: [Sequelize|TypeORM|SQLAlchemy|Hibernate|None]
- **Responsibilities**:
  - Database operations (CRUD)
  - Query building and optimization
  - Data transformation
  - Transaction handling

#### 4. Infrastructure Layer
- **Location**: `[path from Task 02]`, `[path]`
- **Components**: [X] utilities, [Y] integrations
- **Responsibilities**:
  - Authentication and authorization
  - Logging and monitoring
  - Caching
  - External service integration
  - Queue management

### Entry Points

| Type | File | Purpose | Port/Trigger |
|------|------|---------|--------------|
| HTTP Server | `[path]` | Main API server | Port [3000|8000|etc] |
| CLI | `[path]` | Command-line interface | N/A |
| Worker | `[path]` | Background job processor | Queue consumer |
| Scheduler | `[path]` | Scheduled tasks | Cron/Timer |
| Migrator | `[path]` | Database migrations | CLI command |

### Component Diagram
```
┌─────────────────────────────────────────────┐
│         Presentation Layer                   │
│  [Controllers/Routes/Middleware]             │
│  Location: [path from Task 02]               │
└──────────────────┬──────────────────────────┘
                   │
                   ↓
┌─────────────────────────────────────────────┐
│         Business Logic Layer                 │
│  [Services]                                  │
│  Location: [path from Task 02]               │
└──────────────────┬──────────────────────────┘
                   │
                   ↓
┌─────────────────────────────────────────────┐
│         Data Access Layer                    │
│  [Models/Repositories]                       │
│  Location: [path from Task 02]               │
└──────────────────┬──────────────────────────┘
                   │
                   ↓
┌─────────────────────────────────────────────┐
│         Database                             │
│  [PostgreSQL/MySQL/MongoDB]                  │
└─────────────────────────────────────────────┘
```
```

## Layer Identification Guide

### Presentation Layer Indicators
Look for:
- `controllers/`, `routes/`, `api/` directories
- Files with route definitions (Express routes, Flask blueprints, Spring controllers)
- Middleware for auth, validation, logging
- Request/response handling code

### Business Logic Layer Indicators
Look for:
- `services/`, `business/`, `domain/` directories
- Files with business rules and workflows
- Transaction coordination
- Integration orchestration

### Data Access Layer Indicators
Look for:
- `models/`, `repositories/`, `dao/` directories
- ORM models (Sequelize, SQLAlchemy, Hibernate)
- Database query builders
- Migration files

### Infrastructure Layer Indicators
Look for:
- `lib/`, `utils/`, `middleware/`, `config/` directories
- Authentication modules
- Logging configuration
- Cache implementations
- External API clients

## Quality Checklist
- [ ] Architectural pattern is identified correctly
- [ ] All layers reference exact paths from Task 02
- [ ] Component counts match Task 02 statistics
- [ ] Entry points list all application start files
- [ ] Each layer has specific responsibilities listed
- [ ] Patterns used (Repository, Service) are named
- [ ] Communication style is documented
- [ ] Layer dependencies flow correctly (no circular references)

## Common Patterns

### Layered Monolith (Node.js/Express)
```markdown
### Layers

#### 1. Presentation Layer
- **Location**: `src/api/controllers/`, `src/api/routes/`
- **Components**: 15 controllers, 12 route files, 8 middleware
- **Entry Point**: `src/server.js`
- **Pattern**: REST controllers
- **Responsibilities**: HTTP handling, request validation, response formatting

#### 2. Business Logic Layer
- **Location**: `src/services/`
- **Components**: 18 service classes
- **Pattern**: Service-oriented
- **Responsibilities**: Business rules, workflow orchestration, transaction management

#### 3. Data Access Layer
- **Location**: `src/models/`, `src/repositories/`
- **Components**: 12 models, 12 repositories
- **Pattern**: Repository pattern with Sequelize ORM
- **ORM/Library**: Sequelize 6.35.0
- **Responsibilities**: Database CRUD, query building, transactions

#### 4. Infrastructure Layer
- **Location**: `src/lib/`, `src/middleware/`
- **Components**: 8 integrations, 8 middleware
- **Responsibilities**: Auth, logging, caching, external APIs
```

### MVC Pattern (Python/Django)
```markdown
### Pattern
- **Style**: MVC (Model-View-Controller)
- **Communication**: REST
- **Deployment Model**: Single monolith

### Layers

#### 1. View Layer (Controllers)
- **Location**: `app/views/`
- **Components**: 12 view classes
- **Entry Point**: `app/urls.py`
- **Pattern**: Django class-based views
- **Responsibilities**: Request handling, response generation

#### 2. Model Layer
- **Location**: `app/models/`
- **Components**: 8 Django models
- **Pattern**: Active Record (Django ORM)
- **ORM/Library**: Django ORM 4.2
- **Responsibilities**: Data schema, business logic, validation

#### 3. Template Layer (Views)
- **Location**: `app/templates/`
- **Components**: 15 HTML templates
- **Responsibilities**: UI rendering, data presentation
```

## Entry Point Examples

### Node.js
```markdown
| Type | File | Purpose | Port/Trigger |
|------|------|---------|--------------|
| HTTP Server | `src/server.js` | Express API server | Port 3000 |
| CLI | `src/cli.js` | Database admin CLI | `node src/cli.js` |
| Worker | `src/worker.js` | Bull queue processor | Redis queue |
| Scheduler | `src/scheduler.js` | Cron jobs | Timer-based |
```

### Python/Django
```markdown
| Type | File | Purpose | Port/Trigger |
|------|------|---------|--------------|
| HTTP Server | `manage.py` | Django development server | Port 8000 |
| CLI | `manage.py` | Management commands | `python manage.py <cmd>` |
| Worker | `celery_worker.py` | Celery task processor | RabbitMQ queue |
| Scheduler | `celery_beat.py` | Periodic tasks | Timer-based |
```

## Example Output

```markdown
## Architecture Overview

### Pattern
- **Style**: Layered Architecture
- **Communication**: REST (primary), Message Queue (async jobs)
- **Deployment Model**: Single monolith with async workers

### Layers

#### 1. Presentation Layer
- **Location**: `src/api/controllers/`, `src/api/routes/`, `src/api/middleware/`
- **Components**: 15 controllers, 12 route files, 8 middleware
- **Entry Point**: `src/api/index.js`
- **Pattern**: REST controllers with Express.js
- **Responsibilities**:
  - HTTP request/response handling
  - Input validation using Joi schemas
  - JWT token validation
  - Response formatting and error handling
  - CORS and rate limiting

#### 2. Business Logic Layer
- **Location**: `src/services/`
- **Components**: 18 service classes
- **Pattern**: Service-oriented architecture
- **Responsibilities**:
  - Business rule enforcement (e.g., order validation)
  - Workflow orchestration (e.g., payment processing)
  - Transaction management across repositories
  - Integration coordination with external APIs
  - Queue job dispatching

#### 3. Data Access Layer
- **Location**: `src/models/`, `src/repositories/`
- **Components**: 12 models (Sequelize), 12 repositories
- **Pattern**: Repository pattern with Sequelize ORM
- **ORM/Library**: Sequelize 6.35.2
- **Responsibilities**:
  - Database CRUD operations
  - Query building and optimization
  - Complex joins and aggregations
  - Transaction handling
  - Data transformation between DB and domain

#### 4. Infrastructure Layer
- **Location**: `src/lib/`, `src/middleware/`, `src/utils/`
- **Components**: 8 integrations, 8 middleware, 15 utilities
- **Responsibilities**:
  - JWT authentication and authorization
  - Winston logging to files and CloudWatch
  - Redis caching for frequently accessed data
  - Stripe payment integration
  - AWS S3 file uploads
  - Bull job queue management
  - Email sending via SendGrid

### Entry Points

| Type | File | Purpose | Port/Trigger |
|------|------|---------|--------------|
| HTTP Server | `src/server.js` | Main Express API server | Port 3000 |
| CLI | `src/cli.js` | Admin commands for user management | `node src/cli.js <command>` |
| Worker | `src/worker.js` | Bull queue processor for emails and notifications | Redis queue: `jobs` |
| Scheduler | `src/scheduler.js` | Cron jobs for daily reports and cleanup | Daily at 2 AM UTC |
| Migrator | `migrations/` | Sequelize migration runner | `npm run migrate` |

### Component Diagram
```
┌─────────────────────────────────────────────────┐
│         Presentation Layer                       │
│  Controllers (15) + Routes (12) + Middleware (8) │
│  Location: src/api/                              │
└──────────────────┬──────────────────────────────┘
                   │
                   ↓
┌─────────────────────────────────────────────────┐
│         Business Logic Layer                     │
│  Services (18 classes)                           │
│  Location: src/services/                         │
└──────────────────┬──────────────────────────────┘
                   │
                   ↓
┌─────────────────────────────────────────────────┐
│         Data Access Layer                        │
│  Models (12) + Repositories (12)                 │
│  Location: src/models/, src/repositories/        │
└──────────────────┬──────────────────────────────┘
                   │
                   ↓
┌─────────────────────────────────────────────────┐
│         PostgreSQL Database                      │
│  Tables: users, orders, products, etc. (12)      │
└─────────────────────────────────────────────────┘

External Integrations (Infrastructure Layer):
├─ Stripe API (payments)
├─ AWS S3 (file storage)
├─ SendGrid (email)
├─ Redis (cache + queue)
└─ CloudWatch (logs)
```

### Architecture Notes
- **Dependency Flow**: Controllers → Services → Repositories → Database
- **No Direct Database Access**: Controllers never call repositories directly
- **Service Reusability**: Services can be called from controllers, CLI, or workers
- **Async Processing**: Heavy tasks (emails, reports) moved to Bull queues
- **Caching Strategy**: Redis caches frequently accessed entities (users, products)
- **Transaction Boundaries**: Services manage transactions, not repositories
```

## Notes for Downstream Tasks
- Task 05 (Data Model) will detail the models referenced here
- Task 06 (API Surface) will document the controllers and routes mentioned here
- Task 08 (Workflows) will trace calls through these layers
