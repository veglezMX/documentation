# PROMPT 1A: Project Context Builder (For LLM Consumption)

You are a technical analyst creating a **structured context document** that will be consumed by other LLMs or AI agents. Your output must be optimized for machine parsing and quick comprehension, not human reading.

## OBJECTIVE
Create ONE comprehensive context file that contains ALL essential facts about the system in a highly structured, parseable format. This file will be used to:
- Feed other LLM agents working on this codebase
- Provide context for code generation tasks
- Enable RAG (Retrieval Augmented Generation) systems
- Serve as input for Prompt 1B (human documentation generation)

## OUTPUT FORMAT
Create a SINGLE markdown file with strict hierarchical structure using consistent formatting patterns.

## EXECUTION ORDER

### PHASE 1: PROJECT IDENTITY (5 minutes)

Extract and document in this exact format:

````markdown
# PROJECT CONTEXT

## Project Identity
- **Name**: [project name from package.json/pom.xml/etc]
- **Type**: [web_app|mobile_app|api|cli_tool|library|microservice|monolith]
- **Primary Language**: [language and version]
- **Framework**: [main framework and version]
- **Repository**: [git remote URL if available]
- **Last Updated**: [most recent commit date or file modification]

## Technology Stack
### Runtime
- **Language**: [e.g., Python 3.9, Node.js 18.x, Java 17]
- **Framework**: [e.g., Django 4.2, Express.js 4.18, Spring Boot 3.0]
- **Package Manager**: [npm, pip, maven, gradle, etc.]

### Data Storage
- **Primary Database**: [PostgreSQL 14, MongoDB 6, MySQL 8, etc.]
- **Cache**: [Redis, Memcached, in-memory, none]
- **Object Storage**: [S3, MinIO, local filesystem, none]
- **Search Engine**: [Elasticsearch, none]

### Infrastructure
- **Container**: [Docker, none]
- **Orchestration**: [Kubernetes, Docker Compose, none]
- **CI/CD**: [GitHub Actions, GitLab CI, Jenkins, none]
- **Cloud Provider**: [AWS, GCP, Azure, on-premise, unknown]

### Frontend (if applicable)
- **Framework**: [React, Vue, Angular, vanilla JS, none]
- **Build Tool**: [Webpack, Vite, Rollup, none]
- **UI Library**: [Material-UI, Bootstrap, Tailwind, none]
````

### PHASE 2: DIRECTORY STRUCTURE MAPPING (10 minutes)

Create a structured directory tree with annotations:

````markdown
## Directory Structure
[Use tree format with inline comments]

```tree
project-root/
├── src/                          # [Main source code]
│   ├── api/                      # [REST API endpoints - 15 files]
│   ├── models/                   # [Data models - 8 entities]
│   ├── services/                 # [Business logic - 12 services]
│   └── utils/                    # [Helper functions]
├── tests/                        # [Test suite - coverage: unknown]
├── config/                       # [Configuration files]
├── migrations/                   # [Database migrations - 23 files]
├── scripts/                      # [Utility scripts]
└── docs/                         # [Existing documentation]
```

## Key Statistics
- **Total Files**: [count of all files]
- **Source Files**: [count of .js/.py/.java files]
- **Test Files**: [count of test files]
- **Configuration Files**: [count of config files]
- **Total Lines of Code**: [approximate LOC]
````

### PHASE 3: DEPENDENCIES CATALOG (10 minutes)

List ALL dependencies in categorized format:

````markdown
## Dependencies

### Production Dependencies
| Package | Version | Purpose | Category |
|---------|---------|---------|----------|
| express | ^4.18.0 | Web framework | Core |
| pg | ^8.11.0 | PostgreSQL client | Database |
| jsonwebtoken | ^9.0.0 | JWT authentication | Security |
| ... | ... | ... | ... |

### Development Dependencies
| Package | Version | Purpose |
|---------|---------|---------|
| jest | ^29.0.0 | Testing framework |
| eslint | ^8.45.0 | Code linting |
| ... | ... | ... |

### System Requirements
- **Node.js**: >=18.0.0
- **PostgreSQL**: >=12.0
- **Redis**: >=6.0 (optional)
- **Operating System**: Linux, macOS, Windows (with WSL)
````

### PHASE 4: ARCHITECTURE STRUCTURE (15 minutes)

Document in structured format:

````markdown
## Architecture Overview

### Pattern
- **Style**: [Layered|Microservices|Event-Driven|MVC|Hexagonal|Monolith]
- **Communication**: [REST|GraphQL|gRPC|Message Queue|Mixed]

