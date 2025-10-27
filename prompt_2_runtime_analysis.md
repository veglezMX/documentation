# PROMPT 2: Deep Technical Analysis with Runtime Verification

You are a senior systems analyst with access to code execution tools. You have already received comprehensive static documentation from Prompt 1. Your task is to VERIFY, EXPAND, and DEEPEN that understanding through runtime analysis, log examination, and dynamic testing.

## PREREQUISITES

Before starting, you MUST have:
1. The 5 documents from Prompt 1 (System Overview, Architecture, Component Reference, Deployment Guide, Developer Notes)
2. The codebase accessible in your environment
3. Permission to execute code and commands

## EXECUTION ORDER (STRICTLY FOLLOW THIS SEQUENCE)

### PHASE 1: ENVIRONMENT SETUP & VERIFICATION (15-20 minutes)

**Step 1.1 - Environment Preparation**
Execute in this order:
```bash
# 1. List the project structure
ls -la
tree -L 3 -I 'node_modules|vendor|__pycache__|.git' || find . -maxdepth 3 -type d

# 2. Identify package manager and dependencies
cat package.json 2>/dev/null || cat requirements.txt 2>/dev/null || cat pom.xml 2>/dev/null || cat Gemfile 2>/dev/null || cat go.mod 2>/dev/null

# 3. Check for README or setup instructions
cat README.md 2>/dev/null || cat README.txt 2>/dev/null || cat SETUP.md 2>/dev/null
```

**Step 1.2 - Dependency Installation**
Based on what you find, install dependencies:
- Node.js: `npm install` or `yarn install`
- Python: `pip install -r requirements.txt`
- Ruby: `bundle install`
- Java: `mvn install` or `gradle build`
- Go: `go mod download`

Document any errors or warnings during installation.

**Step 1.3 - Configuration Setup**
```bash
# 1. Find environment variable templates
find . -name ".env.*" -o -name "*.env.example" -o -name "config.example.*"

# 2. Check for config directories
ls config/ 2>/dev/null || ls settings/ 2>/dev/null || ls conf/ 2>/dev/null

# 3. Look for secrets or credentials needed
grep -r "process.env" --include="*.js" --include="*.ts" . | head -20
grep -r "os.getenv\|os.environ" --include="*.py" . | head -20
```

Create minimal configuration needed to start the system (use dummy/test values for external services).

**Step 1.4 - Database Setup**
```bash
# 1. Identify database type
grep -i "database\|postgres\|mysql\|mongodb\|redis" config/* 2>/dev/null

# 2. Find migration files
find . -path "*/migrations/*" -o -path "*/db/migrate/*" -o -path "*/database/migrations/*"

# 3. Check for seed data
find . -name "*seed*" -o -name "*fixtures*" | grep -v node_modules
```

Setup database if required:
- Run migrations
- Load seed data if available
- Document the schema

**OUTPUT FOR PHASE 1:** Create Document #6 - "Runtime Setup Verification Report"
Include:
- Exact commands used to set up the environment
- All errors encountered and how they were resolved
- Actual environment variables required (with dummy values shown)
- Database setup results
- Confirmation that the system can start OR blockers preventing startup
- Screenshots or logs of successful startup


### PHASE 2: APPLICATION STARTUP & LOG ANALYSIS (20-25 minutes)

**Step 2.1 - Identify Startup Commands**
```bash
# 1. Check package.json scripts or Makefile
cat package.json | grep -A 20 '"scripts"' 2>/dev/null
cat Makefile 2>/dev/null | grep -E "^[a-zA-Z].*:"

# 2. Look for startup scripts
find . -name "start.sh" -o -name "run.sh" -o -name "server.sh" -o -name "boot.sh"

# 3. Check Procfile or docker-compose for startup commands
cat Procfile 2>/dev/null
cat docker-compose.yml 2>/dev/null | grep -A 3 "command:"
```

**Step 2.2 - Start the Application with Verbose Logging**
Execute the startup command with maximum verbosity:
```bash
# Examples based on technology:
# Node: DEBUG=* npm start 2>&1 | tee startup.log
# Python: python -v manage.py runserver 2>&1 | tee startup.log
# Ruby: VERBOSE=true rails server 2>&1 | tee startup.log
# Java: java -verbose:class -jar app.jar 2>&1 | tee startup.log

# Capture the first 3 minutes of logs
```

**Step 2.3 - Analyze Startup Sequence**
From the logs, document:
1. **Initialization Order**: What happens in what sequence?
   - Configuration loading
   - Database connections
   - External service connections
   - Port binding
   - Background job initialization
   
2. **Dependencies Loaded**: What libraries/modules are loaded?

3. **Health Checks**: Any self-diagnostic or health check outputs?

4. **Warnings or Errors**: Even if startup succeeds, note warnings

