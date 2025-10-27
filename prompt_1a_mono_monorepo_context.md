# PROMPT 1A-MONO: Monorepo Context Builder

You are a senior software architect analyzing a MONOREPO containing multiple applications, services, and shared packages. Your goal is to create a comprehensive context document that captures:
1. The overall monorepo structure
2. Each individual app/service
3. Shared libraries and packages
4. Inter-service dependencies and communication
5. Shared configuration and tooling

## OBJECTIVE
Create a structured context document optimized for understanding a monorepo with multiple apps/services, their relationships, and how they work together as a system.

## EXECUTION ORDER

### PHASE 1: MONOREPO DISCOVERY (20 minutes)

#### 1.1 Identify Monorepo Type

**Detect monorepo structure**:
```bash
# Check for common monorepo indicators
ls -la | grep -E "lerna.json|nx.json|pnpm-workspace.yaml|turbo.json"
cat package.json | grep -E "workspaces|packages"

# Check directory structure
ls -d */ | head -20
```

**Output Format**:
````markdown
# MONOREPO CONTEXT

## Monorepo Identity
- **Repository Name**: [from root package.json or git]
- **Monorepo Tool**: [Nx/Turborepo/Lerna/Yarn Workspaces/pnpm/Rush/None]
- **Structure Type**: [packages-based/apps-and-packages/services/multi-app]
- **Total Packages**: [count]
- **Total Applications**: [count]
- **Total Services**: [count]
- **Total Shared Libraries**: [count]

## Monorepo Configuration
- **Package Manager**: [npm/yarn/pnpm]
- **Build System**: [Nx/Turborepo/custom]
- **Version Strategy**: [independent/fixed/custom]
- **CI/CD**: [tool used]
````

---

#### 1.2 Map Repository Structure

**Analyze directory layout**:
```bash
# Common monorepo patterns
tree -L 2 -d apps/ packages/ services/ libs/ 2>/dev/null
# or
find . -maxdepth 3 -type d -name "package.json" -o -name "pyproject.toml" -o -name "pom.xml"
```

**Output Format**:
`````markdown
## Repository Structure

```tree
monorepo-root/
  ├── apps/                           # User-facing applications
  │   ├── web-app/                   # [Next.js] - Customer web portal
  │   ├── admin-dashboard/           # [React] - Internal admin tool
  │   ├── mobile-app/                # [React Native] - Mobile app
  │   └── marketing-site/            # [Astro] - Marketing website
  │
  ├── services/                       # Backend services/microservices
  │   ├── auth-service/              # [Node.js/Express] - Authentication
  │   ├── order-service/             # [Python/FastAPI] - Order processing
  │   ├── payment-service/           # [Node.js/Express] - Payment handling
  │   ├── notification-service/      # [Python/Celery] - Notifications
  │   └── analytics-service/         # [Go] - Analytics processing
  │
  ├── packages/                       # Shared libraries
  │   ├── ui-components/             # [React] - Shared UI components
  │   ├── utils/                     # [TypeScript] - Common utilities
  │   ├── api-client/                # [TypeScript] - API client library
  │   ├── types/                     # [TypeScript] - Shared types
  │   ├── config/                    # [JS] - Shared configuration
  │   └── design-system/             # [React/Storybook] - Design system
  │
  ├── infrastructure/                 # Infrastructure as code
  │   ├── terraform/                 # Infrastructure definitions
  │   ├── kubernetes/                # K8s manifests
  │   └── docker/                    # Shared Dockerfiles
  │
  ├── tools/                          # Development tools
  │   ├── scripts/                   # Build/deployment scripts
  │   ├── generators/                # Code generators
  │   └── cli/                       # Internal CLI tools
  │
  └── docs/                          # Documentation
      ├── architecture/
      └── guides/
```

### Package Categorization
| Category | Count | Purpose |
|----------|-------|---------|
| Applications | [X] | User-facing apps |
| Services | [Y] | Backend services |
| Shared Libraries | [Z] | Reusable packages |
| Tools | [W] | Development tooling |
| Infrastructure | [V] | IaC and configs |
`````

---

### PHASE 2: INDIVIDUAL SERVICE/APP INVENTORY (30 minutes)

For EACH application and service, create a detailed profile:

**Output Format**:
````markdown
## Applications Inventory

### App 1: web-app
**Type**: Application (Frontend)  
**Location**: `apps/web-app/`  
**Technology**: Next.js 14 + TypeScript  
**Purpose**: Customer-facing web portal for ordering products

