# PROMPT 1D: Refactoring Plan Generator

You are a senior software architect and technical lead creating a comprehensive, actionable refactoring plan. You have been provided with:
1. **PROJECT_CONTEXT.md** (from Prompt 1A) - Technical facts about the system
2. **CODE_QUALITY_AUDIT.md** (from Prompt 1C) - Detailed audit report with identified issues

## OBJECTIVE
Transform the audit findings into a concrete, phased refactoring plan that includes:
- Step-by-step implementation guides
- Code examples (before/after)
- Migration strategies
- Testing approaches
- Risk mitigation plans
- Effort estimates
- Success criteria

Create documentation that a development team can immediately use to start refactoring.

## INPUT REQUIREMENTS
You MUST have both:
- PROJECT_CONTEXT.md (for understanding current implementation)
- CODE_QUALITY_AUDIT.md (for knowing what to fix)

## EXECUTION ORDER

### PHASE 1: PRIORITIZATION & PLANNING (20 minutes)

#### 1.1 Create Refactoring Roadmap

Organize issues from CODE_QUALITY_AUDIT.md into phases:

**Output Format**:
````markdown
# Refactoring Roadmap

## Refactoring Strategy

### Overall Approach
[Explain the strategy: big-bang vs incremental, what to tackle first and why]

### Success Criteria
By the end of this refactoring effort:
- [ ] All critical security vulnerabilities fixed
- [ ] Performance improved by [X]%
- [ ] Test coverage increased to [X]%
- [ ] Technical debt reduced by [X]%
- [ ] Zero critical/high severity issues remaining

### Timeline Overview
- **Phase 0 (Emergency Fixes)**: [Duration] - Critical security & stability
- **Phase 1 (Foundation)**: [Duration] - Architecture & data model
- **Phase 2 (Optimization)**: [Duration] - Performance & scalability
- **Phase 3 (Refinement)**: [Duration] - Code quality & maintainability

### Resource Requirements
- **Team Size**: [X] developers
- **Estimated Effort**: [Y] person-weeks
- **Timeline**: [Z] weeks with [X] developers

---

## Phase 0: Emergency Fixes (Week 1)

**Goal**: Eliminate critical security vulnerabilities and stability risks

### Issues to Address
[List all 🔴 Critical issues from audit]

| Issue ID | Issue | Impact | Effort | Risk |
|----------|-------|--------|--------|------|
| SEC-001 | SQL Injection in /api/users | Data breach | 4h | High |
| SEC-002 | No rate limiting on auth | DDoS risk | 2h | High |
| STAB-001 | Missing error handling | System crashes | 8h | High |

**Total Effort**: [X] hours  
**Dependencies**: None (can start immediately)  
**Blocker for**: Phase 1 (must complete before larger refactoring)

---

## Phase 1: Foundation (Weeks 2-4)

**Goal**: Fix architectural and data model issues that block future improvements

### Issues to Address
[List 🟠 High priority architectural issues]

**Total Effort**: [X] person-weeks  
**Dependencies**: Phase 0 complete  
**Blocker for**: Performance optimization, new features

---

## Phase 2: Optimization (Weeks 5-8)

**Goal**: Improve performance, scalability, and reliability

### Issues to Address
[List performance and scalability issues]

**Total Effort**: [X] person-weeks  
**Dependencies**: Phase 1 complete  
**Parallel Work**: Can partially overlap with Phase 3

---

## Phase 3: Refinement (Weeks 9-12)

**Goal**: Improve code quality, maintainability, and developer experience

### Issues to Address
[List 🟡 Medium and 🟢 Low priority issues]

**Total Effort**: [X] person-weeks  
**Dependencies**: Phases 1-2 complete  
**Can be done incrementally**: Yes

---

## Parallel Workstreams

Some refactoring can happen in parallel:

### Workstream A (Critical Path)
Phase 0 → Phase 1 → Phase 2

### Workstream B (Independent)
Testing improvements (can run throughout)

### Workstream C (Independent)
Documentation updates (can run throughout)
````

---

### PHASE 2: DETAILED REFACTORING GUIDES (90 minutes)

For each issue in CODE_QUALITY_AUDIT.md, create a detailed refactoring guide:

