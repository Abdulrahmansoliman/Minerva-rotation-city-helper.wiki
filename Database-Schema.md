# Database Schema

Complete database schema documentation for Rotation Ready.

## Overview

The application uses **SQLAlchemy ORM** with:
- **SQLite** for development
- **PostgreSQL** for production (Render deployment)

## Entity Relationship Diagram

```
┌─────────────────┐
│      User       │
└────────┬────────┘
         │ 1
         │
         │ *
┌────────▼────────┐         ┌─────────────────┐
│      Item       │────*────│  CategoryItem   │────*────│   Category    │
└────────┬────────┘         └─────────────────┘         └───────────────┘
         │ *                                                    │
         │                                                      │ icon_url
         │                  ┌─────────────────┐               │
         │                  │ItemTagValue     │               │
         └──────*───────────┤                 │               │
                           │  tag_id         │───────────────┘
                           │  value_id       │
                           └────────┬────────┘
                                   │ *
                    ┌──────────────┼──────────────┐
                    │ *            │ *            │
            ┌───────▼─────┐ ┌──────▼──────┐     │
            │     Tag     │ │    Value    │     │
            └─────────────┘ └─────────────┘     │
                                                 │
┌────────────────┐                              │
│ RotationCity   │──────────────────────────────┘
└────────────────┘     1

┌──────────────────┐         ┌───────────────────┐
│ VerificationCode │────*────│    Verification   │
└──────────────────┘         └───────────────────┘
         │                            │
         │ *                          │ *
         └────────────────┬───────────┘
                         │ 1
                  ┌──────▼──────┐
                  │    User     │
                  └─────────────┘
```

## Tables

### 1. User

Stores user account information.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | Integer | PK, Auto-increment | Unique user identifier |
| `email` | String(120) | Unique, Not Null | User email address |
| `password_hash` | String(255) | Not Null | Hashed password (bcrypt) |
| `first_name` | String(50) | Not Null | User's first name |
| `last_name` | String(50) | Not Null | User's last name |
| `is_verified` | Boolean | Default: False | Email verification status |
| `created_at` | DateTime | Default: now() | Account creation timestamp |
| `updated_at` | DateTime | Default: now() | Last update timestamp |

**Relationships**:
- One-to-Many with `Item` (items owned)
- One-to-Many with `VerificationCode`
- One-to-Many with `Verification`

**Indexes**:
- `idx_user_email` on `email` (for login queries)

**Model**: [user.py](backend/app/models/user.py)

---

### 2. RotationCity

Minerva rotation cities where items are located.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | Integer | PK, Auto-increment | Unique city identifier |
| `name` | String(100) | Unique, Not Null | City name |
| `country` | String(100) | Not Null | Country name |
| `continent` | String(50) | Nullable | Continent name |
| `created_at` | DateTime | Default: now() | Record creation timestamp |

**Relationships**:
- One-to-Many with `Item`

**Example Data**:
```sql
INSERT INTO rotation_city (name, country, continent) VALUES
('Berlin', 'Germany', 'Europe'),
('Buenos Aires', 'Argentina', 'South America'),
('Hyderabad', 'India', 'Asia'),
('London', 'United Kingdom', 'Europe'),
('San Francisco', 'United States', 'North America'),
('Seoul', 'South Korea', 'Asia'),
('Taipei', 'Taiwan', 'Asia');
```

**Model**: [rotation_city.py](backend/app/models/rotation_city.py)

---

### 3. Category

Categories for organizing items.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | Integer | PK, Auto-increment | Unique category identifier |
| `name` | String(100) | Unique, Not Null | Category name |
| `description` | Text | Nullable | Category description |
| `icon_url` | String(255) | Nullable | URL/path to category icon |
| `created_at` | DateTime | Default: now() | Record creation timestamp |

**Relationships**:
- Many-to-Many with `Item` (through `CategoryItem`)

**Example Data**:
```sql
INSERT INTO category (name, description, icon_url) VALUES
('Furniture', 'Beds, chairs, tables, desks', '/icons/furniture.svg'),
('Electronics', 'Laptops, phones, accessories', '/icons/electronics.svg'),
('Kitchen', 'Cookware, utensils, appliances', '/icons/kitchen.svg'),
('Textiles', 'Bedding, towels, curtains', '/icons/textiles.svg'),
('Bathroom', 'Toiletries, accessories', '/icons/bathroom.svg');
```

**Model**: [category.py](backend/app/models/category.py)

---

### 4. Item

