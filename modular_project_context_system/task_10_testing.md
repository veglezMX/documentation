# Task 10: Testing Infrastructure

## Prerequisites
- Read: `shared_instructions.md`
- **REQUIRED**: Output from Task 02 (Directory Structure)
- Access to test files and configuration

## Time Estimate
5 minutes

## Objective
Document testing framework, test structure, coverage, and test execution commands.

## Dependencies
- **GENERATES**: Testing documentation
- **CONSUMES**: Task 02 (test directory structure)

## Instructions

### Step 1: Identify Test Framework
From dependencies and test files:
- Test framework (Jest, Mocha, Pytest, JUnit)
- Assertion library
- Mocking library
- Coverage tool

### Step 2: Map Test Structure
Using Task 02 output:
- Test directory organization
- Types of tests (unit, integration, E2E)
- Number of test files in each category
- Test naming conventions

### Step 3: Document Test Commands
From package.json or equivalent:
- Run all tests
- Run specific test suites
- Generate coverage report
- Run in watch mode

### Step 4: Extract Coverage Information
If available:
- Overall coverage percentage
- Coverage by module/layer
- Coverage thresholds
- Uncovered critical paths

### Step 5: Test Database Setup
Document test database:
- Type and configuration
- How it's seeded
- Isolation between tests
- Cleanup strategy

## Output Format

```markdown
## Testing

### Test Framework
- **Framework**: [Jest|Mocha|Pytest|JUnit] [version]
- **Test Runner**: [Same as framework or separate]
- **Assertion Library**: [expect|chai|assert|JUnit assertions]
- **Mocking**: [jest.mock|sinon|unittest.mock|Mockito]
- **Coverage Tool**: [Jest built-in|nyc|coverage.py|JaCoCo]
- **Location**: `[path from Task 02]`

### Test Structure

```tree
tests/
├── unit/                      # Unit tests ([X] files)
│   ├── services/              # Service layer tests ([Y] files)
│   ├── repositories/          # Repository tests ([Z] files)
│   └── utils/                 # Utility function tests
├── integration/               # Integration tests ([X] files)
│   ├── api/                   # API endpoint tests ([Y] files)
│   └── database/              # Database operation tests
├── e2e/                       # End-to-end tests ([X] files)
│   └── workflows/             # Complete user flow tests
├── fixtures/                  # Test data and mocks
│   ├── users.json             # Sample user data
│   └── products.json          # Sample product data
└── setup/                     # Test configuration
    ├── setup.js               # Global test setup
    └── teardown.js            # Global test teardown
```

### Test Commands

```bash
# Run all tests
npm test

# Run tests in watch mode (development)
npm run test:watch

# Run specific test file
npm test -- UserService.test.js

# Run tests with coverage
npm run test:coverage

# Run only unit tests
npm run test:unit

# Run only integration tests
npm run test:integration

# Run E2E tests
npm run test:e2e
```

**Configuration File:** `jest.config.js` (or equivalent)

### Test Coverage

**Last Known Coverage** (run `npm run test:coverage` to update):
- **Overall**: [X%] (or [RUNTIME VERIFICATION NEEDED])
- **Statements**: [X%]
- **Branches**: [X%]
- **Functions**: [X%]
- **Lines**: [X%]

**Coverage by Module:**
| Module | Coverage | Status |
|--------|----------|--------|
| Services | [X%] | [Good|Medium|Low] |
| Controllers | [X%] | [Good|Medium|Low] |
| Repositories | [X%] | [Good|Medium|Low] |
| Utils | [X%] | [Good|Medium|Low] |
| Middleware | [X%] | [Good|Medium|Low] |

**Coverage Thresholds:**
```javascript
{
  "global": {
    "statements": 80,
    "branches": 75,
    "functions": 80,
    "lines": 80
  }
}
```

**Uncovered Critical Paths:**
- [List any critical functions/flows without tests]
- [e.g., PaymentService.handleRefund - no tests]
- [e.g., Error handling in OrderService.createOrder]

### Test Database

**Type:** PostgreSQL (separate test database)

**Configuration:**
- **Database**: test_database_name (separate from dev/prod)
- **Connection**: From TEST_DATABASE_URL env variable
- **Isolation**: Each test suite runs in transaction, rolled back after

**Setup Process:**
1. Create test database (if not exists)
2. Run all migrations to create schema
3. Seed with minimal fixture data

**Teardown Process:**
1. Rollback all transactions
2. Clear all tables (or drop/recreate database)
3. Close connections

**Seeding Strategy:**
- Minimal data in `beforeAll()` or `beforeEach()`
- Use factories for creating test data
- Each test creates only data it needs

### Test Execution

**CI/CD:**
- Tests run on every pull request
- Tests must pass before merge
- Coverage report uploaded to CodeCov (or similar)

**Local Development:**
- Watch mode for TDD workflow
- Pre-commit hook runs tests (optional)
- Fast test execution (<5 min for full suite)

**Performance:**
- **Unit Tests**: ~30-60 seconds for [X] tests
- **Integration Tests**: ~1-2 minutes for [X] tests
- **E2E Tests**: ~3-5 minutes for [X] tests
- **Total**: ~5-8 minutes for complete suite

### Test Examples

**Unit Test Example:**
```javascript
// tests/unit/services/UserService.test.js
describe('UserService', () => {
  describe('register', () => {
    it('should create user with hashed password', async () => {
      const userData = { email: 'test@example.com', password: 'pass123' };
      const user = await UserService.register(userData);
      
      expect(user.email).toBe('test@example.com');
      expect(user.password_hash).not.toBe('pass123');
      expect(user.id).toBeDefined();
    });

    it('should throw error if email exists', async () => {
      // Arrange: Create user
      await UserService.register({ email: 'test@example.com', password: 'pass' });
      
      // Act & Assert: Attempt duplicate
      await expect(
        UserService.register({ email: 'test@example.com', password: 'pass2' })
      ).rejects.toThrow('Email already exists');
    });
  });
});
```

**Integration Test Example:**
```javascript
// tests/integration/api/auth.test.js
describe('POST /api/auth/register', () => {
  it('should register new user and return token', async () => {
    const response = await request(app)
      .post('/api/auth/register')
      .send({
        email: 'newuser@example.com',
        password: 'SecurePass123!',
        name: 'New User'
      });
    
    expect(response.status).toBe(201);
    expect(response.body.success).toBe(true);
    expect(response.body.token).toBeDefined();
    expect(response.body.user.email).toBe('newuser@example.com');
  });
});
```

### Test Utilities

**Factories:** `tests/factories/`
- UserFactory: Create test users
- OrderFactory: Create test orders
- ProductFactory: Create test products

**Helpers:** `tests/helpers/`
- `createAuthToken(user)`: Generate JWT for testing
- `clearDatabase()`: Clear all tables
- `seedDatabase(data)`: Seed with test data

**Mocks:** `tests/mocks/`
- External APIs: Stripe, SendGrid, AWS S3
- Database: For isolated unit tests
```

## Quality Checklist
- [ ] Test framework and version identified
- [ ] Test directory structure matches Task 02 output
- [ ] Test counts provided for each category
- [ ] Test commands documented
- [ ] Coverage percentages provided (or marked as needing verification)
- [ ] Test database configuration documented
- [ ] Test execution time estimated
- [ ] Example tests shown (optional but helpful)

## Notes
If coverage data is not available, clearly mark as [RUNTIME VERIFICATION NEEDED - run npm run test:coverage].