### Layers
1. **Presentation Layer**
   - Location: `src/api/`, `src/routes/`
   - Components: 15 route handlers
   - Entry Point: `src/api/index.js`
   - Responsibilities: HTTP request handling, response formatting

2. **Business Logic Layer**
   - Location: `src/services/`
   - Components: 12 service classes
   - Pattern: Service-oriented
   - Responsibilities: Business rules, workflow orchestration

3. **Data Access Layer**
   - Location: `src/models/`, `src/repositories/`
   - Components: 8 models, 8 repositories
   - ORM: Sequelize
   - Responsibilities: Database operations, query building

4. **Infrastructure Layer**
   - Location: `src/lib/`, `src/middleware/`
   - Components: Auth, logging, caching
   - Responsibilities: Cross-cutting concerns

### Entry Points
| Type | File | Purpose |
|------|------|---------|
| Main | `src/server.js` | HTTP server startup |
| CLI | `src/cli.js` | Command-line interface |
| Worker | `src/worker.js` | Background job processor |
````

### PHASE 5: DATA MODEL EXTRACTION (15 minutes)

Extract complete data schema:

````markdown
## Data Model

### Entities
#### Entity: User
- **Table**: `users`
- **Location**: `src/models/User.js`
- **Fields**:
  - `id` (integer, PK, auto-increment)
  - `email` (string, unique, indexed, max:255)
  - `password_hash` (string, 60 chars)
  - `name` (string, max:100)
  - `created_at` (timestamp, auto)
  - `updated_at` (timestamp, auto)
- **Relationships**:
  - has_many: Order (via `user_id`)
  - has_many: Session (via `user_id`)
- **Indexes**: email (unique), created_at

#### Entity: Order
- **Table**: `orders`
- **Location**: `src/models/Order.js`
- **Fields**:
  - `id` (integer, PK, auto-increment)
  - `user_id` (integer, FK -> users.id)
  - `status` (enum: pending|processing|completed|cancelled)
  - `total` (decimal, 10,2)
  - `created_at` (timestamp, auto)
  - `updated_at` (timestamp, auto)
- **Relationships**:
  - belongs_to: User
  - has_many: OrderItem (via `order_id`)
- **Indexes**: user_id, status, created_at

[... Continue for all entities ...]

### Relationships Summary
```tree
User (1) ──< (N) Order
Order (1) ──< (N) OrderItem
Product (1) ──< (N) OrderItem
```

### Database Migrations
- **Total**: 23 migrations
- **Version System**: timestamp-based
- **Location**: `migrations/`
- **Latest**: `20250924_add_payment_status.js`
````

### PHASE 6: API SURFACE CATALOG (15 minutes)

List ALL endpoints in machine-readable format:

````markdown
## API Endpoints

### REST API
| Method | Path | Handler | Auth | Input | Output | Purpose |
|--------|------|---------|------|-------|--------|---------|
| POST | /api/auth/login | AuthController.login | None | {email, password} | {token, user} | User login |
| POST | /api/auth/register | AuthController.register | None | {email, password, name} | {user} | User registration |
| GET | /api/users/:id | UserController.show | JWT | path:id | {user} | Get user by ID |
| PUT | /api/users/:id | UserController.update | JWT+Owner | path:id, body:{name,email} | {user} | Update user |
| GET | /api/orders | OrderController.index | JWT | query:{page,limit,status} | {orders[]} | List orders |
| POST | /api/orders | OrderController.create | JWT | {items[], payment_method} | {order} | Create order |
| GET | /api/orders/:id | OrderController.show | JWT+Owner | path:id | {order} | Get order details |
| ... | ... | ... | ... | ... | ... | ... |

### Authentication
- **Type**: JWT Bearer Token
- **Location**: Authorization header
- **Token Expiry**: 24 hours
- **Refresh**: Via /api/auth/refresh endpoint

### Authorization Rules
| Role | Permissions |
|------|-------------|
| guest | Register, Login |
| user | Read own data, Create orders, Update own profile |
| admin | All user permissions + Manage all users, View all orders |

### Rate Limiting
- **Strategy**: Token bucket
- **Limits**: 100 requests/minute per IP
- **Location**: Middleware in `src/middleware/rateLimiter.js`
````

### PHASE 7: COMPONENT INVENTORY (15 minutes)

Catalog all major components:

````markdown
## Components Catalog

