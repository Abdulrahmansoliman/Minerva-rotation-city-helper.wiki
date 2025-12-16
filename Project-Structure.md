# Project Structure

Understanding the codebase organization and architecture.

## Root Directory

```
CS162-assignment-rotation-ready/
├── backend/              # Flask REST API
├── frontend/             # React application
├── .github/              # GitHub configuration
│   └── CODEOWNERS       # Code ownership rules
├── render.yaml          # Render deployment config
├── DEPLOYMENT.md        # Deployment instructions
├── README.md            # Project overview
└── meetingLOG.md        # Team meeting notes
```

---

## Backend Structure

```
backend/
├── app/                          # Main application package
│   ├── __init__.py              # App factory and initialization
│   ├── api/                      # API endpoints (Controllers)
│   │   └── v1/                   # API version 1
│   │       ├── __init__.py
│   │       ├── auth/             # Authentication routes
│   │       │   ├── __init__.py
│   │       │   ├── login.py
│   │       │   ├── register.py
│   │       │   └── verify.py
│   │       ├── schemas/          # Pydantic validation schemas
│   │       │   ├── __init__.py
│   │       │   ├── auth_schemas.py
│   │       │   ├── item_schemas.py
│   │       │   └── user_schemas.py
│   │       ├── category.py       # Category endpoints
│   │       ├── item.py           # Item endpoints
│   │       ├── rotation_city.py  # City endpoints
│   │       ├── tag.py            # Tag endpoints
│   │       ├── user.py           # User endpoints
│   │       ├── value.py          # Value endpoints
│   │       └── verification.py   # Verification endpoints
│   │
│   ├── config/                   # Configuration files
│   │   ├── __init__.py
│   │   ├── base.py              # Base configuration
│   │   ├── development.py       # Development settings
│   │   ├── production.py        # Production settings
│   │   └── testing.py           # Test settings
│   │
│   ├── models/                   # Database models (ORM)
│   │   ├── __init__.py
│   │   ├── user.py              # User model
│   │   ├── item.py              # Item model
│   │   ├── category.py          # Category model
│   │   ├── category_item.py     # Category-Item association
│   │   ├── rotation_city.py     # City model
│   │   ├── tag.py               # Tag model
│   │   ├── value.py             # Value model
│   │   ├── item_tag_value.py    # Item-Tag-Value association
│   │   ├── verification_code.py # Verification code model
│   │   ├── item_verification.py # Item verification model
│   │   └── verification_stutus_enum.py  # Verification status enum
│   │
│   ├── repositories/             # Data access layer
│   │   ├── base/
│   │   │   ├── __init__.py
│   │   │   └── base_repository.py  # Base repository class
│   │   └── implementations/
│   │       ├── __init__.py
│   │       ├── user_repository.py
│   │       ├── item_repository.py
│   │       ├── category_repository.py
│   │       └── ...
│   │
│   ├── services/                 # Business logic layer
│   │   ├── auth/                 # Authentication services
│   │   │   ├── __init__.py
│   │   │   ├── login_service.py
│   │   │   ├── registration_service.py
│   │   │   └── token_service.py
│   │   ├── email/                # Email services
│   │   │   ├── __init__.py
│   │   │   └── email_service.py
│   │   ├── category_service.py
│   │   ├── item_service.py
│   │   ├── rotation_city_service.py
│   │   ├── tag_service.py
│   │   ├── user_service.py
│   │   ├── value_service.py
│   │   └── verification_service.py
│   │
│   └── utils/                    # Utility functions
│       ├── __init__.py
│       └── decorators.py         # Custom decorators
│
├── tests/                        # Test suite
│   ├── conftest.py              # Pytest configuration
│   ├── fixtures/                 # Test fixtures
│   │   ├── category_fixtures.py
│   │   ├── item_fixtures.py
│   │   ├── user_fixtures.py
│   │   └── verification_fixtures.py
│   ├── unit/                     # Unit tests
│   │   └── ...
│   └── integration/              # Integration tests
│       ├── test_auth_routes.py
│       ├── test_category_routes.py
│       ├── test_item_routes.py
│       └── ...
│
├── seed/                         # Database seeding
│   ├── seed.py                  # Seed script
│   └── categories-icons/        # Category icons
│
├── instance/                     # Instance-specific files
│   └── app.db                   # SQLite database (gitignored)
│
├── requirements.txt              # Python dependencies
├── run.py                       # Application entry point
├── pytest.ini                   # Pytest configuration
├── Procfile                     # Heroku/Render process file
├── runtime.txt                  # Python version specification
├── TESTING.md                   # Testing documentation
├── FIXTURES_GUIDE.md            # Guide for test fixtures
└── FIXTURE_BEST_PRACTICES.md    # Fixture best practices
```