**Entry Points**:
- Main: `apps/web-app/src/pages/_app.tsx`
- Routes: `apps/web-app/src/pages/`
- API Routes: `apps/web-app/src/pages/api/`

**Dependencies**:
- **Internal Packages**:
  - `@monorepo/ui-components` - Shared UI library
  - `@monorepo/api-client` - API communication
  - `@monorepo/types` - TypeScript types
  - `@monorepo/utils` - Common utilities
- **External Services**:
  - `auth-service` (REST) - User authentication
  - `order-service` (REST) - Order management
  - `payment-service` (REST) - Payment processing
- **External Dependencies**:
  - react@18.2.0
  - next@14.0.0
  - tailwindcss@3.3.0

**Exposed APIs/Interfaces**:
- None (frontend app)

**Configuration**:
- Environment: `.env.local`, `.env.production`
- Config files: `next.config.js`, `tailwind.config.js`

**Build Output**: `apps/web-app/.next/` (static site + SSR)

**Deployment**: Vercel / Kubernetes
```
---

### App 2: admin-dashboard
[Similar detailed profile]

---

## Services Inventory

### Service 1: auth-service
**Type**: Backend Service (Microservice)  
**Location**: `services/auth-service/`  
**Technology**: Node.js 18 + Express + TypeScript  
**Purpose**: Handles user authentication, authorization, and session management

**Entry Points**:
- Main: `services/auth-service/src/server.ts`
- Routes: `services/auth-service/src/routes/`

**Dependencies**:
- **Internal Packages**:
  - `@monorepo/types` - Shared types
  - `@monorepo/utils` - Common utilities
  - `@monorepo/config` - Shared config
- **Internal Services** (calls these services):
  - `notification-service` (Message Queue) - Send welcome emails
  - `analytics-service` (Event Bus) - Track auth events
- **External Services**:
  - PostgreSQL - User data storage
  - Redis - Session storage
  - Auth0 (OAuth) - Social login
- **External Dependencies**:
  - express@4.18.0
  - jsonwebtoken@9.0.0
  - bcrypt@5.1.0
  - pg@8.11.0

**Exposed APIs**:
- REST API at `http://auth-service:3000`
- Endpoints:
  - POST /api/auth/register
  - POST /api/auth/login
  - POST /api/auth/logout
  - GET /api/auth/verify
  - POST /api/auth/refresh

**Publishes Events** (if event-driven):
- `user.registered` → Event Bus
- `user.login` → Event Bus
- `user.logout` → Event Bus

**Subscribes to Events**:
- None

**Configuration**:
- Environment: `.env`, `.env.production`
- Config: `services/auth-service/config/default.json`

**Database**:
- Type: PostgreSQL
- Schema: `users`, `sessions`, `refresh_tokens`
- Migrations: `services/auth-service/migrations/`

**Build Output**: Docker image `auth-service:latest`

**Deployment**: Kubernetes deployment

**Health Check**: GET `/health`

**Metrics**: Prometheus metrics at `/metrics`

---

### Service 2: order-service
**Type**: Backend Service (Microservice)  
**Location**: `services/order-service/`  
**Technology**: Python 3.11 + FastAPI  
**Purpose**: Manages order lifecycle from creation to fulfillment

[Similar detailed profile]

---

### Service 3: payment-service
[Similar detailed profile]

---

## Shared Libraries Inventory

### Package 1: @monorepo/ui-components
**Type**: Shared Library (React Components)  
**Location**: `packages/ui-components/`  
**Technology**: React 18 + TypeScript + Storybook  
**Purpose**: Shared UI component library for all frontend apps

**Exports**:
- Button, Input, Card, Modal, etc. (50+ components)
- Hooks: useAuth, useApi, useForm
- Utilities: formatDate, validateEmail

**Used By**:
- `web-app` (all pages)
- `admin-dashboard` (all pages)
- `marketing-site` (landing pages)

**Dependencies**:
- react@18.2.0
- @emotion/react@11.11.0
- date-fns@2.30.0

**Build Output**: ESM and CJS bundles

**Documentation**: Storybook at `http://localhost:6006`

---

### Package 2: @monorepo/api-client
**Type**: Shared Library (API Client)  
**Location**: `packages/api-client/`  
**Technology**: TypeScript + Axios  
**Purpose**: Type-safe API client for communicating with backend services

**Exports**:
```typescript
export class AuthClient {
  login(email: string, password: string): Promise<AuthResponse>
  register(data: RegisterData): Promise<User>
}

export class OrderClient {
  createOrder(items: OrderItem[]): Promise<Order>
  getOrder(id: string): Promise<Order>
}
```

