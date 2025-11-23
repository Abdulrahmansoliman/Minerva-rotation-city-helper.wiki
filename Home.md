# Rotation City Guide

The Rotation City Guide is a full-stack web application that helps users find and verify trusted local places such as restaurants, coworking spaces, gyms, and cafés in their rotation cities. Users can explore community-verified listings, filter by categories or tags, and contribute their own discoveries.

---

## Platform Overview

The platform combines:

- **Flask + SQLAlchemy (Backend)** for data models, authentication, and APIs  
- **React + TypeScript (Frontend)** for interactive UI and state management  
- Optional AI integration for future chatbot and analytics features  

---

## System Architecture
# Repository Design Philosophy

## Overview

This project follows a **layered architecture** with separation of concerns between API routes, business logic, and data access. The architecture promotes testability, maintainability, and clear boundaries between components.

## Architecture Layers

```
┌─────────────────────────────────────────────────────────┐
│                    API Routes Layer                      │
│  (Flask Blueprints - HTTP request/response handling)    │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│                   Service Layer                          │
│     (Business logic, orchestration, validation)         │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│                 Repository Layer (Partial)               │
│         (Data access abstraction - User, Auth)          │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│                    Models Layer                          │
│              (SQLAlchemy ORM definitions)               │
└─────────────────────────────────────────────────────────┘
```

## Design Patterns Used

### 1. Service Layer Pattern
**Purpose**: Encapsulate business logic and provide a clean API for controllers

**Implementation**:
- Services handle all business operations (create, read, update, delete)
- Routes delegate to services instead of accessing models directly
- Services are stateless with static methods for simplicity

**Example**:
```python
# app/services/item_service.py
class ItemService:
    @staticmethod
    def create_item(name: str, location: str, added_by_user_id: int, 
                    walking_distance: float = None) -> Item:
        new_item = Item(name=name, location=location, ...)
        db.session.add(new_item)
        db.session.commit()
        return new_item
```

**Benefits**:
- Easy to test business logic in isolation
- Routes stay thin and focused on HTTP concerns
- Business rules centralized in one place

### 2. Repository Pattern (Partial Implementation)
**Purpose**: Abstract data access logic from business logic

**Current State**: 
- Implemented for authentication domain (UserRepository, VerificationCodeRepository)
- Other services access models directly

**Implementation**:
```python
# app/repositories/user_repository.py
class UserRepository:
    @staticmethod
    def get_user_by_email(email: str) -> Optional[User]:
        return User.query.filter_by(email=email).first()
    
    @staticmethod
    def create_user(...) -> User:
        # Handle user creation logic
```

**Why Partial?**:
- Authentication requires complex data access patterns (verification codes, user status)
- CRUD operations for items/categories are simple enough for direct service→model access
- Balances architectural purity with pragmatic development speed

### 3. Schema Validation Pattern
**Purpose**: Validate and serialize request/response data

**Implementation**:
- Pydantic models for request validation and response serialization
- Schemas colocated with routes for simplicity
- `from_attributes = True` (Pydantic v2) for ORM compatibility

**Example**:
```python
class ItemResponse(BaseModel):
    item_id: int
    name: str
    location: str
    walking_distance: float | None
    
    class Config:
        from_attributes = True

# In route
return jsonify(ItemResponse.model_validate(item).model_dump()), 200
```

**Benefits**:
- Type safety and validation at API boundaries
- Automatic serialization of SQLAlchemy models
- Clear contract for API consumers

## Directory Structure

```
backend/app/
├── api/v1/              # API route handlers (Flask Blueprints)
│   ├── __init__.py      # Blueprint registration
│   ├── auth.py          # Authentication endpoints
│   ├── item.py          # Item CRUD endpoints
│   ├── user.py          # User endpoints
│   ├── categories.py    # Category endpoints
│   └── schemas/         # Shared Pydantic schemas
├── services/            # Business logic layer
│   ├── item_service.py
│   ├── user_service.py
│   ├── category_service.py
│   └── auth/            # Auth-specific services
├── repositories/        # Data access layer (partial)
│   ├── user_repository.py
│   └── verification_code_repository.py
├── models/              # SQLAlchemy ORM models
│   ├── user.py
│   ├── item.py
│   ├── category.py
│   └── ...
├── config/              # Environment configurations
└── utils/               # Shared utilities (decorators, helpers)
```

## Design Decisions & Tradeoffs

### ✅ What We Implemented

1. **Service Layer for All Routes**
   - Routes never directly query models
   - Business logic centralized and testable
   
2. **Repository Pattern for Complex Domains**
   - User authentication has dedicated repositories
   - Separates auth business logic from data access
   
