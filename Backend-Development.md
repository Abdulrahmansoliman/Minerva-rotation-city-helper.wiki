# Backend Development Guide

Complete guide to developing the backend for Rotation Ready.

## Architecture Overview

The backend follows a **layered architecture** pattern with clear separation of concerns:

```
Request → API Layer → Service Layer → Repository Layer → Database
```

### Layers Explained

1. **API Layer** (`app/api/v1/`) - HTTP endpoints, request/response handling
2. **Service Layer** (`app/services/`) - Business logic and orchestration
3. **Repository Layer** (`app/repositories/`) - Data access abstraction
4. **Model Layer** (`app/models/`) - Database schema and ORM

---

## Getting Started

### Prerequisites

- Python 3.11+
- pip
- Virtual environment tool (venv)

### Setup

```bash
cd backend

# Create virtual environment
python -m venv venv

# Activate
source venv/bin/activate  # macOS/Linux
.\venv\Scripts\activate   # Windows

# Install dependencies
pip install -r requirements.txt

# Initialize database
python -c "from app.models import create_all_tables; create_all_tables()"

# Run server
python run.py
```

Server will start at `http://localhost:5000`

---

## Project Structure

```
backend/
├── app/
│   ├── __init__.py           # App factory
│   ├── api/v1/               # API routes
│   ├── config/               # Configuration
│   ├── models/               # Database models
│   ├── repositories/         # Data access layer
│   ├── services/             # Business logic
│   └── utils/                # Utilities
├── tests/                    # Test suite
├── seed/                     # Database seeding
├── requirements.txt          # Dependencies
└── run.py                    # Entry point
```

---

## Configuration

### Environment-Based Config

Configuration is managed in `app/config/`:

**`base.py`** - Base configuration
```python
class Config:
    SECRET_KEY = os.environ.get('SECRET_KEY') or 'dev-secret-key'
    SQLALCHEMY_TRACK_MODIFICATIONS = False
    JWT_SECRET_KEY = os.environ.get('JWT_SECRET_KEY')
    
    # Mail settings
    MAIL_SERVER = 'smtp.gmail.com'
    MAIL_PORT = 587
    MAIL_USE_TLS = True
```

**`development.py`** - Development settings
```python
class DevelopmentConfig(Config):
    DEBUG = True
    SQLALCHEMY_DATABASE_URI = 'sqlite:///instance/app.db'
    SQLALCHEMY_ECHO = True  # Log SQL queries
```

**`production.py`** - Production settings
```python
class ProductionConfig(Config):
    DEBUG = False
    SQLALCHEMY_DATABASE_URI = os.environ.get('DATABASE_URL')
    # PostgreSQL URL fix for Render
    if SQLALCHEMY_DATABASE_URI and SQLALCHEMY_DATABASE_URI.startswith('postgres://'):
        SQLALCHEMY_DATABASE_URI = SQLALCHEMY_DATABASE_URI.replace('postgres://', 'postgresql://', 1)
```

**`testing.py`** - Test settings
```python
class TestingConfig(Config):
    TESTING = True
    SQLALCHEMY_DATABASE_URI = 'sqlite:///:memory:'
    WTF_CSRF_ENABLED = False
```

### Using Configuration

```python
# run.py
from app import create_app

app = create_app('development')  # or 'production', 'testing'

if __name__ == '__main__':
    app.run(debug=True)
```

---

## Models (ORM)

Models are defined using SQLAlchemy ORM in `app/models/`.

### Example Model

```python
# app/models/item.py
from datetime import datetime
from sqlalchemy import Column, Integer, String, Float, Text, DateTime, ForeignKey
from sqlalchemy.orm import relationship
from app.db import Base

class Item(Base):
    __tablename__ = 'items'
    
    # Columns
    id = Column(Integer, primary_key=True)
    title = Column(String(200), nullable=False)
    description = Column(Text)
    price = Column(Float, default=0.0)
    owner_id = Column(Integer, ForeignKey('users.id'), nullable=False)
    city_id = Column(Integer, ForeignKey('rotation_cities.id'), nullable=False)
    created_at = Column(DateTime, default=datetime.utcnow)
    updated_at = Column(DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
    
    # Relationships
    owner = relationship('User', back_populates='items')
    city = relationship('RotationCity', back_populates='items')
    categories = relationship('Category', secondary='category_items', back_populates='items')
    tags = relationship('ItemTagValue', back_populates='item')
    
    def to_dict(self):
        """Serialize model to dictionary"""
        return {
            'id': self.id,
            'title': self.title,
            'description': self.description,
            'price': self.price,
            'owner': self.owner.to_dict() if self.owner else None,
            'city': self.city.to_dict() if self.city else None,
            'created_at': self.created_at.isoformat(),
            'updated_at': self.updated_at.isoformat()
        }
```