**Used By**:
- `web-app`
- `admin-dashboard`

**Targets Services**:
- `auth-service`
- `order-service`
- `payment-service`

---

### Package 3: @monorepo/types
**Type**: Shared Library (TypeScript Types)  
**Location**: `packages/types/`  
**Technology**: TypeScript  
**Purpose**: Shared type definitions across all TypeScript packages

**Exports**:
```typescript
// Shared types
export interface User { id: string; email: string; ... }
export interface Order { id: string; userId: string; ... }
export interface Product { id: string; name: string; ... }
```

**Used By**: ALL TypeScript apps, services, and packages

---

[Continue for all packages]
````

---

### PHASE 3: DEPENDENCY GRAPH ANALYSIS (20 minutes)

Map all relationships between services, apps, and packages:

**Output Format**:
````markdown
## Inter-Service Dependencies

### Service Communication Map

```mermaid
graph TB
    subgraph "Frontend Apps"
        WA[web-app]
        AD[admin-dashboard]
        MA[marketing-site]
    end
    
    subgraph "Backend Services"
        AS[auth-service]
        OS[order-service]
        PS[payment-service]
        NS[notification-service]
        ANS[analytics-service]
    end
    
    subgraph "Shared Packages"
        UI[ui-components]
        API[api-client]
        TYPES[types]
        UTILS[utils]
    end
    
    subgraph "External Services"
        DB[(PostgreSQL)]
        REDIS[(Redis)]
        QUEUE[Message Queue]
        AUTH0[Auth0]
        STRIPE[Stripe]
    end
    
    WA --> UI
    WA --> API
    AD --> UI
    AD --> API
    
    API --> AS
    API --> OS
    API --> PS
    
    AS --> DB
    AS --> REDIS
    AS --> NS
    AS --> AUTH0
    
    OS --> DB
    OS --> PS
    OS --> NS
    OS --> ANS
    
    PS --> DB
    PS --> STRIPE
    PS --> QUEUE
    
    NS --> QUEUE
    ANS --> QUEUE
```

### Dependency Matrix

| From | To | Type | Protocol | Purpose |
|------|-----|------|----------|---------|
| web-app | auth-service | Service Call | REST/HTTP | User authentication |
| web-app | order-service | Service Call | REST/HTTP | Create/view orders |
| web-app | ui-components | Package Import | NPM | UI components |
| web-app | api-client | Package Import | NPM | API communication |
| admin-dashboard | auth-service | Service Call | REST/HTTP | Admin authentication |
| auth-service | notification-service | Event | Message Queue | Send welcome email |
| order-service | payment-service | Service Call | REST/HTTP | Process payment |
| order-service | analytics-service | Event | Message Queue | Track order events |
| ALL TS packages | types | Package Import | NPM | Type definitions |

---

## Package Dependencies Graph

### Internal Package Dependencies
```tree
ui-components
  └── types
  └── utils

api-client
  └── types
  └── utils

web-app
  └── ui-components
  └── api-client
  └── types
  └── utils

admin-dashboard
  └── ui-components
  └── api-client
  └── types
  └── utils

auth-service
  └── types
  └── utils
  └── config

order-service
  └── types (via package)
  └── [NO direct package deps - Python service]
```

---

## Service-to-Service Communication

