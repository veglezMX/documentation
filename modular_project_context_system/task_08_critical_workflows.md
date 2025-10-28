# Task 08: Critical Workflows

## Prerequisites
- Read: `shared_instructions.md`
- **REQUIRED**: Outputs from Task 04 (Architecture), Task 05 (Data Model), Task 06 (API Surface)
- Access to source code for tracing

## Time Estimate
20 minutes

## Objective
Document 3-5 critical end-to-end workflows showing complete request flow from entry point through all layers to database and external services.

## Dependencies
- **GENERATES**: Complete workflow traces with timing and error handling
- **CONSUMES**: Tasks 04 (layers), 05 (data operations), 06 (endpoints)

## Instructions

### Step 1: Identify Critical Workflows
Select 3-5 most important user journeys:
- User registration
- User login/authentication
- Create primary resource (order, post, etc.)
- Update primary resource
- Complex business operation

### Step 2: Trace Each Workflow
For each workflow, follow the request path:
1. **Entry point**: HTTP endpoint (from Task 06)
2. **Middleware**: Authentication, validation
3. **Controller**: Handler function
4. **Service layer**: Business logic (from Task 04)
5. **Repository/Model**: Data access (from Task 05)
6. **Database**: Actual queries
7. **External APIs**: Third-party calls
8. **Response**: Return path

### Step 3: Document Each Step
For each step in the flow:
- **Function/Method**: Exact function name and file path
- **Action**: What it does
- **Database Operations**: Queries executed (SELECT, INSERT, UPDATE, DELETE)
- **External Calls**: API calls to external services
- **Timing**: Estimated execution time
- **Data Transformation**: Input → Output

### Step 4: Include Error Scenarios
For each workflow, document:
- Validation errors → 400 Bad Request
- Authentication errors → 401 Unauthorized
- Authorization errors → 403 Forbidden
- Not found errors → 404 Not Found
- Business logic errors → 409 Conflict or 422 Unprocessable Entity
- Database errors → 500 Internal Server Error
- External API failures → Custom handling

### Step 5: Calculate Statistics
For each workflow:
- Total database operations count
- Type of queries (SELECT, INSERT, etc.)
- Number of external calls (sync/async)
- Estimated total time
- Transaction boundaries

## Output Format

```markdown
## Critical Workflows

### Workflow 1: User Registration
**Entry Point**: POST /api/auth/register
**Purpose**: Create new user account with password hashing and welcome email

**Flow Diagram:**
```
HTTP Request
    ↓
1. express.json() [built-in middleware]
   Parses JSON request body
    ↓
2. ValidationMiddleware [src/middleware/validation.js:15]
   Validates: {email, password, name}
   Schema: Joi schema in src/api/validators/auth.js
    ↓
3. AuthController.register() [src/api/controllers/AuthController.js:68]
   Receives: {email, password, name}
    ↓
4. AuthService.register() [src/services/AuthService.js:45]
   Business logic begins
    ↓
5. UserRepository.findByEmail(email) [src/repositories/UserRepository.js:23]
   Query: SELECT * FROM users WHERE email = $1
   Purpose: Check email uniqueness
   Estimated Time: 10-20ms
    ↓
6. bcrypt.hash(password, 10) [src/services/AuthService.js:85]
   Hashes password with 10 salt rounds
   Estimated Time: 150-200ms
    ↓
7. UserRepository.create(userData) [src/repositories/UserRepository.js:45]
   Query: INSERT INTO users (email, password_hash, name) VALUES ($1, $2, $3) RETURNING *
   Returns: {id, email, name, created_at, updated_at}
   Estimated Time: 15-30ms
    ↓
8. emailQueue.add('welcome-email', {userId, email}) [src/services/AuthService.js:92]
   Async: Queues welcome email (Bull + Redis)
   Estimated Time: 5-10ms
    ↓
9. JWTService.generateToken(user) [src/lib/jwt.js:34]
   Creates JWT token with 24h expiry
   Estimated Time: 1-2ms
    ↓
10. Response: {success: true, user: {id, email, name}, token: "eyJ..."}
    Status: 201 Created
```

**Database Operations:**
- 1 SELECT query (email check)
- 1 INSERT query (create user)
- Total: 2 queries, ~25-50ms

**External Calls:**
- 0 synchronous
- 1 asynchronous (email queue)

**Estimated Total Time:** 200-300ms

**Error Scenarios:**
| Error | Trigger | Status | Response |
|-------|---------|--------|----------|
| Email exists | Email found in DB | 409 | {error: "EMAIL_EXISTS", message: "Email already registered"} |
| Invalid email | Validation fails | 400 | {error: "VALIDATION_ERROR", details: {email: "Invalid format"}} |
| Weak password | Validation fails | 400 | {error: "VALIDATION_ERROR", details: {password: "Too weak"}} |
| Database error | DB query fails | 500 | {error: "INTERNAL_ERROR", message: "Registration failed"} |

### Workflow 2: Create Order
**Entry Point**: POST /api/orders
**Purpose**: Create order with items, validate inventory, process payment

**Flow Diagram:**
```
HTTP Request
    ↓