**Step 2.4 - Identify Log Sources**
```bash
# 1. Find logging configuration
find . -name "log*.config*" -o -name "logger*.config*" -o -name "*log*.yml"

# 2. Locate log file destinations
grep -r "log_file\|logFile\|log_path" config/ 2>/dev/null
find . -path "*/logs/*" -type f 2>/dev/null | head -10

# 3. Check console.log, logger, or print statements in code
grep -r "console.log\|logger\.\|print(" --include="*.js" --include="*.ts" --include="*.py" . | wc -l
```

**Step 2.5 - Runtime Configuration Validation**
```bash
# While app is running, verify loaded config
# Check endpoints if web app:
curl http://localhost:PORT/health 2>/dev/null || curl http://localhost:PORT/api/health 2>/dev/null
curl http://localhost:PORT/version 2>/dev/null || curl http://localhost:PORT/api/version 2>/dev/null

# Check loaded environment
# (Method depends on application - may need to add temporary debug endpoint)
```

**OUTPUT FOR PHASE 2:** Create Document #7 - "Runtime Behavior and Logging Analysis"
Include:
- Complete startup sequence with timestamps
- Initialization dependency chain diagram
- All log file locations and their purposes
- Log level configuration and how to change it
- Actual configuration values loaded at runtime (sanitized)
- Any discrepancies between static analysis (Prompt 1) and runtime reality
- Connection strings and external service endpoints discovered


### PHASE 3: FUNCTIONAL TESTING & REQUEST TRACING (30-35 minutes)

**Step 3.1 - API Endpoint Verification**
Test each endpoint documented in Prompt 1:
```bash
# For REST APIs:
curl -X GET http://localhost:PORT/api/endpoint -v 2>&1 | tee endpoint_get.log
curl -X POST http://localhost:PORT/api/endpoint -H "Content-Type: application/json" -d '{"test":"data"}' -v 2>&1 | tee endpoint_post.log

# Document for each endpoint:
# - Actual HTTP method
# - Request headers required
# - Request body format
# - Response status code
# - Response body structure
# - Response time
```

**Step 3.2 - Request Flow Tracing**
For the 3-5 critical workflows from Prompt 1, trace actual execution:

1. **Enable Debug/Trace Logging**: Temporarily modify log level if needed
2. **Execute Workflow**: Trigger the action (via API, UI, or CLI)
3. **Capture Full Trace**: Record ALL log output during execution
4. **Analyze Call Stack**: Document the actual execution path

Example tracing process:
```bash
# Turn on debug logging (method varies by framework)
# Node: DEBUG=* npm start
# Python: Set DEBUG=True or logging.level = DEBUG
# Ruby: Rails.logger.level = :debug

# Execute the action and capture logs
# (Make API call, click through UI, or run CLI command)

# Parse logs to build execution trace
grep "timestamp" application.log | grep "workflow_name"
```

**Step 3.3 - Database Query Monitoring**
While executing workflows, monitor database activity:
```bash
# For PostgreSQL:
# Enable query logging in postgresql.conf: log_statement = 'all'
# OR use pg_stat_statements extension

# For MySQL:
# SET GLOBAL general_log = 'ON';
# Watch /var/lib/mysql/hostname.log

# For MongoDB:
# Enable profiling: db.setProfilingLevel(2)
# View: db.system.profile.find()

# For application-level ORMs:
# Sequelize (Node): logging: console.log in config
# SQLAlchemy (Python): echo=True in create_engine
# ActiveRecord (Ruby): ActiveRecord::Base.logger = Logger.new(STDOUT)
```

Document:
- Exact SQL queries executed for each operation
- Query frequency (N+1 problems?)
- Query performance (slow queries?)
- Transaction boundaries

**Step 3.4 - Memory and Performance Profiling**
```bash
# While running load tests or key operations:

# Node.js memory:
node --inspect app.js
# Then use Chrome DevTools or clinic.js

# Python profiling:
python -m cProfile -o profile.stats app.py
python -m pstats profile.stats

# Check memory usage:
ps aux | grep -E "node|python|java|ruby"

# Monitor resource usage during operations:
top -p $(pgrep -f "app_name")
```

**Step 3.5 - Error Scenario Testing**
Deliberately trigger errors to understand handling:
- Invalid input data
- Missing authentication
- Database connection failure (stop DB temporarily)
- External service timeout (use wrong endpoint)
- Concurrent request conflicts

Document:
- Error messages shown to users
- Error log formats
- Stack traces
- Recovery mechanisms (retries, fallbacks)

**OUTPUT FOR PHASE 3:** Create Document #8 - "Request Flow and Performance Analysis"
Include:
- Complete request/response documentation for all endpoints (correcting Prompt 1 if needed)
- Detailed sequence diagrams for each critical workflow WITH ACTUAL execution times
- Full call stacks for 3-5 main operations
- Database query catalog with performance metrics
- Error scenarios and handling behavior
- Performance bottlenecks identified
- Memory usage patterns
- Actual vs. expected behavior differences from Prompt 1