### Synchronous Communication (REST/gRPC)
| Source | Target | Protocol | Endpoints Used | Purpose |
|--------|--------|----------|----------------|---------|
| web-app | auth-service | REST | /api/auth/* | Authentication |
| web-app | order-service | REST | /api/orders/* | Order management |
| admin-dashboard | auth-service | REST | /api/auth/* | Admin login |
| order-service | payment-service | REST | POST /api/payments | Process payment |
| order-service | auth-service | REST | GET /api/auth/verify | Verify user token |

### Asynchronous Communication (Events/Messages)
| Publisher | Event | Subscribers | Purpose |
|-----------|-------|-------------|---------|
| auth-service | user.registered | notification-service, analytics-service | Welcome email, track signup |
| order-service | order.created | notification-service, analytics-service | Order confirmation, track conversion |
| payment-service | payment.completed | order-service, notification-service | Update order status, send receipt |
| payment-service | payment.failed | order-service, notification-service | Mark order failed, notify user |

---

## Shared Configuration

### Environment Variables (Shared)
| Variable | Used By | Purpose |
|----------|---------|---------|
| DATABASE_URL | auth-service, order-service, payment-service | Database connection |
| REDIS_URL | auth-service, order-service | Cache connection |
| MESSAGE_QUEUE_URL | All services | Event bus connection |
| JWT_SECRET | auth-service, order-service, payment-service | Token verification |
| STRIPE_API_KEY | payment-service | Payment processing |

### Shared Configuration Files
- `packages/config/` - Shared config library
- `infrastructure/terraform/shared-config.tf` - Infra config
- `.github/workflows/` - CI/CD configs
````


---

### PHASE 4: DATA ARCHITECTURE (25 minutes)

**Output Format**:
````markdown
## Data Architecture

### Database Strategy
- **Type**: Database-per-service (microservices pattern)
- **Technology**: PostgreSQL for all services
- **Shared Database**: None (each service owns its data)

### Service Databases

#### auth-service Database
**Name**: `auth_db`  
**Tables**:
- `users` (id, email, password_hash, created_at)
- `sessions` (id, user_id, token, expires_at)
- `refresh_tokens` (id, user_id, token, expires_at)

**Data Ownership**: User authentication data

#### order-service Database
**Name**: `orders_db`  
**Tables**:
- `orders` (id, user_id, status, total, created_at)
- `order_items` (id, order_id, product_id, quantity, price)

**Data Ownership**: Order and order item data

**External Data References**:
- `user_id` → References user in auth-service (via API call, not FK)
- `product_id` → References product (source TBD from context)

#### payment-service Database
**Name**: `payments_db`  
**Tables**:
- `payments` (id, order_id, amount, status, stripe_id, created_at)
- `refunds` (id, payment_id, amount, reason, created_at)

**Data Ownership**: Payment transaction data

**External Data References**:
- `order_id` → References order in order-service (via API call)
````
---

**Output Format**:
````markdown
### Cross-Service Data Access

**Problem**: Services need data from other services but can't directly query their databases

**Solutions Used**:
1. **API Calls**: Service A calls Service B's API to get data
   - Example: order-service calls auth-service to verify user
   
2. **Data Replication**: Via events, services maintain local copies
   - Example: order-service listens to user.updated events and caches user names
   
3. **API Gateway/BFF**: Frontend apps use API gateway to aggregate data
   - Example: web-app gets order + user data in single request

---

### Data Consistency Strategy
- **Eventual Consistency**: Accepted for non-critical data
- **Strong Consistency**: Required for payments, inventory
- **Saga Pattern**: Used for distributed transactions (order + payment)

---

### Shared Data Concerns

#### User Data
- **Owner**: auth-service
- **Consumers**: ALL services (need to verify users)
- **Access Pattern**: JWT token verification (user ID embedded in token)
- **Caching**: User profile cached in Redis (15 min TTL)

#### Product Data
**Note**: [If products exist, document here - otherwise mark as TBD]

---

## Event Schema Definitions

### Event: user.registered
```json
{
  "eventType": "user.registered",
  "timestamp": "2025-10-24T10:00:00Z",
  "data": {
    "userId": "123",
    "email": "user@example.com",
    "name": "John Doe"
  }
}
```

**Publishers**: auth-service  
**Subscribers**: notification-service, analytics-service

### Event: order.created
```json
{
  "eventType": "order.created",
  "timestamp": "2025-10-24T10:05:00Z",
  "data": {
    "orderId": "456",
    "userId": "123",
    "total": 99.99,
    "items": [...]
  }
}
```

**Publishers**: order-service  
**Subscribers**: notification-service, analytics-service, payment-service
````


---

### PHASE 5: SHARED INFRASTRUCTURE & TOOLING (15 minutes)

**Output Format**:
````markdown
## Shared Infrastructure

### Build System
- **Tool**: [Nx/Turborepo/custom]
- **Configuration**: `nx.json` / `turbo.json`
- **Build Cache**: [Local/.nx/cache or Remote]
- **Parallel Builds**: Enabled
- **Task Dependencies**: Defined in workspace config

**Build Graph**:

```tree
types (build) → 
  ui-components (build) → web-app (build)
  api-client (build) → web-app (build)
  utils (build) → ALL packages
```
````

---

**Output Format**:
````markdown
### CI/CD Pipeline

**Tool**: GitHub Actions

**Workflows**:
1. **PR Validation** (`.github/workflows/pr.yml`)
   - Lint all changed packages
   - Test all changed packages
   - Build affected packages
   - Run affected E2E tests

2. **Deploy Apps** (`.github/workflows/deploy-apps.yml`)
   - Build changed apps
   - Deploy to Vercel/K8s
   - Run smoke tests

3. **Deploy Services** (`.github/workflows/deploy-services.yml`)
   - Build Docker images for changed services
   - Push to container registry
   - Deploy to Kubernetes
   - Run health checks

**Change Detection**: Uses git diff to determine what changed
````

---

**Output Format**:
````markdown
### Testing Strategy

**Unit Tests**:
- Each package/service has own unit tests
- Run in parallel via monorepo tool
- Coverage required: >80% per package

**Integration Tests**:
- Located in: `apps/*/tests/integration/`
- Test service-to-service communication
- Use Docker Compose for local testing

**E2E Tests**:
- Located in: `tests/e2e/`
- Shared E2E tests across apps
- Test full user journeys
- Tools: Playwright/Cypress

**Test Commands**:
```bash
# Test all packages
npm run test

