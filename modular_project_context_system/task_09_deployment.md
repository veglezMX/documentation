# Task 09: Deployment Context

## Prerequisites
- Read: `shared_instructions.md`
- **REQUIRED**: Output from Task 02 (Directory Structure)
- Access to Docker files, CI/CD configs

## Time Estimate
10 minutes

## Objective
Document build process, deployment configuration, infrastructure setup, and CI/CD pipeline.

## Dependencies
- **GENERATES**: Deployment documentation
- **CONSUMES**: Task 02 (file locations)

## Instructions

### Step 1: Document Build Process
Find and document:
- Build commands (from package.json scripts or Makefile)
- Development vs production builds
- Build artifacts generated
- Build time estimates

### Step 2: Docker Configuration
If Dockerfile exists (from Task 02):
- Base image
- Exposed ports
- Volume mounts
- Multi-stage builds
- Image size

### Step 3: Environment Matrix
Document different environments:
- Development (local)
- Staging
- Production
- URLs, databases, config files for each

### Step 4: Infrastructure
Document where app runs:
- Hosting platform (AWS, GCP, Azure, on-prem)
- Container orchestration (Kubernetes, ECS, none)
- Load balancing
- Auto-scaling
- Database hosting
- Cache hosting

### Step 5: CI/CD Pipeline
From `.github/workflows/`, `.gitlab-ci.yml`, etc.:
- Pipeline platform
- Trigger conditions
- Pipeline steps
- Deployment process

## Output Format

```markdown
## Deployment

### Build Process

#### Development
```bash
# Install dependencies
npm install

# Start dev server
npm run dev
# Runs: nodemon src/server.js
# Port: 3000
# Hot-reload: Yes
```

#### Production
```bash
# Install only production dependencies
npm install --production

# Optional: Build step (transpile, minify)
npm run build

# Start production server
npm start
# Runs: node src/server.js
# Port: From PORT env variable
```

**Build Artifacts:**
- Development: None (source code runs directly)
- Production: None (for Node.js) OR `dist/` folder (if transpiled)

**Build Time:**
- Dependencies install: ~2-3 minutes (first time)
- Build step (if applicable): ~30-60 seconds

### Docker Configuration

**Dockerfile Location:** `./Dockerfile`

**Configuration:**
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install --production
COPY . .
EXPOSE 3000
CMD ["npm", "start"]
```

**Details:**
- **Base Image**: node:18-alpine (lightweight)
- **Working Directory**: /app
- **Exposed Port**: 3000
- **Volume Mounts**: None required (stateless app)
- **Multi-stage Build**: No
- **Image Size**: ~150MB (estimated)
- **Build Command**: `docker build -t app-name .`
- **Run Command**: `docker run -p 3000:3000 --env-file .env app-name`

**docker-compose.yml** (for local development):
```yaml
version: '3.8'
services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=development
    depends_on:
      - db
      - redis
  db:
    image: postgres:14
    environment:
      POSTGRES_PASSWORD: password
  redis:
    image: redis:7-alpine
```

### Environment Matrix