3. **Pydantic for API Contracts**
   - Type-safe request/response handling
   - Automatic validation and serialization

4. **Blueprint-Based Routing**
   - Modular route organization
   - Easy to register/unregister features

### ⚠️ Intentional Simplifications

1. **Direct Model Access in Simple Services**
   - ItemService, CategoryService query models directly
   - Trade-off: Simpler code vs. full abstraction
   - Rationale: CRUD operations don't need extra layer

2. **No Interface/Abstract Base Classes**
   - Services use concrete classes, not interfaces
   - Trade-off: Less dependency inversion vs. less boilerplate
   - Rationale: Python's duck typing + small team size

3. **Static Methods in Services**
   - No dependency injection
   - Trade-off: Harder to mock vs. simpler code
   - Rationale: Integration tests preferred over unit tests with mocks

## Testing Strategy

### Integration Tests (Primary)
**Location**: `tests/integration/`

**Approach**: Test full request→service→database flow
```python
def test_create_item(client, user):
    response = client.post('/api/v1/items/', json={...})
    assert response.status_code == 201
```

**Benefits**:
- Validates entire stack works together
- Catches integration issues
- Verifies database transactions

### Fixtures for Test Data
**Location**: `tests/fixtures/`

**Pattern**: Fixtures create test data using models directly (not services)
```python
@pytest.fixture
def item(db_session, user):
    item = Item(name='Laptop', ...)
    db_session.add(item)
    db_session.commit()
    return item
```

**Rationale**:
- Fixtures need direct DB access for edge cases
- Services may validate/prevent certain test states
- Faster than going through service layer

## Future Considerations

### If the Project Scales

1. **Full Repository Pattern**
   - Create repositories for all models
   - Services depend on repository interfaces
   - Enable database abstraction (MongoDB, PostgreSQL, etc.)

2. **Dependency Injection**
   - Use dependency injection container
   - Pass repositories to services via constructor
   - Better testability with mocks

3. **Unit Tests for Services**
   - Mock repositories in service tests
   - Test business logic without database
   - Faster test execution

4. **CQRS (Command Query Responsibility Segregation)**
   - Separate read/write models
   - Optimize queries separately from commands
   - Better performance at scale

### Current Scale Assessment
- **Team Size**: Small (1-3 developers)
- **Complexity**: Medium (CRUD + authentication)
- **Performance**: Not critical
- **Verdict**: Current architecture is appropriate

## Key Principles

1. **Separation of Concerns**: Routes handle HTTP, services handle logic, models handle data
2. **DRY (Don't Repeat Yourself)**: Shared logic in services, not duplicated in routes
3. **Testability**: Integration tests validate full stack, fixtures enable easy test data creation
4. **Pragmatism over Purity**: Use patterns where they add value, avoid over-engineering
5. **Consistency**: All routes follow same pattern (route → service → model)

## References


## Core Features

### User Management

- Magic-link–based login  
- Minerva email domain restriction for registration  
- Rotation city selection during signup  

### Rotation Cities

- API endpoint: `GET /api/v1/rotation_cities`  
- Each user is associated with one rotation city  
- Places and recommendations are scoped to the user’s city  

### Items (Core Entity)

An Item represents any discoverable place (e.g., restaurant, gym, coworking space).

Each item includes:

- Unique ID  
- Optional location and walking distance (computed by backend)  
- Associated rotation city  
- Reference to the user who created it  

### Tags and Attributes

Items can have multiple tags describing their attributes. Tags are flexible and can be:

- Boolean (e.g., “Halal” → true/false)  
- String (e.g., “English friendly”)  
- Numeric (e.g., “Minimum price” → 15)  

Each tag has:

- Key (e.g., `Halal`)  
- Type (boolean, string, numeric)  
- Value (e.g., `true`, `"yes"`, `15`)  

### Verifications

Users can verify items to indicate trust. For each verification, the system records:

- The user who verified the item  
- The item that was verified  
- The timestamp of verification  

The backend also aggregates:

- Total verification count per item  
- Date of most recent verification  

---

## Configuration and Environment

### Backend environment variables (example)

- `FLASK_ENV` – Environment (`development`, `production`, etc.)  
- `DATABASE_URL` – PostgreSQL connection string  
- `SECRET_KEY` – Flask secret key  

### Frontend environment variables (example)

- `REACT_APP_API_BASE_URL` – Base URL for API (e.g., `http://localhost:5000/api/v1`)  

---

## Current Development Increments

| Feature                              | Status        |
|--------------------------------------|---------------|
| App configuration and code structure | Done          |
| Registration with Minerva email      | In progress   |
| Login via magic link                 | In progress   |
| Place CRUD and verification          | Planned next  |
| Filters and search                   | Planned       |