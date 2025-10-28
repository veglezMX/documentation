# Task 05: Data Model Extraction

## Prerequisites
- Read: `shared_instructions.md`
- **REQUIRED**: Output from Task 02 (Directory Structure)
- Access to model/entity files and database migrations

## Time Estimate
15 minutes

## Objective
Extract complete data schema including all entities, fields, relationships, and database structure.

## Dependencies
- **GENERATES**: Complete entity catalog with relationships
- **CONSUMES**: Task 02 output (file locations)

## Instructions

### Step 1: Locate Model Files
Using Task 02 output, find model files in:
- `models/` or `entities/` directory
- Files typically named: `User.js`, `Order.py`, `Product.java`
- ORM model definitions

### Step 2: Extract Entity Information
For each entity/model, document:
- **Entity Name**: Class/model name
- **Table Name**: Database table name
- **Location**: File path (from Task 02)
- **Fields**: All columns with types, constraints, defaults
- **Relationships**: Foreign keys, associations
- **Indexes**: Database indexes
- **Validation**: Model-level validation rules

### Step 3: Field Documentation
For each field, extract:
- **Name**: Column name
- **Type**: Data type (integer, string, date, etc.)
- **Constraints**: PK, FK, unique, not null
- **Max Length**: For strings
- **Default**: Default value
- **Auto-generated**: auto-increment, timestamps

### Step 4: Map Relationships
Document all relationships:
- **One-to-Many**: User has many Orders
- **Many-to-One**: Order belongs to User
- **Many-to-Many**: Products and Tags (via join table)
- **Foreign Keys**: Column names and references

### Step 5: Analyze Migrations
If migration files exist (from Task 02):
- Count total migrations
- Identify migration naming pattern
- Find most recent migration
- Note migration tool (Sequelize, Alembic, Flyway)

### Step 6: Create Relationship Diagram
Build an ASCII relationship tree showing:
- Entity connections
- Cardinality (1:N, N:M)
- Foreign key relationships

## Output Format

Generate the following markdown section:

```markdown
## Data Model

### Entities

#### Entity: [EntityName]
- **Table**: `[table_name]`
- **Location**: `[path from Task 02]`
- **Fields**:
  - `[field_name]` ([type], [constraints], [max:length])
  - `id` (integer, PK, auto-increment)
  - `name` (string, max:100, not null)
  - `email` (string, max:255, unique, indexed)
  - `created_at` (timestamp, auto, default: NOW())
  - `updated_at` (timestamp, auto)
- **Relationships**:
  - [relationship_type]: [RelatedEntity] (via `[foreign_key]`)
  - has_many: Order (via `user_id`)
  - belongs_to: Company (via `company_id`)
- **Indexes**: 
  - PRIMARY KEY: `id`
  - UNIQUE: `email`
  - INDEX: `created_at`, `company_id`
- **Validation**:
  - `email`: Must be valid email format
  - `name`: Required, 2-100 characters

[Repeat for all entities...]

### Relationships Summary
```tree
User (1) ──< (N) Order
Order (1) ──< (N) OrderItem
Product (1) ──< (N) OrderItem
Product (N) ──< (N) Tag [via ProductTag]
User (1) ──< (N) Session
```

### Database Migrations
- **Total**: [X] migrations
- **Version System**: [timestamp-based|sequential|custom]
- **Location**: `[path from Task 02]`
- **Latest**: `[filename of most recent migration]`
- **Migration Tool**: [Sequelize|Alembic|Flyway|Liquibase|Custom]
```

## Field Type Mapping

### Common Types
- `integer`, `int`, `bigint` → Integer numbers
- `string`, `varchar`, `text` → Text strings
- `boolean`, `bool` → True/false
- `date` → Date only
- `datetime`, `timestamp` → Date and time
- `decimal`, `float`, `numeric` → Decimal numbers
- `json`, `jsonb` → JSON data
- `enum` → Enumerated values
- `uuid` → UUID identifier
- `blob`, `binary` → Binary data

### Constraint Keywords
- `PK` = Primary Key
- `FK` = Foreign Key
- `auto-increment` = Auto-incrementing integer
- `unique` = Unique constraint
- `not null` = Cannot be null
- `indexed` = Has database index
- `default:X` = Default value X
- `auto` = Automatically managed (e.g., timestamps)

## Relationship Types

### Has Many / One to Many
```markdown
- has_many: Order (via `user_id`)
```
Means: One User has multiple Orders