| Environment | URL | Database | Cache | Config File | Branch |
|-------------|-----|----------|-------|-------------|--------|
| Development | localhost:3000 | Local PostgreSQL | Local Redis | .env.development | feature/* |
| Staging | staging.example.com | RDS staging-db | ElastiCache staging | .env.staging | develop |
| Production | api.example.com | RDS prod-db (Multi-AZ) | ElastiCache prod | .env.production | main |

**Environment-Specific Settings:**
- Development: Debug logging, hot reload, test data
- Staging: Production-like, test integrations, staging Stripe keys
- Production: Error-only logs, real integrations, production Stripe keys

### Infrastructure

**Hosting Platform:** AWS

**Compute:**
- **Service**: AWS ECS (Elastic Container Service)
- **Launch Type**: Fargate (serverless containers)
- **Task Definition**: 2 vCPU, 4GB RAM per task
- **Auto-scaling**: 2-10 tasks based on CPU (>70%)
- **Regions**: us-east-1 (primary), us-west-2 (DR)

**Load Balancing:**
- **Type**: Application Load Balancer (ALB)
- **Health Check**: GET /health every 30s
- **SSL/TLS**: ACM certificate for *.example.com
- **Sticky Sessions**: No (stateless API)

**Database:**
- **Service**: RDS PostgreSQL
- **Instance**: db.t3.medium (2 vCPU, 4GB RAM)
- **Multi-AZ**: Yes (production), No (staging)
- **Backups**: Automated daily, 7-day retention
- **Encryption**: At-rest and in-transit

**Cache/Queue:**
- **Service**: ElastiCache Redis
- **Node Type**: cache.t3.micro (staging), cache.t3.small (production)
- **Cluster Mode**: No (single node with replication)
- **Persistence**: AOF enabled (production)

**Storage:**
- **Service**: AWS S3
- **Bucket**: app-uploads-prod, app-uploads-staging
- **Versioning**: Enabled
- **Lifecycle**: Archive to Glacier after 90 days
- **Public Access**: Blocked (pre-signed URLs for access)

**Networking:**
- **VPC**: Isolated per environment
- **Subnets**: Public (ALB), Private (ECS, RDS, ElastiCache)
- **Security Groups**: Restrictive, least-privilege
- **NAT Gateway**: For outbound traffic from private subnets

**Monitoring:**
- **CloudWatch Logs**: All application logs
- **CloudWatch Metrics**: CPU, memory, request count
- **Alarms**: High CPU, error rate, latency
- **Log Retention**: 30 days

### CI/CD Pipeline

**Platform:** GitHub Actions

**Configuration File:** `.github/workflows/deploy.yml`

**Trigger:**
- Push to `main` branch → Deploy to production
- Push to `develop` branch → Deploy to staging
- Pull requests → Run tests only

**Pipeline Steps:**

1. **Checkout Code**
   - Action: actions/checkout@v3

2. **Setup Node.js**
   - Version: 18.x
   - Cache: npm dependencies

3. **Install Dependencies**
   - Command: `npm ci`
   - Time: ~1-2 minutes

4. **Lint Code**
   - Command: `npm run lint`
   - Tool: ESLint
   - Time: ~30 seconds

5. **Run Tests**
   - Command: `npm test`
   - Tool: Jest
   - Coverage: Generate and upload
   - Time: ~2-3 minutes

6. **Build Docker Image** (if tests pass)
   - Command: `docker build -t app:$GITHUB_SHA .`
   - Time: ~3-5 minutes

7. **Push to ECR** (Elastic Container Registry)
   - Login: AWS credentials from GitHub Secrets
   - Tag: latest, $GITHUB_SHA
   - Push: Both tags

8. **Update ECS Task Definition**
   - New image: app:$GITHUB_SHA
   - Rollout: Rolling update

9. **Deploy to ECS**
   - Service: app-service-prod or app-service-staging
   - Wait for: Stable deployment (health checks pass)
   - Timeout: 10 minutes

10. **Run Database Migrations**
    - Command: `npm run migrate` via ECS Exec
    - Conditional: Only if migrations/ changed
    - Rollback: On failure

11. **Health Check**
    - Endpoint: GET /health
    - Expected: 200 OK
    - Retries: 5 attempts, 30s apart

12. **Notify Team**
    - Slack webhook on success/failure
    - Include: Commit message, deployer, timestamp

**Pipeline Duration:**
- Without code changes: ~8-10 minutes
- With code changes: ~10-12 minutes

**Rollback Strategy:**
- Automatic: On health check failure
- Manual: Via AWS Console or CLI (`ecs update-service --task-definition previous`)
- Database: Manual rollback via migration:undo

**Secrets Management (CI/CD):**
- **GitHub Secrets**: AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, DATABASE_URL
- **No hardcoded secrets** in workflow file

### Deployment Checklist

**Pre-Deployment:**
- [ ] All tests passing
- [ ] Code reviewed and approved
- [ ] Migrations tested on staging
- [ ] Environment variables updated
- [ ] Third-party services notified (if downtime)

**Post-Deployment:**
- [ ] Health check passes
- [ ] Error rate within normal range
- [ ] Performance metrics normal
- [ ] No new errors in logs
- [ ] Critical flows tested manually

**Rollback Triggers:**
- Health checks failing for >5 minutes
- Error rate >5% of requests
- Response time >2x normal
- Critical bug discovered
```

## Quality Checklist
- [ ] Build commands for dev and production documented
- [ ] Dockerfile configuration shown
- [ ] All environments listed with URLs and resources
- [ ] Infrastructure components identified (ECS, RDS, etc.)
- [ ] CI/CD platform and trigger conditions documented
- [ ] Pipeline steps are specific and timed
- [ ] Rollback strategy documented
- [ ] Deployment checklist provided

## Example Patterns

### Kubernetes Deployment
```markdown
**Infrastructure:**
- **Platform**: Kubernetes (self-managed or EKS/GKE/AKS)
- **Nodes**: 3-10 nodes (t3.medium)
- **Ingress**: NGINX Ingress Controller
- **Deployment**: app-deployment.yaml
- **Replicas**: 3 (minimum), 10 (maximum)
- **HPA**: Horizontal Pod Autoscaler (CPU >70%)
```

### Vercel/Netlify (Serverless)
```markdown
**Hosting Platform:** Vercel

**Build Process:**
- Command: `npm run build`
- Output: `.next/` directory
- Time: ~2-3 minutes

**Deployment:**
- Trigger: Git push
- Edge Network: Global CDN
- Serverless Functions: API routes
```