### Backend Architecture Layers

#### 1. **API Layer** (`app/api/v1/`)
- **Purpose**: Handle HTTP requests and responses
- **Responsibilities**:
  - Route definition
  - Request validation (using Pydantic schemas)
  - Response formatting
  - Error handling
- **Example**: [category.py](backend/app/api/v1/category.py)

#### 2. **Service Layer** (`app/services/`)
- **Purpose**: Business logic and orchestration
- **Responsibilities**:
  - Implement business rules
  - Coordinate between repositories
  - Transaction management
  - Complex operations
- **Example**: [item_service.py](backend/app/services/item_service.py)

#### 3. **Repository Layer** (`app/repositories/`)
- **Purpose**: Data access abstraction
- **Responsibilities**:
  - Database queries
  - CRUD operations
  - Data persistence
  - Query optimization
- **Example**: Repository implementations in `implementations/`

#### 4. **Model Layer** (`app/models/`)
- **Purpose**: Data structure and ORM mapping
- **Responsibilities**:
  - Define database schema
  - Relationships between entities
  - Data validation at DB level
- **Example**: [item.py](backend/app/models/item.py)

---

## Frontend Structure

```
frontend/
├── src/
│   ├── main.jsx                 # Application entry point
│   ├── App.jsx                  # Root component
│   ├── App.css                  # Global styles
│   ├── index.css               # Tailwind imports
│   │
│   ├── api/                     # API client layer
│   │   ├── client.js           # Base API client (axios/fetch)
│   │   ├── auth.js             # Auth API calls
│   │   ├── items.js            # Item API calls
│   │   ├── categories.js       # Category API calls
│   │   └── ...
│   │
│   ├── routes/                  # Application routing
│   │   ├── index.jsx           # Route definitions
│   │   ├── ProtectedRoute.jsx # Auth guard component
│   │   └── PublicRoute.jsx    # Public route wrapper
│   │
│   ├── features/                # Feature-based modules
│   │   ├── auth/               # Authentication feature
│   │   │   ├── components/
│   │   │   │   ├── LoginForm.jsx
│   │   │   │   ├── RegisterForm.jsx
│   │   │   │   └── VerifyForm.jsx
│   │   │   ├── pages/
│   │   │   │   ├── LoginPage.jsx
│   │   │   │   └── RegisterPage.jsx
│   │   │   ├── hooks/
│   │   │   │   └── useAuth.js
│   │   │   └── services/
│   │   │       └── authService.js
│   │   │
│   │   ├── places/             # Items/Places feature
│   │   │   ├── components/
│   │   │   │   ├── ItemCard.jsx
│   │   │   │   ├── ItemList.jsx
│   │   │   │   ├── ItemForm.jsx
│   │   │   │   └── FilterBar.jsx
│   │   │   ├── pages/
│   │   │   │   ├── ItemsPage.jsx
│   │   │   │   ├── ItemDetailPage.jsx
│   │   │   │   └── CreateItemPage.jsx
│   │   │   └── hooks/
│   │   │       └── useItems.js
│   │   │
│   │   ├── categories/         # Categories feature
│   │   │   └── ...
│   │   │
│   │   ├── profile/            # User profile feature
│   │   │   └── ...
│   │   │
│   │   └── verifications/      # Verification feature
│   │       └── ...
│   │
│   ├── shared/                  # Shared components
│   │   ├── components/
│   │   │   ├── ui/             # UI primitives (shadcn/ui)
│   │   │   │   ├── button.jsx
│   │   │   │   ├── card.jsx
│   │   │   │   ├── input.jsx
│   │   │   │   ├── select.jsx
│   │   │   │   └── ...
│   │   │   ├── Layout.jsx      # App layout wrapper
│   │   │   ├── Header.jsx      # App header
│   │   │   ├── Footer.jsx      # App footer
│   │   │   └── Loading.jsx     # Loading spinner
│   │   └── utils/
│   │       └── helpers.js      # Utility functions
│   │
│   ├── store/                   # State management (if using Redux/Zustand)
│   │   ├── index.js
│   │   ├── authSlice.js
│   │   └── itemsSlice.js
│   │
│   ├── config/                  # Configuration
│   │   ├── constants.js        # App constants
│   │   └── env.js             # Environment variables
│   │
│   ├── lib/                     # External library configs
│   │   └── utils.js           # Library utilities
│   │
│   └── assets/                  # Static assets
│       ├── images/
│       └── icons/
│
├── public/                      # Public static files
│   ├── icons/                  # Category icons
│   └── favicon.ico
│
├── tests/                       # Frontend tests
│   ├── setup.js                # Test setup
│   ├── unit/                   # Unit tests
│   ├── integration/            # Integration tests
│   └── api/                    # API tests
│
├── components.json              # shadcn/ui config
├── eslint.config.js            # ESLint configuration
├── jsconfig.json               # JavaScript config
├── package.json                # npm dependencies
├── postcss.config.js           # PostCSS config
├── tailwind.config.js          # Tailwind CSS config
├── vite.config.js              # Vite build config
└── vercel.json                 # Vercel deployment config
```