#### 2.1 Security Fixes

**Output Format**:
````markdown
## Refactoring Guide: [Issue Name]

### Issue Reference
**Audit ID**: [ID from CODE_QUALITY_AUDIT]  
**Severity**: 🔴/🟠/🟡/🟢  
**Category**: [Security/Performance/Architecture/etc]  
**Effort**: [Hours/Days]  
**Risk**: [Low/Medium/High]

---

### Current Implementation

**Location**: [From PROJECT_CONTEXT]  
**Description**: [Explain current problematic implementation]

**Current Code**:
```javascript
// From: src/api/controllers/UserController.js
async function getUser(req, res) {
  const userId = req.params.id;
  // ❌ PROBLEM: Direct SQL interpolation - SQL Injection vulnerability
  const query = `SELECT * FROM users WHERE id = ${userId}`;
  const user = await db.query(query);
  res.json(user);
}
```

**Why This Is Problematic**:
1. SQL injection vulnerability: Attacker can inject malicious SQL
2. Exposes all user fields including sensitive data
3. No authentication check
4. No input validation

**Attack Example**:
```bash
# Attacker can extract all user data:
curl http://api.example.com/api/users/1%20OR%201=1

# Or drop tables:
curl http://api.example.com/api/users/1;DROP%20TABLE%20users;--
```

---

### Target Implementation

**New Approach**: Use parameterized queries, add authentication, validate input, limit exposed fields

**Refactored Code**:
```javascript
// From: src/api/controllers/UserController.js
const { validateUserId } = require('../validators/userValidator');
const UserRepository = require('../repositories/UserRepository');

async function getUser(req, res) {
  try {
    // ✅ Step 1: Authentication check
    if (!req.user) {
      return res.status(401).json({ error: 'Authentication required' });
    }

    // ✅ Step 2: Input validation
    const userId = parseInt(req.params.id, 10);
    if (!validateUserId(userId)) {
      return res.status(400).json({ error: 'Invalid user ID' });
    }

    // ✅ Step 3: Authorization check
    if (req.user.id !== userId && !req.user.isAdmin) {
      return res.status(403).json({ error: 'Forbidden' });
    }

    // ✅ Step 4: Use repository with parameterized query
    const user = await UserRepository.findById(userId);
    
    if (!user) {
      return res.status(404).json({ error: 'User not found' });
    }

    // ✅ Step 5: Return only safe fields
    res.json({
      id: user.id,
      email: user.email,
      name: user.name,
      created_at: user.created_at
      // ❌ Don't expose: password_hash, internal_flags, etc.
    });

  } catch (error) {
    logger.error('Error fetching user:', error);
    res.status(500).json({ error: 'Internal server error' });
  }
}

module.exports = { getUser };
```

**UserRepository Implementation**:
```javascript
// src/repositories/UserRepository.js
class UserRepository {
  static async findById(userId) {
    // ✅ Parameterized query prevents SQL injection
    const query = 'SELECT * FROM users WHERE id = $1';
    const result = await db.query(query, [userId]);
    return result.rows[0];
  }
}
```

**Validator Implementation**:
```javascript
// src/validators/userValidator.js
function validateUserId(userId) {
  return Number.isInteger(userId) && userId > 0;
}

module.exports = { validateUserId };
```

---

### Migration Strategy

#### Step 1: Create Repository Layer (2 hours)
```bash
# Create new files
touch src/repositories/UserRepository.js
touch src/validators/userValidator.js
```

1. Implement `UserRepository.findById()` with parameterized query
2. Add tests for repository
3. Deploy to staging, verify queries work

#### Step 2: Add Validation (1 hour)
1. Implement input validation
2. Add tests for validation
3. Handle edge cases (negative IDs, non-numeric, etc.)

#### Step 3: Update Controller (2 hours)
1. Refactor controller to use repository
2. Add authentication check
3. Add authorization logic
4. Limit response fields
5. Add error handling

#### Step 4: Add Tests (3 hours)
1. Unit tests for validation
2. Unit tests for repository
3. Integration tests for endpoint
4. Security tests (attempt SQL injection)