Items listed by users.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | Integer | PK, Auto-increment | Unique item identifier |
| `title` | String(200) | Not Null | Item title |
| `description` | Text | Nullable | Detailed description |
| `price` | Float | Nullable | Item price (0 for free) |
| `owner_id` | Integer | FK → User.id, Not Null | Item owner |
| `city_id` | Integer | FK → RotationCity.id, Not Null | Item location |
| `created_at` | DateTime | Default: now() | Creation timestamp |
| `updated_at` | DateTime | Default: now() | Last update timestamp |

**Relationships**:
- Many-to-One with `User` (owner)
- Many-to-One with `RotationCity` (location)
- Many-to-Many with `Category` (through `CategoryItem`)
- Many-to-Many with `Tag` and `Value` (through `ItemTagValue`)

**Indexes**:
- `idx_item_owner` on `owner_id`
- `idx_item_city` on `city_id`
- `idx_item_created` on `created_at` (for sorting)

**Model**: [item.py](backend/app/models/item.py)

---

### 5. CategoryItem

Association table linking items to categories (many-to-many).

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | Integer | PK, Auto-increment | Unique identifier |
| `item_id` | Integer | FK → Item.id, Not Null | Item reference |
| `category_id` | Integer | FK → Category.id, Not Null | Category reference |

**Constraints**:
- `UNIQUE(item_id, category_id)` - Prevent duplicate associations

**Indexes**:
- `idx_category_item_item` on `item_id`
- `idx_category_item_category` on `category_id`

**Model**: [category_item.py](backend/app/models/category_item.py)

---

### 6. Tag

Tags for item properties (e.g., "Condition", "Delivery").

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | Integer | PK, Auto-increment | Unique tag identifier |
| `name` | String(100) | Unique, Not Null | Tag name |
| `description` | Text | Nullable | Tag description |
| `created_at` | DateTime | Default: now() | Creation timestamp |

**Relationships**:
- One-to-Many with `Value`
- Many-to-Many with `Item` (through `ItemTagValue`)

**Example Data**:
```sql
INSERT INTO tag (name, description) VALUES
('Condition', 'Physical condition of the item'),
('Delivery', 'Delivery/pickup options'),
('Urgency', 'How urgently the item needs to be sold'),
('Type', 'Type or subtype of the item');
```

**Model**: [tag.py](backend/app/models/tag.py)

---

### 7. Value

Possible values for tags.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | Integer | PK, Auto-increment | Unique value identifier |
| `tag_id` | Integer | FK → Tag.id, Not Null | Parent tag |
| `text_value` | String(200) | Not Null | Value text |
| `created_at` | DateTime | Default: now() | Creation timestamp |

**Relationships**:
- Many-to-One with `Tag`
- Many-to-Many with `Item` (through `ItemTagValue`)

**Constraints**:
- `UNIQUE(tag_id, text_value)` - Prevent duplicate values per tag

**Example Data**:
```sql
-- Condition values
INSERT INTO value (tag_id, text_value) VALUES
(1, 'New'),
(1, 'Like New'),
(1, 'Good'),
(1, 'Fair'),
(1, 'Poor');

-- Delivery values
INSERT INTO value (tag_id, text_value) VALUES
(2, 'Delivery Available'),
(2, 'Pickup Only'),
(2, 'Shipping Possible');
```

**Model**: [value.py](backend/app/models/value.py)

---

### 8. ItemTagValue

Association table linking items to tag-value pairs.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | Integer | PK, Auto-increment | Unique identifier |
| `item_id` | Integer | FK → Item.id, Not Null | Item reference |
| `tag_id` | Integer | FK → Tag.id, Not Null | Tag reference |
| `value_id` | Integer | FK → Value.id, Not Null | Value reference |

**Constraints**:
- `UNIQUE(item_id, tag_id)` - One value per tag per item

**Indexes**:
- `idx_item_tag_value_item` on `item_id`
- `idx_item_tag_value_tag` on `tag_id`

**Model**: [item_tag_value.py](backend/app/models/item_tag_value.py)

---

### 9. VerificationCode

Email verification codes for user accounts.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | Integer | PK, Auto-increment | Unique identifier |
| `user_id` | Integer | FK → User.id, Not Null | User reference |
| `code` | String(6) | Not Null | 6-digit verification code |
| `expires_at` | DateTime | Not Null | Expiration timestamp |
| `used` | Boolean | Default: False | Whether code was used |
| `created_at` | DateTime | Default: now() | Creation timestamp |

**Relationships**:
- Many-to-One with `User`

**Indexes**:
- `idx_verification_code_user` on `user_id`
- `idx_verification_code_code` on `code`

**Model**: [verification_code.py](backend/app/models/verification_code.py)

---

### 10. ItemVerification