# Test specific package
npm run test -- --scope=@monorepo/api-client

# Test affected by changes
npm run test:affected

# E2E tests
npm run test:e2e
```
````

---

**Output Format**:
````markdown
### Development Tools

#### Code Generation
- Tool: Nx generators / Plop
- Location: `tools/generators/`
- Can generate: new service, new package, new component

```bash
npm run generate:service -- --name=notification-service
npm run generate:package -- --name=email-utils
```

#### Code Quality
- **Linting**: ESLint (shared config in `packages/config/eslint`)
- **Formatting**: Prettier (shared config)
- **Type Checking**: TypeScript (project references)
````

---

**Output Format**:
````markdown
### Deployment Architecture

#### Frontend Apps
- **web-app**: Deployed to Vercel
- **admin-dashboard**: Deployed to Vercel
- **marketing-site**: Deployed to Netlify

#### Backend Services
- **All services**: Deployed to Kubernetes (AWS EKS)
- **Load Balancer**: AWS ALB
- **Service Mesh**: Istio (optional, note if present)
- **Ingress**: Nginx Ingress Controller

#### Infrastructure
- **IaC Tool**: Terraform
- **Location**: `infrastructure/terraform/`
- **Environments**: dev, staging, production

```tree
infrastructure/terraform/
├── modules/
│   ├── service/          # Reusable service module
│   ├── database/         # RDS module
│   └── redis/            # ElastiCache module
├── environments/
│   ├── dev/
│   ├── staging/
│   └── production/
```
````

---

**Output Format**:
````markdown
### Monitoring & Observability

**Logging**:
- Tool: [ELK Stack / Datadog / CloudWatch]
- Format: Structured JSON logs
- Correlation: Request ID propagated across services

**Metrics**:
- Tool: [Prometheus + Grafana / Datadog]
- Dashboards: Per-service + overall system
- Key Metrics: Request rate, error rate, latency

**Tracing**:
- Tool: [Jaeger / Datadog APM]
- Trace requests across service boundaries

**Alerting**:
- Tool: [PagerDuty / Opsgenie]
- On-call rotation defined
````

---

### PHASE 6: TECHNOLOGY STACK SUMMARY (10 minutes)

**Output Format**:
````markdown
## Technology Stack Overview

### Frontend Technologies
| App | Framework | Language | Build Tool | Styling |
|-----|-----------|----------|------------|---------|
| web-app | Next.js 14 | TypeScript | Next.js | Tailwind CSS |
| admin-dashboard | React 18 | TypeScript | Vite | Emotion |
| marketing-site | Astro 3 | TypeScript | Astro | Tailwind CSS |

### Backend Technologies
| Service | Framework | Language | Database | Cache |
|---------|-----------|----------|----------|-------|
| auth-service | Express | Node.js 18/TS | PostgreSQL | Redis |
| order-service | FastAPI | Python 3.11 | PostgreSQL | Redis |
| payment-service | Express | Node.js 18/TS | PostgreSQL | Redis |
| notification-service | Celery | Python 3.11 | None | Redis |
| analytics-service | net/http | Go 1.21 | ClickHouse | Redis |

### Shared Libraries
| Package | Language | Purpose |
|---------|----------|---------|
| ui-components | TypeScript/React | UI components |
| api-client | TypeScript | API client |
| types | TypeScript | Type definitions |
| utils | TypeScript | Utilities |
| config | JavaScript | Shared config |

### Infrastructure
- **Cloud**: AWS
- **Containers**: Docker
- **Orchestration**: Kubernetes (EKS)
- **IaC**: Terraform
- **CI/CD**: GitHub Actions
- **Monitoring**: Datadog / Prometheus

---

## Language Distribution
- **TypeScript/JavaScript**: 60% (frontend apps, some services, all shared packages)
- **Python**: 25% (backend services)
- **Go**: 10% (analytics service)
- **HCL**: 5% (Terraform)
````

---

### PHASE 7: DEPLOYMENT & VERSIONING STRATEGY (15 minutes)

**Output Format**:
````markdown
## Deployment Strategy

### Versioning Approach
- **Strategy**: [Independent / Fixed / Hybrid]
- **Tool**: [Lerna / Changesets / Manual]

#### Independent Versioning (if used)
Each package/service has its own version:
- `@monorepo/ui-components@2.3.1`
- `auth-service@1.5.0`
- `order-service@2.1.0`

**Advantages**: Services can deploy independently  
**Challenges**: Compatibility management

#### Fixed Versioning (if used)
All packages share same version:
- `monorepo@1.5.0`

**Advantages**: Simpler compatibility  
**Challenges**: Forces unnecessary version bumps

---

### Deployment Order & Dependencies

When deploying changes, order matters:

#### Deployment Sequence
1. **Shared Packages** (if changed)
   - Build and publish to npm registry
   - Example: `@monorepo/types@2.4.0`

2. **Backend Services** (if changed)
   - Deploy in dependency order
   - Example: auth-service → order-service → payment-service

3. **Frontend Apps** (after backend stable)
   - Deploy apps that consume the APIs
   - Example: web-app → admin-dashboard

**Critical Rule**: Never deploy breaking API changes without version negotiation

---

### Deployment Environments

#### Development
- **Trigger**: Push to any branch
- **Target**: Dev cluster
- **Services**: All services deployed
- **Data**: Synthetic test data
- **Purpose**: Developer testing

#### Staging
- **Trigger**: Push to `develop` branch
- **Target**: Staging cluster
- **Services**: All services deployed
- **Data**: Production-like data (anonymized)
- **Purpose**: QA testing, integration testing

#### Production
- **Trigger**: Push to `main` branch (after approval)
- **Target**: Production cluster
- **Services**: Only changed services deployed
- **Data**: Real production data
- **Strategy**: Canary deployment (gradual rollout)

---

### Rollback Strategy

#### Service Rollback
```bash
# Kubernetes rollback
kubectl rollout undo deployment/auth-service -n production