1. AuthMiddleware.verify() [src/middleware/auth.js:15]
   Validates JWT token from Authorization header
   Extracts userId from token
   Attaches to req.user
   Estimated Time: 2-5ms
    ↓
2. ValidationMiddleware [src/middleware/validation.js:15]
   Validates: {items: [{productId, quantity}], payment_method}
    ↓
3. OrderController.create() [src/api/controllers/OrderController.js:67]
   Input: {items, payment_method}
   Calls: OrderService.createOrder(userId, items, payment_method)
    ↓
4. OrderService.createOrder() [src/services/OrderService.js:123]
   Business logic and orchestration
    ↓
5. ** DATABASE TRANSACTION BEGINS ** [src/services/OrderService.js:128]
   Isolation Level: READ COMMITTED
    ↓
6. ProductRepository.findByIds(productIds) [src/repositories/ProductRepository.js:34]
   Query: SELECT * FROM products WHERE id = ANY($1) AND is_active = true
   Validates: All products exist and available
   Estimated Time: 10-15ms
    ↓
7. ** Calculate Order Total ** [src/services/OrderService.js:135]
   For each item: validates stock >= quantity
   Calculates: subtotal = quantity * product.price
   Calculates: total = sum(subtotals)
    ↓
8. OrderRepository.create(orderData) [src/repositories/OrderRepository.js:56]
   Query: INSERT INTO orders (user_id, status, total, payment_method) 
          VALUES ($1, 'pending', $2, $3) RETURNING *
   Returns: {id, user_id, status, total, created_at}
   Estimated Time: 15-20ms
    ↓
9. OrderItemRepository.bulkCreate(items) [src/repositories/OrderItemRepository.js:23]
   Query: INSERT INTO order_items (order_id, product_id, quantity, unit_price, subtotal) 
          VALUES ($1, $2, $3, $4, $5), ($6, $7, $8, $9, $10), ... RETURNING *
   Batch insert: All items in single query
   Estimated Time: 20-30ms
    ↓
10. ProductRepository.decrementStock(updates) [src/repositories/ProductRepository.js:78]
    Query: UPDATE products SET stock = stock - $1 WHERE id = $2 AND stock >= $1
    For each: product in order
    Validates: Stock still available (handle race conditions)
    Estimated Time: 10-15ms per product
    ↓
11. ** DATABASE TRANSACTION COMMITS ** [src/services/OrderService.js:148]
    All changes persisted atomically
    ↓
12. PaymentService.processPayment(orderId, total, payment_method) [src/services/PaymentService.js:45]
    External API: Stripe Payment Intent
    Endpoint: POST https://api.stripe.com/v1/payment_intents
    Body: {amount, currency, payment_method, metadata: {order_id}}
    Timeout: 30 seconds
    Estimated Time: 500-1500ms
    ↓
13. ** If Payment Succeeds ** [src/services/PaymentService.js:67]
    OrderRepository.updateStatus(orderId, 'processing')
    Query: UPDATE orders SET status = 'processing', payment_id = $1 WHERE id = $2
    ↓
14. ** If Payment Fails ** [src/services/PaymentService.js:78]
    OrderRepository.updateStatus(orderId, 'payment_failed')
    Database Transaction Rollback Considered (depends on business logic)
    ↓
15. orderQueue.add('order-confirmation', {orderId, userId}) [src/services/OrderService.js:156]
    Async: Queues confirmation email
    Estimated Time: 5-10ms
    ↓
16. Response: {success: true, order: {id, status, total, items: [...] }}
    Status: 201 Created