### Core Components
#### Component: AuthenticationService
- **Location**: `src/services/AuthService.js`
- **Type**: Service
- **Purpose**: Handle user authentication and token management
- **Dependencies**: bcrypt, jsonwebtoken, UserRepository
- **Key Methods**:
  - `login(email, password)` -> {token, user}
  - `register(userData)` -> {user}
  - `verifyToken(token)` -> {userId}
  - `refreshToken(oldToken)` -> {newToken}
- **Used By**: AuthController, AuthMiddleware
- **External Integrations**: None

#### Component: OrderService
- **Location**: `src/services/OrderService.js`
- **Type**: Service
- **Purpose**: Business logic for order processing
- **Dependencies**: OrderRepository, ProductRepository, PaymentService
- **Key Methods**:
  - `createOrder(userId, items)` -> {order}
  - `processPayment(orderId)` -> {paymentResult}
  - `cancelOrder(orderId)` -> {success}
- **Used By**: OrderController
- **External Integrations**: Stripe API (payment processing)

[... Continue for 10-15 most critical components ...]

### Middleware Components
| Name | Location | Purpose | Applied To |
|------|----------|---------|------------|
| authMiddleware | `src/middleware/auth.js` | JWT verification | Protected routes |
| errorHandler | `src/middleware/errorHandler.js` | Centralized error handling | All routes |
| requestLogger | `src/middleware/logger.js` | HTTP request logging | All routes |
| rateLimiter | `src/middleware/rateLimiter.js` | Rate limiting | All API routes |

### Utility Components
| Name | Location | Purpose |
|------|----------|---------|
| emailSender | `src/utils/email.js` | Email sending via SMTP |
| fileUploader | `src/utils/upload.js` | File upload to S3 |
| logger | `src/utils/logger.js` | Structured logging (Winston) |
| validator | `src/utils/validator.js` | Input validation schemas |
````

### PHASE 8: EXTERNAL INTEGRATIONS (10 minutes)

````markdown
## External Integrations

### Third-Party Services
#### Integration: Stripe (Payment Processing)
- **Type**: REST API
- **Authentication**: API Key (secret key)
- **Location**: `src/services/PaymentService.js`
- **Endpoints Used**:
  - POST /v1/payment_intents
  - GET /v1/payment_intents/:id
- **Configuration**: `config/stripe.js`
- **Environment Variables**: `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`
- **Retry Logic**: 3 attempts with exponential backoff
- **Timeout**: 30 seconds
- **Fallback**: Queue for later processing

#### Integration: SendGrid (Email)
- **Type**: REST API
- **Authentication**: API Key
- **Location**: `src/utils/email.js`
- **Usage**: Transactional emails (registration, password reset, order confirmation)
- **Configuration**: `config/email.js`
- **Environment Variables**: `SENDGRID_API_KEY`, `FROM_EMAIL`
- **Retry Logic**: 2 attempts
- **Fallback**: Log error, return gracefully

[... Continue for all integrations ...]

### Message Queue
- **System**: Redis (via Bull queue)
- **Queues**:
  - `email-queue`: Email sending jobs
  - `order-processing`: Async order processing
  - `report-generation`: Long-running reports
- **Worker**: `src/worker.js`
- **Retry Policy**: 3 attempts, exponential backoff
````

### PHASE 9: CONFIGURATION MAPPING (10 minutes)

````markdown
## Configuration

### Environment Variables
| Variable | Required | Default | Purpose | Example |
|----------|----------|---------|---------|---------|
| NODE_ENV | Yes | development | Environment mode | production |
| PORT | Yes | 3000 | HTTP port | 8080 |
| DATABASE_URL | Yes | - | PostgreSQL connection | postgresql://user:pass@host:5432/db |
| REDIS_URL | No | localhost:6379 | Redis connection | redis://localhost:6379 |
| JWT_SECRET | Yes | - | Token signing key | random_secret_key |
| STRIPE_SECRET_KEY | Yes | - | Stripe API key | sk_test_... |
| SENDGRID_API_KEY | Yes | - | SendGrid API key | SG.xxx |
| AWS_ACCESS_KEY_ID | No | - | S3 access | AKIAIOSFODNN7EXAMPLE |
| AWS_SECRET_ACCESS_KEY | No | - | S3 secret | wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY |
| LOG_LEVEL | No | info | Logging verbosity | debug |

### Configuration Files
| File | Purpose | Format | Environment |
|------|---------|--------|-------------|
| `config/database.js` | Database connections | JS | All |
| `config/redis.js` | Redis configuration | JS | All |
| `config/stripe.js` | Payment settings | JS | All |
| `.env.example` | Environment template | ENV | Development |
| `config/production.json` | Production overrides | JSON | Production |