### Relationship Types

**One-to-Many**
```python
# User has many items
class User(Base):
    items = relationship('Item', back_populates='owner')

class Item(Base):
    owner_id = Column(Integer, ForeignKey('users.id'))
    owner = relationship('User', back_populates='items')
```

**Many-to-Many**
```python
# Items have many categories through CategoryItem
class Item(Base):
    categories = relationship('Category', secondary='category_items')

class Category(Base):
    items = relationship('Item', secondary='category_items')
```

---

## Repositories

Repositories handle all database operations using the **Repository Pattern**.

### Base Repository

```python
# app/repositories/base/base_repository.py
from typing import Generic, TypeVar, Type, List, Optional
from sqlalchemy.orm import Session

T = TypeVar('T')

class BaseRepository(Generic[T]):
    def __init__(self, model: Type[T], session: Session):
        self.model = model
        self.session = session
    
    def create(self, **kwargs) -> T:
        """Create new entity"""
        instance = self.model(**kwargs)
        self.session.add(instance)
        self.session.commit()
        self.session.refresh(instance)
        return instance
    
    def find_by_id(self, id: int) -> Optional[T]:
        """Find entity by ID"""
        return self.session.query(self.model).filter_by(id=id).first()
    
    def find_all(self) -> List[T]:
        """Get all entities"""
        return self.session.query(self.model).all()
    
    def update(self, id: int, **kwargs) -> Optional[T]:
        """Update entity"""
        instance = self.find_by_id(id)
        if instance:
            for key, value in kwargs.items():
                setattr(instance, key, value)
            self.session.commit()
            self.session.refresh(instance)
        return instance
    
    def delete(self, id: int) -> bool:
        """Delete entity"""
        instance = self.find_by_id(id)
        if instance:
            self.session.delete(instance)
            self.session.commit()
            return True
        return False
```

### Specific Repository

```python
# app/repositories/implementations/item_repository.py
from app.repositories.base.base_repository import BaseRepository
from app.models.item import Item
from typing import List, Optional

class ItemRepository(BaseRepository[Item]):
    def __init__(self, session):
        super().__init__(Item, session)
    
    def find_by_owner(self, owner_id: int) -> List[Item]:
        """Find all items by owner"""
        return self.session.query(Item)\
            .filter_by(owner_id=owner_id)\
            .order_by(Item.created_at.desc())\
            .all()
    
    def find_by_city(self, city_id: int) -> List[Item]:
        """Find all items in a city"""
        return self.session.query(Item)\
            .filter_by(city_id=city_id)\
            .all()
    
    def search(self, query: str) -> List[Item]:
        """Search items by title or description"""
        search_pattern = f'%{query}%'
        return self.session.query(Item)\
            .filter(
                (Item.title.ilike(search_pattern)) |
                (Item.description.ilike(search_pattern))
            )\
            .all()
```

---

## Services

Services contain business logic and orchestrate between repositories.

### Example Service