### Belongs To / Many to One
```markdown
- belongs_to: User (via `user_id`)
```
Means: Order belongs to one User

### Many to Many
```markdown
- many_to_many: Tag (via `product_tags`)
```
Means: Products and Tags connected through join table

### Has One
```markdown
- has_one: Profile (via `user_id`)
```
Means: User has exactly one Profile

## Quality Checklist
- [ ] All entities are documented
- [ ] All fields have types and constraints
- [ ] String fields have max length
- [ ] All relationships are bidirectional (documented on both entities)
- [ ] Foreign key columns are identified
- [ ] Indexes are listed
- [ ] File locations reference Task 02 output
- [ ] Relationship diagram shows all connections
- [ ] Migration count and latest migration are noted

## Example Patterns

### Sequelize (Node.js)
```markdown
#### Entity: User
- **Table**: `users`
- **Location**: `src/models/User.js`
- **Fields**:
  - `id` (integer, PK, auto-increment)
  - `email` (string, max:255, unique, indexed, not null)
  - `password_hash` (string, max:60, not null)
  - `first_name` (string, max:50)
  - `last_name` (string, max:50)
  - `role` (enum: ['admin', 'user', 'guest'], default:'user')
  - `is_active` (boolean, default:true)
  - `created_at` (timestamp, auto)
  - `updated_at` (timestamp, auto)
- **Relationships**:
  - has_many: Order (via `user_id`)
  - has_many: Session (via `user_id`)
  - has_one: Profile (via `user_id`)
- **Indexes**: 
  - PRIMARY KEY: `id`
  - UNIQUE: `email`
  - INDEX: `role`, `is_active`, `created_at`
- **Validation**:
  - `email`: isEmail validator
  - `password_hash`: minimum 60 characters
  - `role`: must be one of enum values
```

### Django (Python)
```markdown
#### Entity: User
- **Table**: `auth_user`
- **Location**: `app/models/user.py`
- **Fields**:
  - `id` (integer, PK, auto-increment)
  - `email` (string, max:254, unique, not null)
  - `password` (string, max:128, not null)
  - `username` (string, max:150, unique, not null)
  - `first_name` (string, max:150, optional)
  - `last_name` (string, max:150, optional)
  - `is_active` (boolean, default:true)
  - `is_staff` (boolean, default:false)
  - `date_joined` (timestamp, auto)
- **Relationships**:
  - has_many: Order (via `user_id`)
  - has_one: Profile (OneToOne, via `user_id`)
- **Indexes**:
  - PRIMARY KEY: `id`
  - UNIQUE: `email`, `username`
- **Validation**:
  - `email`: EmailValidator
  - `username`: alphanumeric + @.+-_
```

## Complete Example Output