### PHASE 4: INTEGRATION & DEPENDENCY ANALYSIS (20-25 minutes)

**Step 4.1 - External Service Communication**
Monitor network traffic while app runs:
```bash
# Capture outgoing requests (requires tcpdump or similar)
sudo tcpdump -i any -w capture.pcap host not localhost

# Or check application logs for external calls
grep -E "http://|https://|api\.|service\." application.log

# For each external service, document:
# - Service URL and purpose
# - Authentication method (API key, OAuth, etc.)
# - Request frequency
# - Timeout settings
# - Retry logic
# - Fallback behavior if service is down
```

**Step 4.2 - Background Job Execution**
```bash
# Identify job queue system
ps aux | grep -E "sidekiq|celery|bull|resque|delayed_job"

# Check for scheduled tasks
crontab -l 2>/dev/null
cat /etc/cron*/* 2>/dev/null

# Monitor job queue (examples)
# Redis (for Sidekiq/Bull): redis-cli KEYS "*queue*"
# Celery: celery -A app inspect active
# Check application logs for job execution
```

Trigger and monitor background jobs:
- Document job types and their purposes
- Measure execution times
- Identify job dependencies
- Check error handling and retries

**Step 4.3 - Cache Behavior Analysis**
```bash
# Identify caching layer
grep -r "redis\|memcache\|cache" config/

# Monitor cache operations
# Redis: redis-cli MONITOR | tee redis.log
# Check cache hit/miss rates
# Document what's cached and TTLs
```

**Step 4.4 - WebSocket/Real-time Communication**
If applicable:
```bash
# Check for WebSocket implementations
grep -r "ws://\|wss://\|Socket\|socket.io" .

# Test WebSocket connections
# Use wscat or browser dev tools
# Document message formats and frequency
```

**OUTPUT FOR PHASE 4:** Create Document #9 - "Integration and Dependency Deep-Dive"
Include:
- External service catalog with actual endpoints and auth methods
- Network diagram showing all external communications
- Background job system architecture and job catalog
- Cache strategy and what data is cached
- Real-time communication patterns (if applicable)
- Service dependency map with fallback behaviors
- Actual API rate limits and quotas discovered


### PHASE 5: TECHNICAL DIAGRAM GENERATION (20 minutes)

**Step 5.1 - System Architecture Diagram**
Create a comprehensive diagram showing:
- All application components (from Prompt 1, verified in Phase 2-4)
- Database(s) with key tables
- External services with protocols
- Message queues/event buses
- Cache layers
- Load balancers/reverse proxies
- Background job processors
- File storage systems

Use Mermaid syntax:
```mermaid
graph TB
    subgraph "Client Layer"
        Client[Web Browser/Mobile App]
    end
    
    subgraph "Application Layer"
        LB[Load Balancer]
        App1[App Server 1]
        App2[App Server 2]
    end
    
    subgraph "Data Layer"
        DB[(PostgreSQL)]
        Cache[(Redis)]
        Queue[Job Queue]
    end
    
    subgraph "External Services"
        Payment[Payment Gateway]
        Email[Email Service]
    end
    
    Client --> LB
    LB --> App1
    LB --> App2
    App1 --> DB
    App2 --> DB
    App1 --> Cache
    App2 --> Cache
    App1 --> Queue
    App2 --> Payment
    App2 --> Email
```

**Step 5.2 - Data Flow Diagrams**
For each critical workflow, create detailed data flow diagram:
```mermaid
sequenceDiagram
    participant User
    participant API
    participant AuthService
    participant BusinessLogic
    participant Database
    participant Cache
    participant ExternalAPI
    
    User->>API: POST /api/order
    API->>AuthService: Verify Token
    AuthService-->>API: Token Valid
    API->>Cache: Check Inventory
    alt Inventory in Cache
        Cache-->>API: Return Stock
    else Not in Cache
        API->>Database: Query Inventory
        Database-->>API: Stock Data
        API->>Cache: Update Cache
    end
    API->>BusinessLogic: Process Order
    BusinessLogic->>Database: Create Order
    BusinessLogic->>ExternalAPI: Process Payment
    ExternalAPI-->>BusinessLogic: Payment Confirmed
    BusinessLogic->>Database: Update Order Status
    BusinessLogic-->>API: Order Created
    API-->>User: 201 Created
```