```python
# app/services/item_service.py
from typing import List, Optional, Dict
from app.repositories.implementations.item_repository import ItemRepository
from app.repositories.implementations.category_repository import CategoryRepository
from app.models.item import Item

class ItemService:
    def __init__(self, db_session):
        self.item_repo = ItemRepository(db_session)
        self.category_repo = CategoryRepository(db_session)
    
    def create_item(self, data: Dict, owner_id: int) -> Item:
        """
        Create a new item
        
        Args:
            data: Item data (title, description, price, etc.)
            owner_id: ID of the user creating the item
        
        Returns:
            Created item
        
        Raises:
            ValueError: If validation fails
        """
        # Validate
        if not data.get('title'):
            raise ValueError('Title is required')
        
        if data.get('price', 0) < 0:
            raise ValueError('Price cannot be negative')
        
        # Create item
        item = self.item_repo.create(
            title=data['title'],
            description=data.get('description'),
            price=data.get('price', 0),
            owner_id=owner_id,
            city_id=data['city_id']
        )
        
        # Add categories
        if 'category_ids' in data:
            for category_id in data['category_ids']:
                category = self.category_repo.find_by_id(category_id)
                if category:
                    item.categories.append(category)
        
        return item
    
    def get_items_by_filters(self, filters: Dict) -> List[Item]:
        """
        Get items with filters
        
        Args:
            filters: Dictionary of filters (city_id, owner_id, etc.)
        
        Returns:
            List of items matching filters
        """
        if 'city_id' in filters:
            return self.item_repo.find_by_city(filters['city_id'])
        elif 'owner_id' in filters:
            return self.item_repo.find_by_owner(filters['owner_id'])
        else:
            return self.item_repo.find_all()
    
    def update_item(self, item_id: int, data: Dict, user_id: int) -> Optional[Item]:
        """
        Update item
        
        Args:
            item_id: Item ID to update
            data: Updated data
            user_id: User making the update
        
        Returns:
            Updated item or None
        
        Raises:
            PermissionError: If user is not the owner
        """
        item = self.item_repo.find_by_id(item_id)
        
        if not item:
            return None
        
        # Check ownership
        if item.owner_id != user_id:
            raise PermissionError('You do not have permission to update this item')
        
        # Update
        return self.item_repo.update(item_id, **data)
```

---

## API Routes

API routes handle HTTP requests and responses.

### Example Route

```python
# app/api/v1/item.py
from flask import Blueprint, request, jsonify
from flask_jwt_extended import jwt_required, get_jwt_identity
from app.services.item_service import ItemService
from app.db import SessionLocal
from app.api.v1.schemas.item_schemas import ItemCreateSchema, ItemUpdateSchema
from pydantic import ValidationError

item_bp = Blueprint('item', __name__, url_prefix='/item')

@item_bp.route('/', methods=['GET'])
@jwt_required()
def get_items():
    """
    Get all items with optional filters
    
    Query Parameters:
        - city_id (int): Filter by city
        - owner_id (int): Filter by owner
        - category_id (int): Filter by category
    
    Returns:
        JSON response with items list
    """
    db = SessionLocal()
    try:
        service = ItemService(db)
        
        # Get filters from query params
        filters = {}
        if request.args.get('city_id'):
            filters['city_id'] = int(request.args.get('city_id'))
        if request.args.get('owner_id'):
            filters['owner_id'] = int(request.args.get('owner_id'))
        
        items = service.get_items_by_filters(filters)
        
        return jsonify({
            'items': [item.to_dict() for item in items]
        }), 200
    
    finally:
        db.close()

@item_bp.route('/', methods=['POST'])
@jwt_required()
def create_item():
    """
    Create a new item
    
    Request Body:
        JSON object matching ItemCreateSchema
    
    Returns:
        JSON response with created item
    """
    db = SessionLocal()
    try:
        # Get current user
        user_id = get_jwt_identity()
        
        # Validate request
        try:
            data = ItemCreateSchema(**request.json)
        except ValidationError as e:
            return jsonify({'error': str(e)}), 400
        
        # Create item
        service = ItemService(db)
        item = service.create_item(data.dict(), user_id)
        
        return jsonify({
            'message': 'Item created successfully',
            'item': item.to_dict()
        }), 201
    
    except ValueError as e:
        return jsonify({'error': str(e)}), 400
    
    finally:
        db.close()

@item_bp.route('/<int:item_id>', methods=['PUT'])
@jwt_required()
def update_item(item_id):
    """Update an existing item"""
    db = SessionLocal()
    try:
        user_id = get_jwt_identity()
        
        # Validate request
        try:
            data = ItemUpdateSchema(**request.json)
        except ValidationError as e:
            return jsonify({'error': str(e)}), 400
        
        # Update item
        service = ItemService(db)
        item = service.update_item(item_id, data.dict(exclude_unset=True), user_id)
        
        if not item:
            return jsonify({'error': 'Item not found'}), 404
        
        return jsonify({
            'message': 'Item updated successfully',
            'item': item.to_dict()
        }), 200
    
    except PermissionError as e:
        return jsonify({'error': str(e)}), 403
    
    finally:
        db.close()

@item_bp.route('/<int:item_id>', methods=['DELETE'])
@jwt_required()
def delete_item(item_id):
    """Delete an item"""
    db = SessionLocal()
    try:
        user_id = get_jwt_identity()
        
        service = ItemService(db)
        
        # Check ownership (in service)
        item = service.item_repo.find_by_id(item_id)
        if not item:
            return jsonify({'error': 'Item not found'}), 404
        
        if item.owner_id != user_id:
            return jsonify({'error': 'Permission denied'}), 403
        
        # Delete
        service.item_repo.delete(item_id)
        
        return jsonify({'message': 'Item deleted successfully'}), 200
    
    finally:
        db.close()
```