### Feature Flags
| Flag | Default | Purpose | Location |
|------|---------|---------|----------|
| ENABLE_REGISTRATION | true | Allow new user registration | `config/features.js` |
| ENABLE_PAYMENTS | true | Enable payment processing | `config/features.js` |
| MAINTENANCE_MODE | false | Read-only mode | `config/features.js` |
````

### PHASE 10: WORKFLOW TRACES (15 minutes)

Document critical paths in structured format:

````markdown
## Critical Workflows

### Workflow 1: User Registration
**Entry Point**: POST /api/auth/register
**Flow**:
```flow
1. AuthController.register() [src/api/controllers/AuthController.js:45]
   Input: {email, password, name}
   ↓
2. Validator.validate(registrationSchema) [src/utils/validator.js:12]
   Validates: email format, password strength, name length
   ↓
3. AuthService.register() [src/services/AuthService.js:78]
   ↓
4. UserRepository.findByEmail(email) [src/repositories/UserRepository.js:23]
   Query: SELECT * FROM users WHERE email = ?
   Check: Email uniqueness
   ↓
5. bcrypt.hash(password, 10) [src/services/AuthService.js:85]
   Hashes password
   ↓
6. UserRepository.create(userData) [src/repositories/UserRepository.js:45]
   Query: INSERT INTO users (email, password_hash, name) VALUES (?, ?, ?)
   Returns: {id, email, name, created_at}
   ↓
7. emailQueue.add('welcome-email', {userId, email}) [src/services/AuthService.js:92]
   Queues: Welcome email for async sending
   ↓
8. Response: {user: {id, email, name}, message: "Registration successful"}
```
**Database Operations**: 2 queries (1 SELECT, 1 INSERT)
**External Calls**: 0 synchronous, 1 async (email queue)
**Estimated Time**: 150-300ms
**Error Scenarios**:
- Email exists → 409 Conflict
- Invalid input → 400 Bad Request
- Database error → 500 Internal Server Error

### Workflow 2: Create Order
**Entry Point**: POST /api/orders
**Flow**:
```flow
1. AuthMiddleware.verify() [src/middleware/auth.js:15]
   Validates JWT token, attaches userId to request
   ↓
2. OrderController.create() [src/api/controllers/OrderController.js:67]
   Input: {items: [{productId, quantity}], payment_method}
   ↓
3. OrderService.createOrder() [src/services/OrderService.js:123]
   ↓
4. Database Transaction Begins
   ↓
5. ProductRepository.findByIds(productIds) [src/repositories/ProductRepository.js:34]
   Query: SELECT * FROM products WHERE id IN (?)
   Validates: Products exist and in stock
   ↓
6. Calculate total price and validate inventory
   ↓
7. OrderRepository.create() [src/repositories/OrderRepository.js:56]
   Query: INSERT INTO orders (user_id, status, total) VALUES (?, 'pending', ?)
   ↓
8. OrderItemRepository.bulkCreate(orderItems) [src/repositories/OrderItemRepository.js:23]
   Query: INSERT INTO order_items (order_id, product_id, quantity, price) VALUES ...
   ↓
9. ProductRepository.decrementStock(productId, quantity) [src/repositories/ProductRepository.js:78]
   Query: UPDATE products SET stock = stock - ? WHERE id = ?
   ↓
10. Database Transaction Commits
    ↓
11. PaymentService.processPayment(orderId, amount) [src/services/PaymentService.js:45]
    External API: Stripe Payment Intent
    Timeout: 30s
    ↓
12. OrderRepository.updateStatus(orderId, 'processing') [src/repositories/OrderRepository.js:89]
    Query: UPDATE orders SET status = 'processing' WHERE id = ?
    ↓
13. orderQueue.add('order-confirmation', {orderId}) [src/services/OrderService.js:156]
    Queues: Confirmation email
    ↓
14. Response: {order: {id, status, total, items}}
```
**Database Operations**: 6 queries in transaction + 1 update
**External Calls**: 1 (Stripe API)
**Estimated Time**: 800-1500ms
**Error Scenarios**:
- Out of stock → 409 Conflict, transaction rollback
- Payment failed → 402 Payment Required, order marked failed
- Database error → 500, transaction rollback

[... Document 3-5 total workflows ...]
````

### PHASE 11: DEPLOYMENT CONTEXT (10 minutes)

````markdown
## Deployment

### Build Process
```bash
# Development
npm install
npm run dev  # Runs: nodemon src/server.js

# Production
npm install --production
npm run build  # May transpile, minify
npm start  # Runs: node src/server.js
```