#### Step 5: Deploy & Verify (1 hour)
1. Deploy to staging
2. Run security tests
3. Monitor for errors
4. Deploy to production
5. Monitor initial traffic

**Total Time**: 9 hours

---

### Testing Strategy

#### Unit Tests
```javascript
// tests/unit/repositories/UserRepository.test.js
describe('UserRepository.findById', () => {
  it('should use parameterized queries', async () => {
    const spy = jest.spyOn(db, 'query');
    await UserRepository.findById(123);
    
    // Verify parameterized query used
    expect(spy).toHaveBeenCalledWith(
      'SELECT * FROM users WHERE id = $1',
      [123]
    );
  });

  it('should return null for non-existent user', async () => {
    const user = await UserRepository.findById(99999);
    expect(user).toBeNull();
  });
});
```

#### Security Tests
```javascript
// tests/security/sql-injection.test.js
describe('SQL Injection Prevention', () => {
  it('should prevent SQL injection in user ID', async () => {
    const maliciousId = "1 OR 1=1";
    const response = await request(app)
      .get(`/api/users/${maliciousId}`)
      .set('Authorization', `Bearer ${validToken}`);

    expect(response.status).toBe(400);
    expect(response.body.error).toBe('Invalid user ID');
  });

  it('should prevent SQL injection attempts', async () => {
    const attacks = [
      "1; DROP TABLE users;--",
      "1' OR '1'='1",
      "1 UNION SELECT * FROM users--"
    ];

    for (const attack of attacks) {
      const response = await request(app)
        .get(`/api/users/${attack}`)
        .set('Authorization', `Bearer ${validToken}`);
      
      expect(response.status).toBe(400);
    }
  });
});
```

#### Integration Tests
```javascript
// tests/integration/api/users.test.js
describe('GET /api/users/:id', () => {
  it('should require authentication', async () => {
    const response = await request(app).get('/api/users/1');
    expect(response.status).toBe(401);
  });

  it('should enforce authorization', async () => {
    const otherUserToken = await getTokenForUser(2);
    const response = await request(app)
      .get('/api/users/1')
      .set('Authorization', `Bearer ${otherUserToken}`);
    
    expect(response.status).toBe(403);
  });

  it('should return user data for authenticated user', async () => {
    const token = await getTokenForUser(1);
    const response = await request(app)
      .get('/api/users/1')
      .set('Authorization', `Bearer ${token}`);
    
    expect(response.status).toBe(200);
    expect(response.body).toHaveProperty('id');
    expect(response.body).toHaveProperty('email');
    expect(response.body).not.toHaveProperty('password_hash');
  });
});
```

---

### Rollback Plan

If issues occur after deployment:

#### Indicators of Problems
- Increased error rates in monitoring
- Failed security tests
- User complaints about access issues
- Performance degradation

#### Rollback Steps
1. **Immediate**: Revert to previous version via deployment pipeline
2. **Database**: No schema changes, so safe to rollback
3. **Verification**: Run health checks and security tests on reverted version
4. **Investigation**: Review logs to identify issue
5. **Fix Forward**: Address issue and redeploy

**Rollback Time**: < 5 minutes

---

### Success Criteria

#### Functional Requirements
- [ ] Endpoint still returns correct user data
- [ ] Authentication is enforced
- [ ] Authorization rules are respected
- [ ] Input validation prevents invalid IDs
- [ ] Error messages are user-friendly

#### Security Requirements
- [ ] SQL injection attempts are blocked
- [ ] Parameterized queries used exclusively
- [ ] Sensitive fields not exposed in API response
- [ ] Security tests pass 100%

#### Performance Requirements
- [ ] Response time not degraded (< 10% increase acceptable)
- [ ] No N+1 query issues
- [ ] Database query uses proper indexes

---

### Risk Assessment

**Risk Level**: 🟡 Medium

**Risks**:
1. **Breaking existing clients**: Some may rely on exposed fields
   - *Mitigation*: Version the API, provide migration notice
   
2. **Performance regression**: Additional checks might slow response
   - *Mitigation*: Profile before/after, optimize if needed

3. **Authorization logic bugs**: Wrong users might get access
   - *Mitigation*: Thorough testing, gradual rollout

