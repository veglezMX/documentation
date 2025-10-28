# Task 07: Configuration and Security

## Prerequisites
- Read: `shared_instructions.md`
- **REQUIRED**: Output from Task 03 (Dependencies), Task 04 (Architecture)
- Access to config files and .env examples

## Time Estimate
10 minutes

## Objective
Document all environment variables, configuration files, security measures, and external integrations.

## Dependencies
- **GENERATES**: Configuration documentation, security measures, integration specs
- **CONSUMES**: Task 03 (dependencies), Task 04 (infrastructure layer)

## Instructions

### Step 1: Locate Configuration Files
Find:
- `.env.example` or `.env.template`
- Config files in `config/` directory (from Task 02)
- Docker environment files
- CI/CD configuration variables

### Step 2: Extract Environment Variables
For each variable, document:
- **Variable Name**
- **Type**: string, number, boolean, URL
- **Required**: Yes/No/Optional
- **Default**: Default value if any
- **Purpose**: What it configures
- **Example**: Sample value (non-sensitive)

### Step 3: Document External Integrations
From dependencies (Task 03) and code, identify:
- **Service Name**: Stripe, AWS S3, SendGrid
- **Purpose**: What it's used for
- **Authentication**: API key, OAuth, AWS credentials
- **Configuration Variables**: Related env vars
- **Endpoints**: Base URLs

### Step 4: Identify Security Measures
Document implemented security:
- Password hashing algorithm
- JWT configuration
- Rate limiting
- CORS settings
- Input validation
- SQL injection prevention
- XSS protection

### Step 5: Map Secrets Management
Identify how secrets are managed:
- Local: `.env` files
- Production: AWS Secrets Manager, HashiCorp Vault, etc.
- CI/CD: GitHub Secrets, GitLab Variables

## Output Format