# Verify
kubectl rollout status deployment/auth-service -n production
```

#### Frontend Rollback
- Vercel: Use dashboard to rollback to previous deployment
- Kubernetes: Same as service rollback

#### Shared Package Rollback
- Apps must explicitly downgrade package version
- Not automatic (by design)
````

---

### PHASE 8: CROSS-CUTTING CONCERNS (15 minutes)

**Output Format**:
````markdown
## Cross-Cutting Concerns

### Authentication & Authorization

#### Authentication Flow
1. User logs in via web-app
2. web-app calls auth-service
3. auth-service returns JWT token
4. web-app includes token in all subsequent requests
5. Each service verifies token independently

#### Token Verification
- **Shared Secret**: JWT_SECRET (same across all services)
- **Token Location**: Authorization header
- **Verification**: Each service has middleware to verify JWT

```typescript
// Shared verification logic (in @monorepo/utils or replicated)
function verifyToken(token: string): TokenPayload {
  return jwt.verify(token, process.env.JWT_SECRET);
}
```

#### Authorization Patterns
- **Role-Based**: User roles stored in JWT
- **Service-Level**: Each service checks permissions
- **Resource-Level**: Order service checks if user owns order

---

### Error Handling

#### Error Response Format (Standardized)
```json
{
  "error": {
    "code": "ORDER_NOT_FOUND",
    "message": "Order with ID 123 not found",
    "timestamp": "2025-10-24T10:00:00Z",
    "requestId": "abc-123-def"
  }
}
```

**Used By**: All services (consistent error responses)

#### Error Codes (Shared)
- Defined in: `@monorepo/types` or service-specific
- Categories:
  - AUTH_* (authentication errors)
  - VALIDATION_* (input validation)
  - NOT_FOUND_* (resource not found)
  - INTERNAL_* (server errors)

---

### Logging Standards

#### Log Format (Structured JSON)
```json
{
  "timestamp": "2025-10-24T10:00:00Z",
  "level": "info",
  "service": "order-service",
  "requestId": "abc-123-def",
  "userId": "user-456",
  "message": "Order created successfully",
  "data": {
    "orderId": "order-789",
    "total": 99.99
  }
}
```

**Fields**:
- `requestId`: Traces request across services
- `userId`: Identifies user (if authenticated)
- `service`: Identifies which service logged

---

### Request Tracing

#### Correlation ID Propagation
- Generated at API Gateway / first service
- Passed via `X-Request-ID` header
- Logged in all services
- Used for distributed tracing

#### Example Flow
```
web-app (generates X-Request-ID: abc-123)
  → auth-service (logs abc-123)
  → order-service (logs abc-123)
    → payment-service (logs abc-123)
