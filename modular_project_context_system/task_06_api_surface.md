# Task 06: API Surface Catalog

## Prerequisites
- Read: `shared_instructions.md`
- **REQUIRED**: Output from Task 02 (Directory Structure)
- Access to route/controller files

## Time Estimate
15 minutes

## Objective
Document all API endpoints with complete specifications including methods, paths, authentication, inputs, and outputs.

## Dependencies
- **GENERATES**: Complete API endpoint catalog
- **CONSUMES**: Task 02 output (file locations)

## Instructions

### Step 1: Locate API Files
Using Task 02 output, find route/controller files in:
- `api/`, `routes/`, `controllers/` directories
- Route definition files
- Controller classes

### Step 2: Extract Endpoint Information
For each endpoint, document:
- **HTTP Method**: GET, POST, PUT, DELETE, PATCH
- **Path**: URL path with parameters
- **Handler**: Controller method or function name
- **Authentication**: Required auth type
- **Input**: Request body, query params, path params
- **Output**: Response structure
- **Purpose**: What the endpoint does

### Step 3: Document Authentication
For each endpoint, identify:
- **None**: Public endpoint
- **JWT**: JWT Bearer token required
- **API Key**: API key header required
- **JWT+Owner**: Must be authenticated AND own the resource
- **JWT+Admin**: Must be authenticated AND have admin role

### Step 4: Map Input/Output Schemas
Document request and response formats:
- Request body fields and types
- Query parameters
- Path parameters
- Response object structure
- Status codes returned

### Step 5: Identify Authorization Rules
Document role-based access:
- Guest permissions
- User permissions
- Admin permissions
- Resource ownership rules

### Step 6: Group by Resource
Organize endpoints by resource:
- Auth endpoints
- User endpoints
- Order endpoints
- Product endpoints
- etc.

## Output Format

Generate the following markdown section:

```markdown
## API Endpoints

### REST API

#### Authentication Endpoints
| Method | Path | Handler | Auth | Input | Output | Purpose |
|--------|------|---------|------|-------|--------|---------|
| POST | /api/auth/login | AuthController.login | None | {email, password} | {token, user} | User login |
| POST | /api/auth/register | AuthController.register | None | {email, password, name} | {user} | User registration |
| POST | /api/auth/refresh | AuthController.refresh | JWT | - | {token} | Refresh access token |
| POST | /api/auth/logout | AuthController.logout | JWT | - | {success} | User logout |

#### User Endpoints
| Method | Path | Handler | Auth | Input | Output | Purpose |
|--------|------|---------|------|-------|--------|---------|
| GET | /api/users/:id | UserController.show | JWT | path:id | {user} | Get user by ID |
| PUT | /api/users/:id | UserController.update | JWT+Owner | path:id, body:{name,email} | {user} | Update user profile |
| DELETE | /api/users/:id | UserController.delete | JWT+Admin | path:id | {success} | Delete user account |
| GET | /api/users | UserController.index | JWT+Admin | query:{page,limit,search} | {users[], meta} | List all users |

[Continue for all endpoints...]

### Authentication
- **Type**: JWT Bearer Token
- **Header**: `Authorization: Bearer <token>`
- **Token Expiry**: [24 hours|7 days|etc]
- **Refresh Mechanism**: [Via /api/auth/refresh|Automatic|None]
- **Token Location**: [Authorization header|Cookie|Both]

### Authorization Rules
| Role | Permissions |
|------|-------------|
| guest | Register, Login |
| user | Read own data, Create orders, Update own profile |
| admin | All user permissions + Manage all users, View all orders, Manage products |

### Common Response Formats

**Success Response (200 OK):**
```json
{
  "success": true,
  "data": { ... },
  "message": "Operation successful"
}
```

**Error Response (4xx/5xx):**
```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Human readable message",
    "details": { ... }
  }
}
```

**Paginated Response:**
```json
{
  "success": true,
  "data": [...],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 150,
    "pages": 8
  }
}
```

### Status Codes
- **200 OK**: Successful request
- **201 Created**: Resource created successfully
- **400 Bad Request**: Invalid input
- **401 Unauthorized**: Authentication required
- **403 Forbidden**: Insufficient permissions
- **404 Not Found**: Resource not found
- **409 Conflict**: Resource conflict (e.g., duplicate email)
- **422 Unprocessable Entity**: Validation failed
- **500 Internal Server Error**: Server error
```

## HTTP Method Conventions

### GET
- Retrieve resources
- Idempotent (multiple calls same result)
- No request body
- Success: 200 OK

### POST
- Create new resources
- Not idempotent
- Request body required
- Success: 201 Created

### PUT
- Update entire resource
- Idempotent
- Request body required
- Success: 200 OK