```markdown
## Configuration

### Environment Variables

#### Core Application
| Variable | Type | Required | Default | Purpose | Example |
|----------|------|----------|---------|---------|---------|
| NODE_ENV | string | Yes | development | Environment name | production |
| PORT | number | No | 3000 | Server port | 8080 |
| API_URL | URL | Yes | - | Public API URL | https://api.example.com |
| LOG_LEVEL | string | No | info | Logging verbosity | debug |

#### Database
| Variable | Type | Required | Default | Purpose | Example |
|----------|------|----------|---------|---------|---------|
| DATABASE_URL | URL | Yes | - | PostgreSQL connection string | postgres://user:pass@host:5432/db |
| DB_POOL_MAX | number | No | 20 | Max connection pool size | 50 |
| DB_POOL_MIN | number | No | 5 | Min connection pool size | 10 |

#### Authentication
| Variable | Type | Required | Default | Purpose | Example |
|----------|------|----------|---------|---------|---------|
| JWT_SECRET | string | Yes | - | JWT signing secret | random-32-char-string |
| JWT_EXPIRES_IN | string | No | 24h | JWT token lifetime | 7d |
| BCRYPT_ROUNDS | number | No | 10 | Password hash rounds | 12 |

#### External Services
| Variable | Type | Required | Default | Purpose | Example |
|----------|------|----------|---------|---------|---------|
| REDIS_URL | URL | No | - | Redis connection | redis://localhost:6379 |
| STRIPE_SECRET_KEY | string | Yes | - | Stripe API key | sk_test_... |
| AWS_ACCESS_KEY_ID | string | Yes | - | AWS credentials | AKIA... |
| SENDGRID_API_KEY | string | Yes | - | Email API key | SG.... |

### External Integrations

#### Stripe (Payment Processing)
- **Purpose**: Process credit card payments
- **Authentication**: API Secret Key
- **Configuration**:
  - `STRIPE_SECRET_KEY`: Secret key (sk_live_...)
  - `STRIPE_WEBHOOK_SECRET`: Webhook signing secret
- **Endpoints**: https://api.stripe.com/v1
- **Documentation**: https://stripe.com/docs/api
- **Error Handling**: Webhook for async payment confirmations
- **Test Mode**: Use sk_test_... keys for development

#### AWS S3 (File Storage)
- **Purpose**: Store user uploads and static assets
- **Authentication**: AWS IAM credentials
- **Configuration**:
  - `AWS_ACCESS_KEY_ID`: IAM access key
  - `AWS_SECRET_ACCESS_KEY`: IAM secret key
  - `AWS_REGION`: us-east-1
  - `AWS_S3_BUCKET`: Bucket name
- **Endpoints**: https://s3.amazonaws.com
- **Permissions**: Read/write access to specific bucket
- **Backup**: Versioning enabled

#### SendGrid (Email Delivery)
- **Purpose**: Send transactional emails
- **Authentication**: API Key
- **Configuration**:
  - `SENDGRID_API_KEY`: API key
  - `SENDGRID_FROM_EMAIL`: Sender email address
  - `SENDGRID_FROM_NAME`: Sender name
- **Endpoints**: https://api.sendgrid.com/v3
- **Templates**: Welcome email, password reset, order confirmation
- **Rate Limit**: 100 emails per second (plan dependent)

#### Redis (Caching & Queues)
- **Purpose**: Session storage, caching, job queues
- **Authentication**: Password (optional)
- **Configuration**:
  - `REDIS_URL`: Connection string
  - `REDIS_PASSWORD`: Password if required
  - `REDIS_PREFIX`: Key prefix (e.g., "app:")
- **Endpoints**: redis://localhost:6379
- **Usage**:
  - Session storage (TTL: 24 hours)
  - Query result cache (TTL: 5 minutes)
  - Job queue (Bull)

### Security Measures

#### Authentication
- **Method**: JWT Bearer Token
- **Token Storage**: Client-side (localStorage or cookies)
- **Token Lifetime**: 24 hours
- **Refresh Token**: 7-day refresh token available
- **Password Requirements**: Min 8 characters, 1 uppercase, 1 number, 1 special
- **Password Hashing**: bcrypt with 10 rounds

#### Authorization
- **Model**: Role-Based Access Control (RBAC)
- **Roles**: guest, user, admin
- **Enforcement**: Middleware checks before route handlers
- **Resource Ownership**: Users can only access their own resources

#### Input Validation
- **Library**: Joi validation schemas
- **Location**: `src/api/validators/`
- **Strategy**: Validate all request bodies, query params, and path params
- **Sanitization**: Trim strings, type coercion, HTML escaping

#### Security Headers
- **Implementation**: Helmet.js middleware
- **Headers Set**:
  - `X-Content-Type-Options: nosniff`
  - `X-Frame-Options: DENY`
  - `X-XSS-Protection: 1; mode=block`
  - `Strict-Transport-Security: max-age=31536000`
- **CORS**: Enabled for specific origins only

#### Rate Limiting
- **Implementation**: express-rate-limit
- **Limits**:
  - General API: 100 requests per 15 minutes per IP
  - Login endpoint: 5 attempts per 15 minutes per IP
  - Registration: 3 accounts per hour per IP
- **Storage**: Redis (for distributed rate limiting)

#### Data Protection
- **SQL Injection**: Parameterized queries via ORM (Sequelize)
- **XSS Protection**: Input sanitization and output encoding
- **CSRF**: Not applicable (stateless JWT API)
- **Secrets Management**: Environment variables, never in code
- **Logging**: Sensitive data (passwords, tokens) never logged

### Configuration Files

| File | Purpose | Contains |
|------|---------|----------|
| `.env` | Local environment variables | Database URL, API keys (gitignored) |
| `.env.example` | Environment variable template | Variable names and examples (committed) |
| `config/database.js` | Database configuration | Connection settings per environment |
| `config/redis.js` | Redis configuration | Connection and queue settings |
| `config/aws.js` | AWS service configuration | S3 bucket names, region settings |
| `config/constants.js` | Application constants | Timeout values, pagination defaults |

### Secrets Management

#### Development
- **Method**: `.env` file (gitignored)
- **Distribution**: Shared securely with team (1Password, etc.)
- **Rotation**: On developer departure or suspected leak

#### Staging/Production
- **Method**: AWS Secrets Manager
- **Access**: IAM role-based access
- **Rotation**: Automatic 90-day rotation for database credentials
- **Audit**: All secret access logged to CloudWatch

#### CI/CD
- **Method**: GitHub Secrets
- **Secrets Stored**:
  - `AWS_ACCESS_KEY_ID`
  - `AWS_SECRET_ACCESS_KEY`
  - `DATABASE_URL` (for test database)
- **Access**: Limited to specific workflows
```