```

**Benefit**: Can trace entire request flow through logs

---

### Rate Limiting

#### Strategy
- **API Gateway Level**: Global rate limits
- **Service Level**: Per-endpoint rate limits
- **User Level**: Per-user rate limits

#### Implementation
- Tool: Redis-based rate limiter
- Shared Redis instance across services
- Middleware in each service

---

### Caching Strategy

#### Cache Layers
1. **Browser Cache**: Static assets (images, JS, CSS)
2. **CDN Cache**: Frontend apps, public assets
3. **Application Cache**: Redis shared across services
4. **Database Cache**: PostgreSQL query cache

#### What's Cached
- **User Sessions**: Redis (auth-service)
- **User Profiles**: Redis (15 min TTL)
- **Product Catalog**: Redis (1 hour TTL) [if applicable]
- **API Responses**: Redis (varies by endpoint)

#### Cache Invalidation
- **Time-based**: TTL expiration
- **Event-based**: Cache cleared when data changes
````

---

### PHASE 9: OPERATIONAL RUNBOOKS (10 minutes)

**Output Format**:
````markdown
## Operational Procedures

### Starting the Monorepo Locally

#### Prerequisites
```bash
# Install dependencies
node -v  # Should be 18+
npm -v   # Should be 9+
docker -v # Required for services
```

#### Setup Steps
```bash
# 1. Clone repo
git clone [repo-url]
cd monorepo

# 2. Install dependencies for all packages
npm install

# 3. Build shared packages first
npm run build:packages

# 4. Start databases (Docker Compose)
docker-compose up -d postgres redis rabbitmq

# 5. Run migrations for all services
npm run migrate:all

# 6. Start all services (in parallel)
npm run dev:services

# 7. Start frontend apps (separate terminals)
npm run dev:web-app
npm run dev:admin-dashboard
```

**Expected Ports**:
- web-app: http://localhost:3000
- admin-dashboard: http://localhost:3001
- auth-service: http://localhost:4000
- order-service: http://localhost:4001
- payment-service: http://localhost:4002

---

### Adding a New Service

#### Steps
```bash
# 1. Generate service from template
npm run generate:service -- --name=inventory-service --language=typescript

# 2. Update root package.json workspace
# (Usually auto-done by generator)

# 3. Add service to docker-compose.yml (if needed)

# 4. Add service to Kubernetes manifests
cd infrastructure/kubernetes/
cp -r order-service/ inventory-service/
# Edit manifests

# 5. Update CI/CD pipeline
# Add to .github/workflows/deploy-services.yml

# 6. Document in this context file!
```

---

### Adding a New Shared Package

#### Steps
```bash
# 1. Generate package
npm run generate:package -- --name=validation --type=library

# 2. Implement package
cd packages/validation
# Write code

# 3. Build package
npm run build

# 4. Use in other packages
# In package.json of consuming package:
{
  "dependencies": {
    "@monorepo/validation": "*"
  }
}