### Frontend Architecture Pattern

The frontend follows a **feature-based architecture**:

#### Feature Module Structure
Each feature is self-contained:

```
feature/
├── components/      # Feature-specific components
├── pages/          # Feature pages
├── hooks/          # Custom React hooks
├── services/       # API calls for this feature
├── utils/          # Feature utilities
└── types/          # TypeScript types (if using TS)
```

#### Benefits:
- **Modularity**: Features are independent
- **Scalability**: Easy to add new features
- **Maintainability**: Clear separation of concerns
- **Testability**: Isolated testing per feature

---

## Key Directories Explained

### Backend

#### `/app/api/v1/schemas/`
Pydantic models for request/response validation:
```python
# Example: item_schemas.py
class ItemCreateSchema(BaseModel):
    title: str
    description: str
    price: float
    category_id: int
```

#### `/app/repositories/`
Database abstraction layer using Repository pattern:
```python
# Example: item_repository.py
class ItemRepository(BaseRepository):
    def find_by_category(self, category_id: int):
        return self.session.query(Item).filter_by(category_id=category_id).all()
```

#### `/app/services/`
Business logic layer:
```python
# Example: item_service.py
class ItemService:
    def create_item(self, data, user_id):
        # Validate business rules
        # Create item via repository
        # Send notifications
        pass
```

### Frontend

#### `/src/features/`
Feature-based modules for better organization:
- Each feature contains its own components, pages, hooks
- Promotes code reusability and maintainability

#### `/src/shared/components/ui/`
Reusable UI components from shadcn/ui:
- Button, Card, Input, Select, etc.
- Styled with Tailwind CSS
- Accessible by default

#### `/src/api/`
API client layer:
- Centralized API calls
- Error handling
- Request/response interceptors

---

## 📦 Configuration Files

### Backend

#### `requirements.txt`
Python dependencies for the project.

#### `pytest.ini`
Pytest configuration for testing:
```ini
[pytest]
testpaths = tests
python_files = test_*.py
python_classes = Test*
python_functions = test_*
```

#### `run.py`
Application entry point:
```python
from app import create_app

app = create_app('development')

if __name__ == '__main__':
    app.run(debug=True)
```

### Frontend

#### `package.json`
npm dependencies and scripts:
- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm test` - Run tests

#### `vite.config.js`
Vite build configuration:
```javascript
export default {
  server: {
    port: 5173,
    proxy: {
      '/api': 'http://localhost:5000'
    }
  }
}
```

#### `tailwind.config.js`
Tailwind CSS configuration for styling.

---

## Data Flow

### Request Flow (Backend)

```
HTTP Request
    ↓
API Route (Controller)
    ↓
Schema Validation (Pydantic)
    ↓
Service Layer (Business Logic)
    ↓
Repository Layer (Data Access)
    ↓
Database (SQLAlchemy ORM)
    ↓
Response
```

### Component Flow (Frontend)

```
User Action
    ↓
React Component
    ↓
Custom Hook (useItems, useAuth)
    ↓
API Service (items.js, auth.js)
    ↓
Backend API
    ↓
State Update (useState, Redux)
    ↓
UI Re-render
```

---

## Testing Structure

### Backend Tests

```
tests/
├── unit/               # Unit tests (isolated)
│   ├── test_models.py
│   ├── test_services.py
│   └── test_repositories.py
├── integration/        # Integration tests (API)
│   ├── test_auth_routes.py
│   └── test_item_routes.py
└── fixtures/          # Reusable test data
    ├── user_fixtures.py
    └── item_fixtures.py
```

### Frontend Tests

```
tests/
├── unit/              # Component unit tests
├── integration/       # Feature integration tests
├── api/              # API mock tests
└── setup.js          # Test configuration
```

---

## Additional Resources

- [Backend Development Guide](Backend-Development.md)
- [Frontend Development Guide](Frontend-Development.md)
- [API Documentation](API-Documentation.md)
- [Testing Guide](Testing-Guide.md)

---

**Next**: Deep dive into [Backend Development](Backend-Development.md) or [Frontend Development](Frontend-Development.md).