---

## Request Validation (Pydantic)

Use Pydantic schemas for request validation:

```python
# app/api/v1/schemas/item_schemas.py
from pydantic import BaseModel, Field, validator
from typing import Optional, List

class ItemCreateSchema(BaseModel):
    title: str = Field(..., min_length=1, max_length=200)
    description: Optional[str] = None
    price: float = Field(default=0.0, ge=0)
    city_id: int = Field(..., gt=0)
    category_ids: Optional[List[int]] = []
    
    @validator('title')
    def title_not_empty(cls, v):
        if not v.strip():
            raise ValueError('Title cannot be empty')
        return v.strip()
    
    class Config:
        schema_extra = {
            'example': {
                'title': 'IKEA Desk',
                'description': 'Well-maintained desk',
                'price': 50.00,
                'city_id': 1,
                'category_ids': [1, 2]
            }
        }

class ItemUpdateSchema(BaseModel):
    title: Optional[str] = Field(None, min_length=1, max_length=200)
    description: Optional[str] = None
    price: Optional[float] = Field(None, ge=0)
    
    class Config:
        schema_extra = {
            'example': {
                'title': 'Updated Title',
                'price': 45.00
            }
        }
```

---

## Authentication & Authorization

### JWT Authentication

```python
# app/services/auth/token_service.py
from flask_jwt_extended import create_access_token
from datetime import timedelta

class TokenService:
    @staticmethod
    def generate_token(user_id: int) -> str:
        """Generate JWT token for user"""
        return create_access_token(
            identity=user_id,
            expires_delta=timedelta(days=30)
        )
```

### Protecting Routes

```python
from flask_jwt_extended import jwt_required, get_jwt_identity

@app.route('/protected', methods=['GET'])
@jwt_required()
def protected():
    user_id = get_jwt_identity()
    return jsonify({'user_id': user_id})
```

---

## Error Handling

### Global Error Handler

```python
# app/__init__.py
from flask import jsonify

def create_app(config_name='development'):
    app = Flask(__name__)
    
    # Error handlers
    @app.errorhandler(404)
    def not_found(error):
        return jsonify({'error': 'Not found'}), 404
    
    @app.errorhandler(500)
    def internal_error(error):
        return jsonify({'error': 'Internal server error'}), 500
    
    @app.errorhandler(ValidationError)
    def validation_error(error):
        return jsonify({'error': str(error)}), 400
    
    return app
```

---

## Best Practices

### 1. Use Type Hints

```python
from typing import List, Optional

def get_items(city_id: Optional[int] = None) -> List[Item]:
    pass
```

### 2. Document Functions

```python
def create_item(data: Dict, owner_id: int) -> Item:
    """
    Create a new item listing.
    
    Args:
        data: Dictionary containing item details
        owner_id: ID of the user creating the item
    
    Returns:
        The created Item instance
    
    Raises:
        ValueError: If validation fails
    """
    pass
```

### 3. Handle Errors Gracefully

```python
try:
    item = service.create_item(data, user_id)
except ValueError as e:
    return jsonify({'error': str(e)}), 400
except PermissionError as e:
    return jsonify({'error': str(e)}), 403
```

### 4. Close Database Sessions

```python
db = SessionLocal()
try:
    # Database operations
    pass
finally:
    db.close()
```

---

**Next**: Learn about [API Documentation](API-Documentation.md) and [Testing Guide](Testing-Guide.md).