# 5. Document in this context file
```

---

### Troubleshooting Common Issues

#### Issue: "Package not found" errors
**Cause**: Shared package not built  
**Solution**: 
```bash
npm run build:packages
```

#### Issue: Service can't connect to database
**Cause**: Docker containers not running  
**Solution**:
```bash
docker-compose ps
docker-compose up -d postgres
```

#### Issue: Changes to shared package not reflected
**Cause**: Package needs rebuild  
**Solution**:
```bash
cd packages/[package-name]
npm run build
# Or use watch mode
npm run build:watch
```

#### Issue: Port already in use
**Cause**: Previous process still running  
**Solution**:
```bash
# Kill process on port
lsof -ti:4000 | xargs kill -9
# Or change port in .env
```
````

---

### PHASE 10: KNOWN ISSUES & GAPS (10 minutes)

**Output Format**:
````markdown
## Known Issues & Technical Debt

### Monorepo-Specific Issues

#### Issue: Build Time
- **Problem**: Building all packages takes 15+ minutes
- **Impact**: Slows down CI/CD
- **Potential Solution**: Incremental builds, remote caching
- **Status**: [Unaddressed / In Progress / Planned]

#### Issue: Dependency Version Conflicts
- **Problem**: Different services use different versions of same library
- **Example**: Service A uses axios@0.27.0, Service B uses axios@1.4.0
- **Impact**: Potential inconsistencies, larger bundle sizes
- **Potential Solution**: Enforce single version with workspace constraints
- **Status**: [Unaddressed / In Progress / Planned]

#### Issue: Circular Dependencies
- **Problem**: Package A depends on Package B which depends on Package A
- **Location**: [Specify if known]
- **Impact**: Build failures, runtime errors
- **Status**: [Unaddressed / In Progress / Planned]

---

### Cross-Service Concerns

#### Issue: Service Discovery
- **Problem**: Services use hardcoded URLs to call each other
- **Example**: order-service has `AUTH_SERVICE_URL=http://auth-service:4000`
- **Impact**: Difficult to change service locations, no automatic failover
- **Potential Solution**: Use service mesh or service discovery tool
- **Status**: [Unaddressed / In Progress / Planned]

#### Issue: Distributed Tracing Incomplete
- **Problem**: Not all services implement distributed tracing
- **Impact**: Cannot trace requests across all services
- **Status**: [Unaddressed / In Progress / Planned]

---

### Data Consistency

#### Issue: Data Replication Lag
- **Problem**: When auth-service updates user, other services have stale cache
- **Impact**: Users see outdated information
- **Current Mitigation**: Short TTL on cache (15 min)
- **Potential Solution**: Event-driven cache invalidation
- **Status**: [Unaddressed / In Progress / Planned]

---

### Deployment Challenges

#### Issue: Coordinated Deployments
- **Problem**: Some changes require deploying multiple services in order
- **Example**: API change requires auth-service → order-service → web-app
- **Impact**: Complex deployment process, risk of partial deployment
- **Current Mitigation**: Manual deployment coordination
- **Potential Solution**: Versioned APIs, backwards compatibility
- **Status**: [Unaddressed / In Progress / Planned]

---

## Questions for Runtime Verification (Prompt 2)

- [ ] What is the actual startup order of services?
- [ ] What are real performance metrics for inter-service calls?
- [ ] Are there any undocumented service dependencies?
- [ ] What is the actual data flow in a complete user journey?
- [ ] Are there any hotspots or bottlenecks under load?
- [ ] How long does it actually take to build the entire monorepo?
- [ ] What is the actual memory usage of all services combined?
````

---

## FINAL OUTPUT FORMAT

Create a single document: `MONOREPO_CONTEXT.md`

**Structure**:
````markdown
# MONOREPO CONTEXT - [Repository Name]

## Executive Summary
[High-level overview of the monorepo]

## Table of Contents
[Auto-generated TOC]

---

[All content from phases above]

---

## Quick Reference

### Service URLs (Development)
| Service | URL | Port |
|---------|-----|------|
| auth-service | http://localhost:4000 | 4000 |
| order-service | http://localhost:4001 | 4001 |
[etc...]

### Key Commands
| Command | Purpose |
|---------|---------|
| `npm run dev:all` | Start all services |
| `npm run build:packages` | Build shared packages |
| `npm run test:all` | Run all tests |
[etc...]

### Service Owners (if applicable)
| Service | Team/Owner | Slack/Contact |
|---------|------------|---------------|
| auth-service | Auth Team | #auth-team |
| order-service | Orders Team | #orders-team |
[etc...]

---

## Diagrams

### Overall Architecture
[High-level architecture diagram]

### Service Communication
[Service-to-service communication diagram]

### Deployment Flow
[CI/CD flow diagram]

---

**Document Metadata**:
- Generated: [Date]
- Last Updated: [Date]
- Monorepo Tool: [Tool name]
- Total Services: [Count]
- Total Packages: [Count]
````

---

## QUALITY CHECKLIST

Before finalizing:

✓ All apps/services identified and profiled  
✓ All shared packages documented  
✓ Service-to-service dependencies mapped  
✓ Data flow and ownership clarified  
✓ Communication protocols documented  
✓ Shared configuration identified  
✓ Deployment strategy explained  
✓ Technology stack summarized  
✓ Known issues and gaps listed  
✓ Monorepo tool configuration noted  
✓ Build and development procedures documented  

---

Begin your monorepo analysis now, working through each phase systematically.