### PATCH
- Partial resource update
- Idempotent
- Request body with only changed fields
- Success: 200 OK

### DELETE
- Remove resources
- Idempotent
- No request body
- Success: 200 OK or 204 No Content

## Authentication Types

### None
```markdown
| POST | /api/auth/login | AuthController.login | None | ... |
```
Public endpoint, no authentication required

### JWT
```markdown
| GET | /api/users/:id | UserController.show | JWT | ... |
```
Requires valid JWT token in Authorization header

### JWT+Owner
```markdown
| PUT | /api/users/:id | UserController.update | JWT+Owner | ... |
```
Requires JWT AND user must own the resource (e.g., user.id == :id)

### JWT+Admin
```markdown
| DELETE | /api/users/:id | UserController.delete | JWT+Admin | ... |
```
Requires JWT AND user must have admin role

### API Key
```markdown
| GET | /api/external/data | ExternalController.data | API Key | ... |
```
Requires API key in header (e.g., X-API-Key)

## Quality Checklist
- [ ] All endpoints are documented
- [ ] Methods (GET, POST, etc.) are correct
- [ ] Paths include parameter placeholders (:id, :slug)
- [ ] Handler functions reference actual files (from Task 02)
- [ ] Auth requirements are specific (not just "required")
- [ ] Input format is documented (body, query, path)
- [ ] Output format is documented
- [ ] Purpose describes what the endpoint does
- [ ] Common response formats are shown
- [ ] Authorization roles are defined

## Input/Output Format Examples

### Simple Input (Path Parameter)
```markdown
Input: path:id
```

### Query Parameters
```markdown
Input: query:{page, limit, status, search}
```

### Request Body
```markdown
Input: body:{email, password, name}
```

### Combined Input
```markdown
Input: path:id, body:{name, email}, query:{include_orders}
```

### Simple Output
```markdown
Output: {user}
```

### Detailed Output
```markdown
Output: {user:{id, email, name, created_at}}
```

### Array Output
```markdown
Output: {users[], meta:{page, total}}
```

## Complete Example Output