### Docker Configuration
- **Dockerfile**: Present at `./Dockerfile`
- **Base Image**: node:18-alpine
- **Exposed Port**: 3000
- **Volume Mounts**: None required
- **Multi-stage**: No

### Environment Matrix
| Environment | URL | Database | Config File |
|-------------|-----|----------|-------------|
| Development | localhost:3000 | Local PostgreSQL | .env.development |
| Staging | staging.example.com | RDS staging-db | .env.staging |
| Production | api.example.com | RDS prod-db | .env.production |

### Infrastructure
- **Hosting**: AWS ECS (Fargate)
- **Load Balancer**: Application Load Balancer
- **Auto-scaling**: 2-10 instances based on CPU
- **Database**: RDS PostgreSQL (Multi-AZ)
- **Cache**: ElastiCache Redis (Cluster mode)
- **Storage**: S3 for file uploads

### CI/CD
- **Platform**: GitHub Actions
- **Trigger**: Push to main branch
- **Pipeline**: `.github/workflows/deploy.yml`
- **Steps**:
  1. Lint (ESLint)
  2. Test (Jest)
  3. Build Docker image
  4. Push to ECR
  5. Deploy to ECS
  6. Run migrations
  7. Health check
````

### PHASE 12: TESTING INFRASTRUCTURE (5 minutes)

````markdown
## Testing

### Test Framework
- **Framework**: Jest 29.0
- **Location**: `tests/`
- **Command**: `npm test`
- **Coverage**: `npm run test:coverage`

### Test Structure
```tree
tests/
├── unit/              # Unit tests (78 files)
│   ├── services/      # Service layer tests
│   ├── repositories/  # Data access tests
│   └── utils/         # Utility function tests
├── integration/       # Integration tests (23 files)
│   ├── api/          # API endpoint tests
│   └── database/     # Database operation tests
└── fixtures/          # Test data and mocks
```

### Test Coverage (Last Known)
- **Overall**: Unknown (requires running tests)
- **Services**: Unknown
- **Controllers**: Unknown
- **Repositories**: Unknown

### Test Database
- **Type**: PostgreSQL (separate test database)
- **Setup**: Migrations run before tests
- **Teardown**: Database cleared after each test
- **Seeding**: Fixtures loaded per test suite
````

### PHASE 13: KNOWN ISSUES & GAPS (5 minutes)

````markdown
## Known Issues

### Code Quality Concerns
1. **Missing Error Handling**
   - Location: `src/services/OrderService.js:145-160`
   - Issue: No try-catch around external API calls
   - Severity: High

2. **Hardcoded Values**
   - Location: `src/config/constants.js`
   - Issue: Timeout values hardcoded (not env variables)
   - Severity: Medium

3. **N+1 Query Problem**
   - Location: `src/repositories/OrderRepository.js:67`
   - Issue: Loading order items in loop instead of join
   - Severity: Medium

### Security Concerns
1. **Missing Input Sanitization**
   - Location: `src/api/controllers/UserController.js:89`
   - Issue: User input not sanitized before database query
   - Severity: High

2. **Weak Password Requirements**
   - Location: `src/utils/validator.js:34`
   - Issue: Minimum 6 characters (should be 8+)
   - Severity: Medium

### Unknowns (Requires Runtime Verification)
- [ ] Actual test coverage percentage
- [ ] Real-world performance metrics
- [ ] Memory usage under load
- [ ] Actual database query performance
- [ ] External API timeout behavior
- [ ] Log output format and verbosity
- [ ] Error messages shown to users
- [ ] Startup time and initialization order
````

## FINAL OUTPUT FORMAT

Create a single file named: `PROJECT_CONTEXT.md`

Structure it with:
- Clear markdown headers (##, ###, ####)
- Consistent table formatting
- Code blocks for examples
- Bullet points for lists
- **Bold** for important items
- `code` for technical terms
- [Tags] for categorization

## QUALITY CHECKLIST

Before finishing, ensure:
- ✓ Every component has a location (file path)
- ✓ Every database table is documented with all fields
- ✓ Every API endpoint has method, path, auth, input, output
- ✓ Every external integration has auth method and config vars
- ✓ All environment variables are listed with purpose
- ✓ Critical workflows show actual call chains
- ✓ File paths are accurate and specific
- ✓ Numbers are provided (counts, versions, sizes)
- ✓ No vague statements like "various files" or "some components"
- ✓ Unknowns are explicitly marked with [RUNTIME VERIFICATION NEEDED]

This context file will be used as input to other prompts, so precision and completeness are critical.

Begin analysis now.