```markdown
## Data Model

### Entities

#### Entity: User
- **Table**: `users`
- **Location**: `src/models/User.js`
- **Fields**:
  - `id` (integer, PK, auto-increment)
  - `email` (string, max:255, unique, indexed, not null)
  - `password_hash` (string, max:60, not null)
  - `name` (string, max:100, not null)
  - `role` (enum: ['admin', 'user'], default:'user')
  - `is_active` (boolean, default:true)
  - `created_at` (timestamp, auto)
  - `updated_at` (timestamp, auto)
- **Relationships**:
  - has_many: Order (via `user_id`)
  - has_many: Session (via `user_id`)
- **Indexes**: 
  - PRIMARY KEY: `id`
  - UNIQUE: `email`
  - INDEX: `role`, `created_at`
- **Validation**:
  - `email`: Must be valid email format
  - `name`: Required, 2-100 characters
  - `role`: Must be 'admin' or 'user'

#### Entity: Order
- **Table**: `orders`
- **Location**: `src/models/Order.js`
- **Fields**:
  - `id` (integer, PK, auto-increment)
  - `user_id` (integer, FK -> users.id, indexed, not null)
  - `status` (enum: ['pending', 'processing', 'completed', 'cancelled'], default:'pending')
  - `total` (decimal, precision:10 scale:2, not null)
  - `currency` (string, max:3, default:'USD')
  - `payment_method` (enum: ['card', 'paypal', 'bank'], not null)
  - `notes` (text, optional)
  - `created_at` (timestamp, auto)
  - `updated_at` (timestamp, auto)
- **Relationships**:
  - belongs_to: User (via `user_id`)
  - has_many: OrderItem (via `order_id`)
- **Indexes**: 
  - PRIMARY KEY: `id`
  - FOREIGN KEY: `user_id` -> users(id)
  - INDEX: `user_id`, `status`, `created_at`
- **Validation**:
  - `total`: Must be positive
  - `currency`: ISO 4217 code
  - `user_id`: Must reference existing user

#### Entity: OrderItem
- **Table**: `order_items`
- **Location**: `src/models/OrderItem.js`
- **Fields**:
  - `id` (integer, PK, auto-increment)
  - `order_id` (integer, FK -> orders.id, indexed, not null)
  - `product_id` (integer, FK -> products.id, indexed, not null)
  - `quantity` (integer, not null, min:1)
  - `unit_price` (decimal, precision:10 scale:2, not null)
  - `subtotal` (decimal, precision:10 scale:2, not null)
  - `created_at` (timestamp, auto)
- **Relationships**:
  - belongs_to: Order (via `order_id`)
  - belongs_to: Product (via `product_id`)
- **Indexes**: 
  - PRIMARY KEY: `id`
  - FOREIGN KEY: `order_id` -> orders(id)
  - FOREIGN KEY: `product_id` -> products(id)
  - INDEX: `order_id`, `product_id`
- **Validation**:
  - `quantity`: Must be >= 1
  - `unit_price`: Must be positive
  - `subtotal`: Calculated as quantity * unit_price

#### Entity: Product
- **Table**: `products`
- **Location**: `src/models/Product.js`
- **Fields**:
  - `id` (integer, PK, auto-increment)
  - `name` (string, max:200, not null)
  - `description` (text, optional)
  - `price` (decimal, precision:10 scale:2, not null)
  - `stock` (integer, default:0, not null)
  - `sku` (string, max:50, unique, indexed)
  - `is_active` (boolean, default:true)
  - `created_at` (timestamp, auto)
  - `updated_at` (timestamp, auto)
- **Relationships**:
  - has_many: OrderItem (via `product_id`)
- **Indexes**: 
  - PRIMARY KEY: `id`
  - UNIQUE: `sku`
  - INDEX: `is_active`, `created_at`
- **Validation**:
  - `name`: Required, 2-200 characters
  - `price`: Must be positive
  - `stock`: Must be >= 0
  - `sku`: Alphanumeric, no spaces

#### Entity: Session
- **Table**: `sessions`
- **Location**: `src/models/Session.js`
- **Fields**:
  - `id` (string, max:128, PK)
  - `user_id` (integer, FK -> users.id, indexed, optional)
  - `data` (json, not null)
  - `expires_at` (timestamp, indexed, not null)
  - `created_at` (timestamp, auto)
- **Relationships**:
  - belongs_to: User (via `user_id`, optional for guest sessions)
- **Indexes**: 
  - PRIMARY KEY: `id`
  - FOREIGN KEY: `user_id` -> users(id)
  - INDEX: `user_id`, `expires_at`
- **Validation**:
  - `expires_at`: Must be in the future

### Relationships Summary
```tree
User (1) ──< (N) Order
User (1) ──< (N) Session
Order (1) ──< (N) OrderItem
Product (1) ──< (N) OrderItem
```

**Relationship Details:**
- One User can have many Orders (1:N)
- One User can have many Sessions (1:N)
- One Order can have many OrderItems (1:N)
- One Product can appear in many OrderItems (1:N)
- Each Order belongs to one User
- Each OrderItem belongs to one Order
- Each OrderItem references one Product

### Database Migrations
- **Total**: 28 migrations
- **Version System**: timestamp-based (YYYYMMDDHHMMSS_description.js)
- **Location**: `migrations/`
- **Latest**: `20250924135823_add_payment_method_to_orders.js`
- **Migration Tool**: Sequelize CLI 6.6.0
- **Migration Commands**:
  - Run: `npm run migrate`
  - Rollback: `npm run migrate:undo`
  - Status: `npm run migrate:status`

### Schema Statistics
- **Total Tables**: 5 (users, orders, order_items, products, sessions)
- **Total Columns**: 37 across all tables
- **Foreign Keys**: 4 (order_items.order_id, order_items.product_id, orders.user_id, sessions.user_id)
- **Unique Constraints**: 3 (users.email, products.sku, sessions.id)
- **Indexed Columns**: 12 (for query optimization)
- **Enum Fields**: 3 (users.role, orders.status, orders.payment_method)
```

## Notes for Downstream Tasks
- Task 06 (API Surface) will reference these entities for input/output schemas
- Task 08 (Critical Workflows) will trace database operations through these entities