## Quality Checklist
- [ ] All required environment variables documented
- [ ] Each variable has type, purpose, and example
- [ ] All external services identified
- [ ] Integration authentication methods documented
- [ ] Security measures are specific (not vague)
- [ ] Password hashing algorithm named
- [ ] Rate limits specified with numbers
- [ ] Secrets management approach documented
- [ ] Configuration files listed with purposes

## Example Output

```markdown
## Configuration

### Environment Variables

#### Core Application
| Variable | Type | Required | Default | Purpose | Example |
|----------|------|----------|---------|---------|---------|
| NODE_ENV | string | Yes | development | Runtime environment | production, staging |
| PORT | number | No | 3000 | HTTP server port | 8080 |
| API_BASE_URL | URL | Yes | - | Public API URL | https://api.example.com |
| LOG_LEVEL | string | No | info | Winston log level | debug, info, error |
| ENABLE_SWAGGER | boolean | No | false | Enable API documentation | true |

#### Database
| Variable | Type | Required | Default | Purpose | Example |
|----------|------|----------|---------|---------|---------|
| DATABASE_URL | URL | Yes | - | PostgreSQL connection | postgresql://user:pass@host:5432/dbname |
| DB_POOL_MAX | number | No | 20 | Max DB connections | 50 |
| DB_SSL | boolean | No | false | Use SSL for DB | true |

#### Authentication
| Variable | Type | Required | Default | Purpose | Example |
|----------|------|----------|---------|---------|---------|
| JWT_SECRET | string | Yes | - | Token signing key (32+ chars) | your-256-bit-secret |
| JWT_EXPIRES_IN | string | No | 24h | Access token lifetime | 1h, 7d, 30d |
| JWT_REFRESH_EXPIRES_IN | string | No | 7d | Refresh token lifetime | 30d |
| BCRYPT_ROUNDS | number | No | 10 | Password hash cost factor | 12 |

#### External Services
| Variable | Type | Required | Default | Purpose | Example |
|----------|------|----------|---------|---------|---------|
| REDIS_URL | URL | Optional | - | Redis cache/queue | redis://localhost:6379 |
| STRIPE_SECRET_KEY | string | Yes | - | Stripe payments | sk_test_51... |
| STRIPE_WEBHOOK_SECRET | string | Yes | - | Stripe webhook verification | whsec_... |
| AWS_ACCESS_KEY_ID | string | Yes | - | AWS IAM access | AKIA... |
| AWS_SECRET_ACCESS_KEY | string | Yes | - | AWS IAM secret | wJalrXUt... |
| AWS_REGION | string | No | us-east-1 | AWS region | eu-west-1 |
| AWS_S3_BUCKET | string | Yes | - | S3 bucket name | my-app-uploads |
| SENDGRID_API_KEY | string | Yes | - | Email API key | SG.xxx |
| SENDGRID_FROM_EMAIL | string | Yes | - | Sender email | noreply@example.com |

### External Integrations

[... Complete integration details as shown in format above ...]

### Security Measures

#### Authentication
- **Method**: JWT (JSON Web Tokens)
- **Algorithm**: HS256 (HMAC with SHA-256)
- **Token Storage**: Client-side (Authorization header)
- **Token Lifetime**: 24 hours (configurable via JWT_EXPIRES_IN)
- **Refresh Mechanism**: 7-day refresh tokens
- **Password Requirements**:
  - Minimum 8 characters
  - At least 1 uppercase letter
  - At least 1 lowercase letter
  - At least 1 number
  - At least 1 special character
- **Password Hashing**: bcrypt with 10 salt rounds (configurable via BCRYPT_ROUNDS)
- **Failed Login Handling**: Account lockout after 5 failed attempts (15 min cooldown)

#### Authorization
- **Model**: Role-Based Access Control (RBAC)
- **Roles**: guest (unauthenticated), user, admin
- **Enforcement**: Middleware (`src/middleware/auth.js`, `src/middleware/authorize.js`)
- **Resource Ownership**: Users can only access/modify their own resources
- **Admin Override**: Admins can access all resources

[... Continue with other security sections ...]
```

## Notes for Downstream Tasks
- Task 08 (Critical Workflows) may reference authentication flow and external API calls documented here