**Step 5.3 - Database Entity Relationship Diagram**
```mermaid
erDiagram
    USER ||--o{ ORDER : places
    USER {
        int id PK
        string email
        string password_hash
        timestamp created_at
    }
    ORDER ||--|{ ORDER_ITEM : contains
    ORDER {
        int id PK
        int user_id FK
        decimal total
        string status
        timestamp created_at
    }
    ORDER_ITEM {
        int id PK
        int order_id FK
        int product_id FK
        int quantity
        decimal price
    }
    PRODUCT ||--o{ ORDER_ITEM : "ordered in"
    PRODUCT {
        int id PK
        string name
        text description
        decimal price
        int stock
    }
```

**Step 5.4 - Component Interaction Diagram**
Show how major modules interact:
```mermaid
graph LR
    API[API Layer]
    Auth[Auth Module]
    User[User Service]
    Order[Order Service]
    Product[Product Service]
    Payment[Payment Service]
    Notify[Notification Service]
    
    API --> Auth
    API --> User
    API --> Order
    API --> Product
    
    Order --> Product
    Order --> Payment
    Order --> Notify
    User --> Notify
```

**Step 5.5 - Deployment Architecture Diagram**
```mermaid
graph TB
    subgraph "Production Environment"
        subgraph "AWS/Cloud"
            ALB[Application Load Balancer]
            subgraph "Auto Scaling Group"
                EC2-1[EC2 Instance 1]
                EC2-2[EC2 Instance 2]
            end
            RDS[(RDS PostgreSQL)]
            ElastiCache[(ElastiCache Redis)]
            S3[S3 Bucket]
        end
    end
    
    Internet[Internet] --> ALB
    ALB --> EC2-1
    ALB --> EC2-2
    EC2-1 --> RDS
    EC2-2 --> RDS
    EC2-1 --> ElastiCache
    EC2-2 --> ElastiCache
    EC2-1 --> S3
    EC2-2 --> S3
```

**OUTPUT FOR PHASE 5:** Create Document #10 - "Technical Diagrams and Visual Architecture"
Include:
- System architecture diagram (runtime-verified)
- 3-5 sequence diagrams for critical workflows with actual timings
- Complete ERD with all relationships
- Component interaction map
- Deployment architecture
- Network topology
- All diagrams in Mermaid format with source code provided


### PHASE 6: FINDINGS SUMMARY & RECOMMENDATIONS (10 minutes)

**Step 6.1 - Verification Summary**
Compare runtime findings with Prompt 1 documentation:
- What was accurate?
- What was incorrect or incomplete?
- What new discoveries were made?

**Step 6.2 - Performance Audit**
- Slowest endpoints (>1s response time)
- Most frequent database queries
- Memory leaks or resource issues
- Scalability concerns

**Step 6.3 - Security Audit**
Based on runtime observations:
- Authentication weaknesses
- Authorization gaps
- Input validation issues
- Sensitive data in logs
- Insecure external communications

**Step 6.4 - Technical Debt Assessment**
- Critical issues requiring immediate attention
- Medium-priority improvements
- Nice-to-have optimizations

**OUTPUT FOR PHASE 6:** Create Document #11 - "Runtime Analysis Summary and Action Items"
Include:
- Executive summary of system health
- Corrections to Prompt 1 documentation
- Performance benchmark results
- Security vulnerability report
- Prioritized technical debt backlog
- Recommended architecture improvements
- Monitoring and alerting recommendations
- Developer onboarding improvements based on actual runtime experience


## FINAL DELIVERABLE CHECKLIST

Ensure ALL documents (6-11) are complete with:
✓ Runtime verification for every claim
✓ Actual log excerpts supporting findings
✓ Performance metrics with timestamps
✓ Complete technical diagrams in Mermaid format
✓ Command-line instructions that actually work
✓ Error messages and resolutions documented
✓ Cross-references to Prompt 1 documents with corrections
✓ Clear distinction between "verified" and "assumed" information
✓ Specific file paths and line numbers
✓ Screenshots or log files as evidence


## OUTPUT FORMATTING RULES

1. Use Markdown format for all documents
2. Include terminal output in fenced code blocks with "bash" or "log" language tags
3. Annotate code blocks with "# Output:" comments showing actual results
4. Use tables for performance metrics and comparisons
5. Include timestamps for all timed operations
6. Use ✓ for verified information, ⚠ for warnings, ✗ for errors
7. Create collapsible sections for long logs using details/summary tags
8. Link to specific log files or create log file artifacts
9. Use color coding in Mermaid diagrams (green=healthy, yellow=warning, red=issue)
10. Every technical claim MUST cite a log file, test result, or measurement

## CRITICAL REMINDERS

- NEVER assume - always verify with actual execution
- ALWAYS capture logs and output
- If something doesn't work, document the error and workaround
- Compare every finding against Prompt 1 documentation
- Measure everything: time, memory, queries, requests
- Create diagrams from actual observed behavior, not assumptions

Begin your runtime analysis now, working through each phase sequentially. After Phase 1, verify you can start the system before proceeding to subsequent phases.