```markdown
## API Endpoints

### REST API

#### Authentication Endpoints
| Method | Path | Handler | Auth | Input | Output | Purpose |
|--------|------|---------|------|-------|--------|---------|
| POST | /api/auth/login | AuthController.login | None | body:{email, password} | {token, user} | Authenticate user and return JWT |
| POST | /api/auth/register | AuthController.register | None | body:{email, password, name} | {user, token} | Create new user account |
| POST | /api/auth/refresh | AuthController.refresh | JWT | - | {token} | Refresh expired access token |
| POST | /api/auth/logout | AuthController.logout | JWT | - | {success:true} | Invalidate user session |
| POST | /api/auth/forgot-password | AuthController.forgotPassword | None | body:{email} | {success:true} | Send password reset email |
| POST | /api/auth/reset-password | AuthController.resetPassword | None | body:{token, password} | {success:true} | Reset password with token |

**Handler Locations:**
- `AuthController.login` → `src/api/controllers/AuthController.js:25`
- `AuthController.register` → `src/api/controllers/AuthController.js:68`
- `AuthController.refresh` → `src/api/controllers/AuthController.js:112`

#### User Endpoints
| Method | Path | Handler | Auth | Input | Output | Purpose |
|--------|------|---------|------|-------|--------|---------|
| GET | /api/users/:id | UserController.show | JWT | path:id, query:{include_orders?} | {user} | Get user details by ID |
| PUT | /api/users/:id | UserController.update | JWT+Owner | path:id, body:{name?, email?} | {user} | Update user profile |
| DELETE | /api/users/:id | UserController.delete | JWT+Admin | path:id | {success:true} | Delete user account |
| GET | /api/users | UserController.index | JWT+Admin | query:{page?, limit?, search?, role?} | {users[], meta} | List all users with pagination |
| GET | /api/users/me | UserController.me | JWT | - | {user} | Get current authenticated user |

**Handler Locations:**
- `UserController` → `src/api/controllers/UserController.js`

#### Order Endpoints
| Method | Path | Handler | Auth | Input | Output | Purpose |
|--------|------|---------|------|-------|--------|---------|
| GET | /api/orders | OrderController.index | JWT | query:{page?, limit?, status?} | {orders[], meta} | List user's orders |
| POST | /api/orders | OrderController.create | JWT | body:{items[], payment_method} | {order} | Create new order |
| GET | /api/orders/:id | OrderController.show | JWT+Owner | path:id | {order, items[]} | Get order details with items |
| PUT | /api/orders/:id/cancel | OrderController.cancel | JWT+Owner | path:id | {order} | Cancel pending order |
| GET | /api/admin/orders | OrderController.adminIndex | JWT+Admin | query:{page?, limit?, user_id?, status?} | {orders[], meta} | Admin: List all orders |

**Handler Locations:**
- `OrderController` → `src/api/controllers/OrderController.js`

#### Product Endpoints
| Method | Path | Handler | Auth | Input | Output | Purpose |
|--------|------|---------|------|-------|--------|---------|
| GET | /api/products | ProductController.index | None | query:{page?, limit?, search?, category?} | {products[], meta} | List available products |
| GET | /api/products/:id | ProductController.show | None | path:id | {product} | Get product details |
| POST | /api/products | ProductController.create | JWT+Admin | body:{name, description, price, stock, sku} | {product} | Admin: Create product |
| PUT | /api/products/:id | ProductController.update | JWT+Admin | path:id, body:{name?, price?, stock?} | {product} | Admin: Update product |
| DELETE | /api/products/:id | ProductController.delete | JWT+Admin | path:id | {success:true} | Admin: Delete product |

**Handler Locations:**
- `ProductController` → `src/api/controllers/ProductController.js`

### Authentication
- **Type**: JWT Bearer Token
- **Header**: `Authorization: Bearer <token>`
- **Token Expiry**: 24 hours (86400 seconds)
- **Refresh Mechanism**: Via POST /api/auth/refresh (token valid for 7 days)
- **Token Location**: Authorization header
- **Token Payload**:
  ```json
  {
    "userId": 123,
    "email": "user@example.com",
    "role": "user",
    "iat": 1234567890,
    "exp": 1234654290
  }
  ```

### Authorization Rules
| Role | Permissions |
|------|-------------|
| guest | Register, Login, View products, Forgot/reset password |
| user | All guest permissions + View own profile, Update own profile, Create orders, View own orders, Cancel own pending orders |
| admin | All user permissions + View all users, Delete users, View all orders (any user), Create/update/delete products |

**Resource Ownership Rules:**
- Users can only view/edit their own profile (except admins)
- Users can only view/cancel their own orders (except admins)
- Only admins can manage products
- Only admins can view other users' data

### Common Response Formats

**Success Response (200 OK):**
```json
{
  "success": true,
  "data": {
    "id": 123,
    "name": "John Doe"
  },
  "message": "User retrieved successfully"
}
```

**Created Response (201 Created):**
```json
{
  "success": true,
  "data": {
    "id": 456,
    "name": "New Order"
  },
  "message": "Order created successfully"
}
```

**Error Response (400 Bad Request):**
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": {
      "email": "Email is required",
      "password": "Password must be at least 8 characters"
    }
  }
}
```

**Unauthorized Response (401):**
```json
{
  "success": false,
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Authentication required"
  }
}
```

**Paginated Response (GET /api/orders):**
```json
{
  "success": true,
  "data": [
    { "id": 1, "total": 99.99, "status": "completed" },
    { "id": 2, "total": 149.99, "status": "pending" }
  ],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 47,
    "pages": 3
  }
}
```

### Status Codes
- **200 OK**: Successful GET, PUT, DELETE request
- **201 Created**: Successful POST request, resource created
- **204 No Content**: Successful DELETE with no response body
- **400 Bad Request**: Invalid input, malformed request
- **401 Unauthorized**: Missing or invalid authentication token
- **403 Forbidden**: Valid auth but insufficient permissions
- **404 Not Found**: Resource does not exist
- **409 Conflict**: Resource conflict (e.g., duplicate email)
- **422 Unprocessable Entity**: Validation failed
- **429 Too Many Requests**: Rate limit exceeded
- **500 Internal Server Error**: Unexpected server error

### API Statistics
- **Total Endpoints**: 23
- **Public Endpoints**: 5 (Auth: 4, Products: 1)
- **Authenticated Endpoints**: 18
- **Admin-Only Endpoints**: 7
- **Resources**: 4 (Auth, Users, Orders, Products)

### Rate Limiting
- **Limit**: 100 requests per 15 minutes per IP
- **Window**: Sliding window
- **Headers**:
  - `X-RateLimit-Limit`: 100
  - `X-RateLimit-Remaining`: 95
  - `X-RateLimit-Reset`: 1234567890 (Unix timestamp)
- **Exceeded Response**: 429 Too Many Requests

### Versioning
- **Strategy**: URL path versioning
- **Current Version**: v1
- **Format**: `/api/v1/...` (currently omitted, defaults to v1)
- **Deprecation Policy**: 6 months notice before removing old version
```

## Notes for Downstream Tasks
- Task 07 (Config & Security) will reference authentication mechanisms
- Task 08 (Critical Workflows) will trace requests through these endpoints