```

**Database Operations:**
- 1 SELECT (products validation)
- 1 INSERT (order creation)
- 1 batch INSERT (order items)
- N UPDATEs (stock decrements, where N = number of unique products)
- 1 UPDATE (order status after payment)
- **Total in Transaction**: 3 + N queries
- **Post-Transaction**: 1 query
- **Estimated Time**: 60-100ms (excluding payment API)

**External Calls:**
- 1 synchronous (Stripe Payment API, 500-1500ms)
- 1 asynchronous (order confirmation email queue)

**Estimated Total Time:** 800-2000ms (heavily dependent on Stripe API)

**Transaction Boundaries:**
- **Transaction Scope**: Steps 5-11 (product validation through stock decrement)
- **Rollback Triggers**: Stock unavailable, database constraint violation
- **Post-Transaction**: Payment processing (non-transactional)

**Error Scenarios:**
| Error | Trigger | Status | Handling |
|-------|---------|--------|----------|
| Product not found | ProductId invalid | 400 | Transaction never starts, immediate error |
| Out of stock | stock < quantity | 409 | {error: "OUT_OF_STOCK", product: {...}} |
| Insufficient stock | Race condition in UPDATE | 409 | Transaction rollback, {error: "STOCK_ERROR"} |
| Payment declined | Stripe returns error | 402 | Order marked 'payment_failed', user notified |
| Payment timeout | Stripe API >30s | 500 | Order marked 'payment_pending', webhook handles |
| Database error | Any query fails | 500 | Transaction rollback, {error: "ORDER_FAILED"} |

### Workflow 3: User Login
**Entry Point**: POST /api/auth/login
**Purpose**: Authenticate user and return JWT token

**Flow Diagram:**
```
HTTP Request
    ↓
1. express.json() [built-in]
   Parses: {email, password}
    ↓
2. RateLimitMiddleware [src/middleware/rateLimit.js:10]
   Limit: 5 login attempts per 15 minutes per IP
   Storage: Redis
   Estimated Time: 5-10ms
    ↓
3. ValidationMiddleware [src/middleware/validation.js:15]
   Validates: email format, password presence
    ↓
4. AuthController.login() [src/api/controllers/AuthController.js:25]
   Receives: {email, password}
    ↓
5. AuthService.login() [src/services/AuthService.js:15]
    ↓
6. UserRepository.findByEmail(email) [src/repositories/UserRepository.js:23]
   Query: SELECT id, email, password_hash, name, role, is_active 
          FROM users WHERE email = $1
   Estimated Time: 10-20ms
    ↓
7. ** Check User Exists ** [src/services/AuthService.js:28]
   If not found → Error: "Invalid credentials"
    ↓
8. ** Check Account Active ** [src/services/AuthService.js:32]
   If is_active = false → Error: "Account disabled"
    ↓
9. bcrypt.compare(password, user.password_hash) [src/services/AuthService.js:38]
   Compares: Provided password vs stored hash
   Estimated Time: 150-200ms
    ↓
10. ** If Password Invalid ** [src/services/AuthService.js:42]
    Increment: Login attempt counter (Redis)
    Error: "Invalid credentials"
    ↓
11. ** If Password Valid **
    JWTService.generateToken(user) [src/lib/jwt.js:34]
    Payload: {userId: user.id, email, role}
    Expiry: 24 hours
    Estimated Time: 1-2ms
    ↓
12. SessionRepository.create({userId, token}) [src/repositories/SessionRepository.js:15]
    Query: INSERT INTO sessions (user_id, token, expires_at) 
           VALUES ($1, $2, NOW() + INTERVAL '24 hours')
    Purpose: Track active sessions
    Estimated Time: 10-15ms
    ↓
13. UserRepository.update(userId, {last_login: NOW()}) [src/repositories/UserRepository.js:67]
    Query: UPDATE users SET last_login = NOW() WHERE id = $1
    Estimated Time: 10-15ms
    ↓
14. Response: {success: true, token: "eyJ...", user: {id, email, name, role}}
    Status: 200 OK
```

**Database Operations:**
- 1 SELECT (find user by email)
- 1 INSERT (create session)
- 1 UPDATE (last login timestamp)
- **Total**: 3 queries, ~30-50ms

**External Calls:**
- 0 synchronous
- 0 asynchronous

**Estimated Total Time:** 200-300ms (bcrypt dominates)

**Error Scenarios:**
| Error | Trigger | Status | Response |
|-------|---------|--------|----------|
| Email not found | No user with email | 401 | {error: "INVALID_CREDENTIALS"} (same as bad password) |
| Wrong password | bcrypt.compare false | 401 | {error: "INVALID_CREDENTIALS"} |
| Account disabled | is_active = false | 403 | {error: "ACCOUNT_DISABLED"} |
| Rate limit hit | >5 attempts | 429 | {error: "TOO_MANY_ATTEMPTS", retry_after: 900} |

[Continue with 2-3 more critical workflows...]

```

## Quality Checklist
- [ ] 3-5 workflows documented (most critical operations)
- [ ] Each step has file path and line number
- [ ] Database queries are shown (SELECT, INSERT, etc.)
- [ ] External API calls are identified with endpoints
- [ ] Timing estimates provided
- [ ] Transaction boundaries clearly marked
- [ ] Error scenarios documented with status codes
- [ ] Total statistics calculated for each workflow

## Notes
This task provides deep understanding of system behavior needed for debugging, optimization, and onboarding new developers.