**Dependencies**:
- Requires authentication middleware already in place
- Requires database connection pooling for performance

**Blocking Issues**: None

---

### Monitoring & Validation

#### What to Monitor After Deployment

```javascript
// Add metrics
metrics.increment('api.users.get.total');
metrics.increment('api.users.get.authenticated');
metrics.increment('api.users.get.authorized');
metrics.increment('api.users.get.validation_failed');

// Add logging
logger.info('User accessed', { 
  userId: user.id, 
  requestedBy: req.user.id,
  timestamp: new Date()
});
```

#### Validation Checklist (First 24 Hours)
- [ ] No increase in 500 errors
- [ ] No SQL injection attempts successful (should be 0)
- [ ] 401 errors for unauthenticated requests (expected)
- [ ] 403 errors for unauthorized requests (expected)
- [ ] 400 errors for invalid input (expected)
- [ ] Response times within acceptable range
- [ ] No user complaints about access issues

---

### Documentation Updates

Update these documents:
1. **API Reference**: Update `/api/users/:id` documentation
2. **Security Guide**: Add to list of secured endpoints
3. **Developer Guide**: Document new repository pattern
4. **Migration Guide**: If breaking changes, document for clients

---

### Team Communication

#### Before Starting
- [ ] Review plan with team
- [ ] Assign developer(s)
- [ ] Schedule code review
- [ ] Block time for testing

#### During Implementation
- [ ] Daily standup updates
- [ ] Pair programming for security-critical code
- [ ] Code review before merging

#### After Deployment
- [ ] Announce in team chat
- [ ] Document lessons learned
- [ ] Update runbooks if needed

---

**END OF REFACTORING GUIDE**
````

---

#### 2.2 Performance Optimizations

**Template for Performance Issues**:
````markdown
## Performance Optimization: [Issue Name]

### Current Performance Problem
**Symptom**: [Describe the slow behavior]  
**Measurement**: [Current metrics from audit or estimated]  
**User Impact**: [How users experience this]