Item verification requests and status.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | Integer | PK, Auto-increment | Unique identifier |
| `item_id` | Integer | FK → Item.id, Not Null | Item reference |
| `verifier_id` | Integer | FK → User.id, Nullable | Verifying user |
| `status` | Enum | Not Null | Verification status |
| `notes` | Text | Nullable | Verification notes |
| `created_at` | DateTime | Default: now() | Request timestamp |
| `verified_at` | DateTime | Nullable | Verification timestamp |

**Relationships**:
- Many-to-One with `Item`
- Many-to-One with `User` (verifier)

**Status Values**:
- `PENDING` - Awaiting verification
- `APPROVED` - Verified as legitimate
- `REJECTED` - Rejected or fraudulent
- `EXPIRED` - Verification expired

**Model**: [item_verification.py](backend/app/models/item_verification.py)

---

## Database Initialization

### Development (SQLite)

```python
from app.models import create_all_tables

# Create all tables
create_all_tables()
```

### Production (PostgreSQL)

Database is automatically created by Render using the `render.yaml` configuration.

---

## Migrations

The project uses **SQLAlchemy** with manual migrations. For schema changes:

### Adding a New Column

```python
# In models/item.py
class Item(Base):
    # ... existing columns
    is_available = Column(Boolean, default=True)  # New column
```

Then update the database:

```python
from app.models import drop_all_tables, create_all_tables

# WARNING: This deletes all data!
drop_all_tables()
create_all_tables()
```

### Production Migrations

For production, consider using **Alembic** for proper migrations:

```bash
# Install Alembic
pip install alembic

# Initialize Alembic
alembic init migrations

# Create migration
alembic revision --autogenerate -m "Add is_available to items"

# Apply migration
alembic upgrade head
```

---

## Seeding Data

Populate database with sample data:

```bash
cd backend
python seed/seed.py
```

This creates:
- 7 rotation cities
- 10 categories with icons
- 20+ tags with values
- Sample items (if uncommented)

---

## Querying Examples

### Basic Queries

```python
from app.models import User, Item, Category
from app.db import SessionLocal

db = SessionLocal()

# Get all users
users = db.query(User).all()

# Get user by email
user = db.query(User).filter_by(email="test@minerva.edu").first()

# Get items in a city
items = db.query(Item).filter_by(city_id=1).all()

# Get items by category (with join)
furniture = db.query(Item).join(CategoryItem).join(Category)\
    .filter(Category.name == "Furniture").all()
```

### Complex Queries

```python
# Get items with specific tags
from app.models import Item, ItemTagValue, Tag, Value

items = db.query(Item)\
    .join(ItemTagValue)\
    .join(Tag)\
    .join(Value)\
    .filter(Tag.name == "Condition")\
    .filter(Value.text_value == "Good")\
    .all()

# Get user's items count
user = db.query(User).filter_by(id=1).first()
items_count = db.query(Item).filter_by(owner_id=user.id).count()

# Get items with category and owner info
from sqlalchemy.orm import joinedload

items = db.query(Item)\
    .options(joinedload(Item.owner))\
    .options(joinedload(Item.categories))\
    .all()
```

---

## Database Best Practices

### 1. Use Indexes
- Add indexes on frequently queried columns
- Foreign keys should be indexed
- Sorting columns should be indexed

### 2. Use Relationships
- Define relationships in models for easier queries
- Use `lazy='select'` for better control

### 3. Avoid N+1 Queries
- Use `joinedload()` or `selectinload()` for eager loading
- Example:
  ```python
  # Bad (N+1)
  items = db.query(Item).all()
  for item in items:
      print(item.owner.name)  # Separate query for each owner
  
  # Good
  items = db.query(Item).options(joinedload(Item.owner)).all()
  for item in items:
      print(item.owner.name)  # Owner loaded with item
  ```

### 4. Use Transactions
- Wrap multiple operations in transactions
- Rollback on error

---

## Database Performance

### Connection Pooling

SQLAlchemy uses connection pooling by default:

```python
# In config/base.py
SQLALCHEMY_ENGINE_OPTIONS = {
    'pool_size': 10,
    'max_overflow': 20,
    'pool_timeout': 30,
    'pool_recycle': 1800
}
```

### Query Optimization

1. **Use SELECT specific columns**:
   ```python
   # Instead of querying full objects
   items = db.query(Item.id, Item.title).all()
   ```

2. **Limit results**:
   ```python
   items = db.query(Item).limit(20).all()
   ```

3. **Use pagination**:
   ```python
   page = 1
   per_page = 20
   items = db.query(Item).offset((page-1)*per_page).limit(per_page).all()
   ```

---

**Next**: Learn about [Backend Development](Backend-Development.md) and [API Documentation](API-Documentation.md).