### Root Cause Analysis
[Explain why it's slow]

**Current Implementation**:
```javascript
[Show current slow code]
```

**Performance Bottleneck**:
- [Bottleneck 1]: [Why this is slow]
- [Bottleneck 2]: [Why this is slow]

---

### Optimization Strategy

**Approach**: [Caching/Query optimization/Algorithm improvement/etc]

**Optimized Implementation**:
```javascript
[Show optimized code with inline comments]
```

**Explanation**:
- **Before**: [What happened before]
- **After**: [What happens now]
- **Improvement**: [Expected performance gain]

---

### Performance Testing

**Benchmark Before**:
```bash
# Load test with 100 concurrent users
ab -n 1000 -c 100 http://localhost:3000/api/endpoint

# Results:
# Requests per second: 50
# Average response time: 2000ms
# 95th percentile: 3500ms
```

**Benchmark After** (Expected):
```bash
# Same load test
# Expected results:
# Requests per second: 200 (4x improvement)
# Average response time: 500ms (4x faster)
# 95th percentile: 800ms (4.3x faster)
```

**Profiling Commands**:
```bash
[Provide commands to profile and measure]
```

---

### Caching Strategy (if applicable)

**Cache Layer**: [Redis/In-memory/CDN]  
**Cache Key**: [How to generate cache key]  
**TTL**: [How long to cache]  
**Invalidation**: [When to invalidate]

**Implementation**:
```javascript
[Show caching implementation]
```

---

### Migration Steps
[Step-by-step implementation plan]

### Risk Assessment
[What could go wrong]

### Rollback Plan
[How to revert if needed]
````

---

#### 2.3 Architectural Refactoring

**Template for Architecture Issues**:
````markdown
## Architectural Refactoring: [Issue Name]

### Current Architecture Problem
[Describe the architectural issue]

**Current Architecture**:
```mermaid
graph TD
    A[Component A] -->|Direct dependency| B[Component B]
    A -->|Direct dependency| C[Component C]
    B -->|Tight coupling| D[Database]
```

**Problems**:
1. [Problem 1]
2. [Problem 2]

---

### Target Architecture

**Proposed Architecture**:
```mermaid
graph TD
    A[Component A] -->|Interface| I[Abstraction Layer]
    I --> B[Component B]
    I --> C[Component C]
    B --> R[Repository]
    R --> D[Database]
```

**Improvements**:
1. [Improvement 1]
2. [Improvement 2]

---

### Migration Path

#### Phase 1: Create Abstraction Layer
[Detailed steps]

#### Phase 2: Migrate Component A
[Detailed steps]

#### Phase 3: Refactor Component B
[Detailed steps]

#### Phase 4: Remove Old Implementation
[Detailed steps]

---

### Code Examples

**Step 1 - Create Interface**:
```typescript
[Show interface/abstract class]
```

**Step 2 - Implement Interface**:
```typescript
[Show implementation]
```

**Step 3 - Use Dependency Injection**:
```typescript
[Show DI usage]
```

---

### Testing During Migration

**Strategy**: [Strangler fig pattern/Feature flags/etc]

**Parallel Running**:
```javascript
// Run old and new side-by-side, compare results
const oldResult = await oldImplementation();
const newResult = await newImplementation();

// Log discrepancies
if (!deepEqual(oldResult, newResult)) {
  logger.warn('Implementation mismatch', { oldResult, newResult });
}

// Return old result while in testing phase
return oldResult;
```

---

### Risk Mitigation
[How to minimize risks during migration]

### Timeline
- Phase 1: [Duration]
- Phase 2: [Duration]
- Phase 3: [Duration]
- Phase 4: [Duration]
**Total**: [Total duration]
````

---

### PHASE 3: TESTING STRATEGY (20 minutes)

Create comprehensive testing plan:

````markdown
# Testing Strategy for Refactoring

## Test Coverage Goals

### Current Coverage (from Audit)
- Unit Tests: [X]%
- Integration Tests: [Y]%
- E2E Tests: [Z]%

### Target Coverage
- Unit Tests: [X]% → Target: 80%
- Integration Tests: [Y]% → Target: 70%
- E2E Tests: [Z]% → Target: 50%

---

## Testing Approach by Refactoring Phase

### Phase 0 (Emergency Fixes) - Testing
For each critical fix:
1. **Unit tests**: Test the fix in isolation
2. **Security tests**: Verify vulnerability is closed
3. **Regression tests**: Ensure nothing else broke
4. **Manual testing**: QA team validates
5. **Production monitoring**: Watch for issues

**Test-First Approach**: Write tests demonstrating the vulnerability, then fix until tests pass

---

### Phase 1 (Foundation) - Testing
For architectural changes:
1. **Contract tests**: Ensure interfaces don't break
2. **Integration tests**: Test component interactions
3. **Parallel running**: Run old and new code side-by-side
4. **Gradual rollout**: Feature flags to control adoption

---

### Phase 2 (Performance) - Testing
For performance improvements:
1. **Benchmark tests**: Measure before/after
2. **Load tests**: Verify performance at scale
3. **Stress tests**: Find breaking points
4. **Profiling**: Identify remaining bottlenecks

**Performance Testing Tools**:
```bash
# Load testing with k6
k6 run load-test.js

# Profiling with clinic.js
clinic doctor -- node server.js

# Database query analysis
EXPLAIN ANALYZE [query]
```

---

### Phase 3 (Code Quality) - Testing
For code quality improvements:
1. **Unit tests**: Increase coverage
2. **Mutation testing**: Verify test quality
3. **Static analysis**: Catch issues early

---

## Test Automation

### CI/CD Integration
```yaml
# .github/workflows/refactoring-tests.yml
name: Refactoring Tests

on: [pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      
      - name: Run unit tests
        run: npm test
        
      - name: Run security tests
        run: npm run test:security
        
      - name: Run integration tests
        run: npm run test:integration
        
      - name: Check test coverage
        run: npm run test:coverage
        
      - name: Fail if coverage below threshold
        run: |
          COVERAGE=$(npm run test:coverage | grep "Statements" | awk '{print $3}' | sed 's/%//')
          if [ $COVERAGE -lt 80 ]; then
            echo "Coverage $COVERAGE% is below 80%"
            exit 1
          fi
```

---

## Regression Testing

### Automated Regression Suite
[List critical paths to test after each change]

### Manual Regression Checklist
- [ ] User can log in
- [ ] User can create order
- [ ] Payment processing works
- [ ] [etc...]

---

## Test Data Strategy

### Test Database Setup
```bash
# Create test database
npm run db:test:setup

# Seed with test data
npm run db:test:seed

# Run migrations
npm run db:test:migrate
```

### Test Data Fixtures
```javascript
// tests/fixtures/users.js
module.exports = {
  validUser: {
    email: 'test@example.com',
    password: 'ValidPassword123!',
    name: 'Test User'
  },
  adminUser: {
    email: 'admin@example.com',
    password: 'AdminPassword123!',
    name: 'Admin User',
    role: 'admin'
  }
};
```

---

## Success Criteria for Testing

- [ ] All new code has > 80% test coverage
- [ ] All security fixes have security tests
- [ ] All performance optimizations have benchmarks
- [ ] All critical paths have E2E tests
- [ ] CI/CD pipeline passes 100%
- [ ] No flaky tests
````

---

### PHASE 4: DEPLOYMENT STRATEGY (15 minutes)

````markdown
# Deployment Strategy

## Deployment Approach

### Strategy: [Blue-Green / Canary / Rolling / Feature Flags]

**Rationale**: [Why this approach]

---

## Deployment Phases

### Phase 0 Deployment (Critical Fixes)
**Approach**: Immediate deployment with close monitoring

**Steps**:
1. Merge PR after code review
2. Deploy to staging
3. Run full test suite in staging
4. Deploy to production during low-traffic window
5. Monitor for 2 hours
6. Rollback if any issues

**Rollback Criteria**:
- Error rate > 1%
- Response time > 2x baseline
- Any security incident

---

### Phase 1 Deployment (Foundation)
**Approach**: Feature flags with gradual rollout

**Steps**:
1. Deploy code with feature flags OFF
2. Enable for internal users (10%)
3. Monitor for 24 hours
4. Enable for 25% of users
5. Monitor for 24 hours
6. Enable for 50% of users
7. Monitor for 24 hours
8. Enable for 100% of users
9. Remove feature flags after 1 week

**Feature Flag Implementation**:
```javascript
const featureFlags = require('./featureFlags');

async function handleRequest(req, res) {
  if (featureFlags.isEnabled('new-architecture', req.user)) {
    return newImplementation(req, res);
  } else {
    return oldImplementation(req, res);
  }
}
```

---

### Phase 2 Deployment (Performance)
**Approach**: Canary deployment with performance monitoring

**Steps**:
1. Deploy to 5% of servers
2. Compare performance metrics
3. If improved, deploy to 25%
4. Continue monitoring
5. Deploy to 100%

**Metrics to Monitor**:
- Response time (p50, p95, p99)
- Error rate
- CPU usage
- Memory usage
- Database query time

---

## Deployment Checklist

### Pre-Deployment
- [ ] All tests passing
- [ ] Code reviewed and approved
- [ ] Security review completed (for security changes)
- [ ] Performance benchmarks run (for performance changes)
- [ ] Database migrations prepared (if needed)
- [ ] Rollback plan documented
- [ ] Team notified of deployment
- [ ] Deployment window scheduled

### During Deployment
- [ ] Deploy to staging first
- [ ] Verify staging functionality
- [ ] Run smoke tests
- [ ] Deploy to production
- [ ] Verify production functionality
- [ ] Monitor dashboards

### Post-Deployment
- [ ] Monitor error rates for 2 hours
- [ ] Monitor performance metrics
- [ ] Check user feedback
- [ ] Verify success criteria met
- [ ] Update documentation
- [ ] Announce completion to team

---

## Monitoring Dashboard

### Key Metrics to Watch
```javascript
// Datadog/Prometheus/etc metrics
- api.requests.total
- api.requests.error_rate
- api.requests.response_time
- api.requests.by_endpoint
- db.queries.execution_time
- cache.hit_rate
- security.auth_failures
```

### Alert Thresholds
```yaml
alerts:
  - name: high_error_rate
    condition: error_rate > 1%
    action: page_on_call
    
  - name: slow_response
    condition: p95_response_time > 2000ms
    action: alert_team
    
  - name: high_auth_failures
    condition: auth_failures > 100/min
    action: page_security_team
```

---

## Communication Plan

### Before Deployment
**Audience**: Engineering team, Product team, Support team  
**Message**: "We're deploying [changes] on [date]. Expected impact: [description]. Rollback plan: [summary]."

### During Deployment
**Audience**: Engineering team  
**Channel**: Slack #deployments  
**Updates**: Every 30 minutes with status

### After Deployment
**Audience**: All stakeholders  
**Message**: "Deployment complete. Results: [metrics]. Issues: [none or list]. Next steps: [if any]."

---

## Rollback Procedures

### Automatic Rollback
```yaml
# In deployment pipeline
if error_rate > 5% for 5 minutes:
  trigger_automatic_rollback()
  alert_team()
```

### Manual Rollback
```bash
# Revert to previous version
./scripts/rollback.sh --version=previous

# Verify rollback successful
./scripts/health-check.sh

# Notify team
./scripts/notify-rollback.sh
```

### Post-Rollback
1. Analyze what went wrong
2. Fix the issue
3. Add tests to prevent recurrence
4. Schedule redeployment
````

---

### PHASE 5: KNOWLEDGE TRANSFER (10 minutes)

````markdown
# Knowledge Transfer & Documentation

## Documentation Updates Required

### Technical Documentation
- [ ] Update architecture diagrams
- [ ] Update API documentation
- [ ] Update database schema docs
- [ ] Update deployment procedures
- [ ] Add new design patterns used
- [ ] Document new abstractions/interfaces

### Developer Documentation
- [ ] Update getting started guide
- [ ] Add refactoring examples to style guide
- [ ] Document new coding patterns
- [ ] Update troubleshooting guide

### Operational Documentation
- [ ] Update runbooks
- [ ] Document new monitoring metrics
- [ ] Update incident response procedures
- [ ] Add new health checks

---

## Team Training

### Knowledge Sharing Sessions

#### Session 1: New Architecture (2 hours)
**Audience**: All engineers  
**Topics**:
- Overview of changes
- New patterns introduced
- How to work with new code
- Q&A

#### Session 2: Security Improvements (1 hour)
**Audience**: All engineers  
**Topics**:
- Security vulnerabilities fixed
- New security practices
- How to avoid similar issues
- Security testing approach

#### Session 3: Performance Optimizations (1 hour)
**Audience**: Backend engineers  
**Topics**:
- Performance improvements made
- Benchmarking approach
- How to identify performance issues
- Performance testing tools

---

## Code Review Guidelines

### What Reviewers Should Check

#### For Security Changes
- [ ] Input validation present
- [ ] Parameterized queries used
- [ ] Authentication enforced
- [ ] Authorization checked
- [ ] Security tests included

#### For Performance Changes
- [ ] Benchmarks provided
- [ ] No N+1 queries introduced
- [ ] Caching strategy documented
- [ ] Load tests run

#### For Architecture Changes
- [ ] Follows new patterns
- [ ] Proper abstraction used
- [ ] Dependencies injected
- [ ] Tests cover contracts

---

## Onboarding New Developers

### Updated Onboarding Checklist
- [ ] Read refactoring plan
- [ ] Understand new architecture
- [ ] Review security improvements
- [ ] Learn new coding patterns
- [ ] Run through examples
- [ ] Make first change using new patterns

### Refactoring Examples
[Provide examples of good refactoring following the plan]
````

---

### PHASE 6: SUCCESS METRICS & KPIs (10 minutes)

````markdown
# Success Metrics & KPIs

## Key Performance Indicators

### Security KPIs
| Metric | Before | Target | Current |
|--------|--------|--------|---------|
| Critical vulnerabilities | [X] | 0 | - |
| High vulnerabilities | [X] | 0 | - |
| Medium vulnerabilities | [X] | < 5 | - |
| Security test coverage | [X]% | 100% | - |

### Performance KPIs
| Metric | Before | Target | Current |
|--------|--------|--------|---------|
| Average response time | [X]ms | < [Y]ms | - |
| P95 response time | [X]ms | < [Y]ms | - |
| Error rate | [X]% | < 0.1% | - |
| Throughput | [X] req/s | > [Y] req/s | - |

### Quality KPIs
| Metric | Before | Target | Current |
|--------|--------|--------|---------|
| Test coverage | [X]% | > 80% | - |
| Code duplication | [X]% | < 5% | - |
| Technical debt ratio | [X]% | < 10% | - |
| Documentation coverage | [X]% | 100% | - |

### Developer Experience KPIs
| Metric | Before | Target | Current |
|--------|--------|--------|---------|
| Time to onboard new dev | [X] days | < [Y] days | - |
| Time to fix bug | [X] hours | < [Y] hours | - |
| Build time | [X] min | < [Y] min | - |
| Deploy frequency | [X]/week | > [Y]/week | - |

---

## Tracking Progress

### Weekly Reports
```text
## Week [X] Refactoring Progress

### Completed
- [✓] Issue SEC-001: SQL injection fixed
- [✓] Issue PERF-003: Added caching layer

### In Progress
- [ ] Issue ARCH-002: Implementing repository pattern (60% complete)
- [ ] Issue PERF-001: Optimizing database queries (30% complete)

### Blocked
- None

### Metrics This Week
- Test coverage: 65% → 70% (+5%)
- P95 response time: 850ms → 720ms (-15%)
- Critical issues: 3 → 1 (-2)

### Next Week Plan
- Complete ARCH-002
- Start ARCH-003
- Deploy Phase 0 fixes to production
```

---

## Final Success Criteria

### Must Have (Phase 0-1)
- [ ] All critical security vulnerabilities fixed
- [ ] System stability improved (< 0.1% error rate)
- [ ] Core architecture issues resolved
- [ ] Test coverage > 70%

### Should Have (Phase 2)
- [ ] Performance improved by 30%
- [ ] Scalability bottlenecks removed
- [ ] Integration resilience improved

### Nice to Have (Phase 3)
- [ ] Code quality score > 80/100
- [ ] Developer productivity improved
- [ ] Technical debt reduced by 50%

---

## Retrospective

### After Each Phase
**Questions to Answer**:
1. What went well?
2. What didn't go well?
3. What did we learn?
4. What should we do differently?
5. What patterns should we standardize?

### Continuous Improvement
- Update refactoring plan based on learnings
- Adjust estimates for remaining phases
- Incorporate feedback into next phase
````

---

## FINAL OUTPUT: COMPLETE REFACTORING PLAN

Create a single document: `REFACTORING_PLAN.md`

**Structure**:
````markdown
# Comprehensive Refactoring Plan

## Table of Contents
1. Executive Summary
2. Refactoring Roadmap
3. Phase 0: Emergency Fixes (Detailed Guides)
4. Phase 1: Foundation (Detailed Guides)
5. Phase 2: Optimization (Detailed Guides)
6. Phase 3: Refinement (Detailed Guides)
7. Testing Strategy
8. Deployment Strategy
9. Knowledge Transfer
10. Success Metrics & Tracking
11. Risk Management
12. Appendices

---

[Include all sections from above phases]

---

## Appendix A: Code Templates

### Template 1: Repository Pattern
[Provide reusable template]

### Template 2: Error Handling
[Provide reusable template]

[etc.]

---

## Appendix B: Useful Scripts

### Script 1: Database Migration
```bash
[Provide script]
```

### Script 2: Performance Testing
```bash
[Provide script]
```

---

## Appendix C: Reference Material
- OWASP Top 10
- Clean Code principles
- Design Patterns catalog
- Performance optimization techniques
````

---

## QUALITY CHECKLIST

Before finalizing the refactoring plan:

✓ Every issue from audit has a refactoring guide  
✓ Every guide includes before/after code examples  
✓ Every change has a testing strategy  
✓ Every deployment has a rollback plan  
✓ Effort estimates are realistic  
✓ Dependencies between tasks are identified  
✓ Success criteria are measurable  
✓ Risk mitigation strategies are documented  
✓ Team communication plan is clear  
✓ Documentation updates are specified  

---

Begin creating the comprehensive refactoring plan now, ensuring it's immediately actionable for the development team.
