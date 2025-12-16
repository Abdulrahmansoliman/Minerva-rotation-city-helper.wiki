# Testing Guide

Comprehensive testing documentation for Rotation Ready.

## Overview

The project has extensive test coverage across both backend and frontend:

- **Backend**: 230+ tests using Pytest
- **Frontend**: Vitest with React Testing Library
- **Coverage Target**: >80%

---

## Backend Testing

### Running Tests

#### All Tests
```bash
cd backend
pytest
```

#### Specific Test File
```bash
pytest tests/unit/test_user.py
```

#### Specific Test Class
```bash
pytest tests/unit/test_user.py::TestUserRepository
```

#### Specific Test Function
```bash
pytest tests/unit/test_user.py::TestUserRepository::test_create_user
```

#### By Marker/Category
```bash
# Unit tests only
pytest -m unit

# Integration tests only
pytest -m integration

# API tests
pytest -m api

# Service tests
pytest -m service

# Repository tests
pytest -m repository

# Auth tests
pytest -m auth
```

#### With Verbose Output
```bash
pytest -v
```

#### With Coverage Report
```bash
pytest --cov=app --cov-report=html
```

Coverage report will be generated in `htmlcov/index.html`.

#### Watch Mode (Re-run on Changes)
```bash
pytest-watch
# or
ptw
```

---

### Test Organization

```
tests/
├── conftest.py                      # Shared fixtures
├── __init__.py
│
├── fixtures/                        # Reusable test data
│   ├── __init__.py
│   ├── user_fixtures.py            # User factory fixtures
│   ├── item_fixtures.py            # Item factory fixtures
│   ├── category_fixtures.py        # Category fixtures
│   ├── item_verification_fixtures.py
│   └── verification_fixtures.py
│
├── unit/                            # Unit tests
│   ├── __init__.py
│   ├── test_models.py              # Model tests
│   ├── test_repositories.py        # Repository tests
│   └── test_services.py            # Service tests
│
└── integration/                     # Integration tests
    ├── __init__.py
    ├── test_auth_routes.py         # Auth endpoint tests
    ├── test_category_routes.py     # Category endpoint tests
    ├── test_item_routes.py         # Item endpoint tests
    ├── test_user_routes.py         # User endpoint tests
    ├── test_verification_routes.py # Verification endpoint tests
    ├── test_rotation_city_routes.py
    ├── test_tag_routes.py
    ├── test_value_routes.py
    ├── test_login_service.py
    ├── test_registration_service.py
    ├── test_token_service.py
    ├── test_verification_code_service.py
    ├── test_rate_limiting.py
    └── test_rate_limiting_api.py
```

---

### Available Fixtures

Defined in `conftest.py`:

#### Core Fixtures

**`app`** (session scope)
- Flask application instance
- Configured for testing
- Database created fresh for test session

**`client`** (function scope)
- Test client for making HTTP requests
- Automatically includes app context

**`db`** (function scope)
- Database session
- Rolled back after each test

#### User Fixtures

**`test_user`**
- Creates a verified test user
- Email: `test@minerva.edu`
- Password: `TestPass123!`

**`test_user_unverified`**
- Creates unverified user

**`auth_headers`**
- Authentication headers with JWT token
- For authenticated requests

**`sample_users`**
- Creates multiple test users

#### Item Fixtures

**`test_item`**
- Creates a sample item
- Associated with test_user

**`test_items`**
- Creates multiple test items

**`test_category`**
- Creates a test category

**`test_city`**
- Creates a rotation city

#### Verification Fixtures

**`verification_code`**
- Creates a verification code
- For email verification tests

---

### Writing Tests

#### Unit Test Example

```python
# tests/unit/test_user_service.py
import pytest
from app.services.user_service import UserService

@pytest.mark.unit
class TestUserService:
    
    def test_create_user(self, db):
        """Test creating a new user"""
        service = UserService(db)
        
        user_data = {
            'email': 'newuser@minerva.edu',
            'password': 'SecurePass123!',
            'first_name': 'New',
            'last_name': 'User'
        }
        
        user = service.create_user(user_data)
        
        assert user.id is not None
        assert user.email == 'newuser@minerva.edu'
        assert user.first_name == 'New'
        assert user.is_verified is False
    
    def test_create_user_duplicate_email(self, db, test_user):
        """Test creating user with duplicate email fails"""
        service = UserService(db)
        
        with pytest.raises(ValueError) as exc_info:
            service.create_user({
                'email': test_user.email,
                'password': 'Pass123!',
                'first_name': 'Duplicate',
                'last_name': 'User'
            })
        
        assert 'already exists' in str(exc_info.value)
```

#### Integration Test Example

```python
# tests/integration/test_item_routes.py
import pytest
import json

@pytest.mark.integration
@pytest.mark.api
class TestItemRoutes:
    
    def test_get_items(self, client, test_items, auth_headers):
        """Test GET /api/v1/item/ returns items"""
        response = client.get(
            '/api/v1/item/',
            headers=auth_headers
        )
        
        assert response.status_code == 200
        data = json.loads(response.data)
        assert 'items' in data
        assert len(data['items']) > 0
    
    def test_create_item(self, client, auth_headers, test_category, test_city):
        """Test POST /api/v1/item/ creates new item"""
        item_data = {
            'title': 'New Test Item',
            'description': 'Test description',
            'price': 25.00,
            'category_id': test_category.id,
            'city_id': test_city.id
        }
        
        response = client.post(
            '/api/v1/item/',
            headers=auth_headers,
            data=json.dumps(item_data),
            content_type='application/json'
        )
        
        assert response.status_code == 201
        data = json.loads(response.data)
        assert data['item']['title'] == 'New Test Item'
    
    def test_create_item_unauthorized(self, client, test_category, test_city):
        """Test creating item without auth fails"""
        item_data = {
            'title': 'Unauthorized Item',
            'category_id': test_category.id,
            'city_id': test_city.id
        }
        
        response = client.post(
            '/api/v1/item/',
            data=json.dumps(item_data),
            content_type='application/json'
        )
        
        assert response.status_code == 401
```

---

### Test Markers

Use pytest markers to categorize tests:

```python
# Mark as unit test
@pytest.mark.unit
def test_something():
    pass

# Mark as integration test
@pytest.mark.integration
def test_api_endpoint():
    pass

# Mark as API test
@pytest.mark.api
def test_rest_endpoint():
    pass

# Mark as service test
@pytest.mark.service
def test_service_method():
    pass

# Mark as slow test
@pytest.mark.slow
def test_expensive_operation():
    pass
```

Run specific markers:
```bash
pytest -m "unit and not slow"
pytest -m "integration or api"
```

---

### Mocking

#### Mocking External Services

```python
from unittest.mock import Mock, patch

def test_send_email(test_user):
    """Test email sending with mock"""
    with patch('app.services.email.email_service.send_email') as mock_send:
        mock_send.return_value = True
        
        from app.services.verification_service import VerificationService
        service = VerificationService(db)
        
        result = service.send_verification_email(test_user)
        
        assert result is True
        mock_send.assert_called_once()
```

#### Mocking Database

```python
def test_repository_method():
    """Test repository with mocked database"""
    mock_db = Mock()
    mock_query = Mock()
    mock_db.query.return_value = mock_query
    mock_query.filter_by.return_value.first.return_value = test_user
    
    from app.repositories.implementations.user_repository import UserRepository
    repo = UserRepository(mock_db)
    
    user = repo.find_by_email('test@minerva.edu')
    
    assert user == test_user
    mock_db.query.assert_called_once()
```

---

### Test Best Practices

#### 1. Follow AAA Pattern

```python
def test_example():
    # Arrange - Set up test data
    user_data = {'email': 'test@test.com'}
    
    # Act - Perform the action
    result = create_user(user_data)
    
    # Assert - Verify the result
    assert result.email == 'test@test.com'
```

#### 2. Use Descriptive Names

```python
# Good
def test_create_user_with_duplicate_email_raises_error():
    pass

# Bad
def test_user():
    pass
```

#### 3. Test One Thing

```python
# Good - Single assertion
def test_user_email_is_saved():
    user = create_user({'email': 'test@test.com'})
    assert user.email == 'test@test.com'

def test_user_is_not_verified_by_default():
    user = create_user({'email': 'test@test.com'})
    assert user.is_verified is False

# Bad - Multiple unrelated assertions
def test_user():
    user = create_user({'email': 'test@test.com'})
    assert user.email == 'test@test.com'
    assert user.is_verified is False
    assert user.created_at is not None
```

#### 4. Use Fixtures for Common Data

```python
# conftest.py
@pytest.fixture
def test_user(db):
    user = User(email='test@test.com')
    db.add(user)
    db.commit()
    return user

# test_something.py
def test_with_user(test_user):
    assert test_user.email == 'test@test.com'
```

#### 5. Clean Up After Tests

Fixtures with cleanup:

```python
@pytest.fixture
def temp_file():
    file = open('temp.txt', 'w')
    yield file
    file.close()
    os.remove('temp.txt')
```

---

## Frontend Testing

### Running Tests

```bash
cd frontend

# Run all tests
npm test

# Run tests in watch mode
npm run test:watch

# Run with coverage
npm run test:coverage

# Run specific test file
npm test -- src/components/ItemCard.test.jsx

# Run tests for specific feature
npm run test:feature:auth
```

### Test Structure

```
tests/
├── setup.js                # Test setup and mocks
├── unit/                   # Component unit tests
├── integration/            # Feature integration tests
├── api/                    # API client tests
└── services/              # Service tests
```

### Testing Components

```javascript
// ItemCard.test.jsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { ItemCard } from './ItemCard';

describe('ItemCard', () => {
  const mockItem = {
    id: 1,
    title: 'Test Item',
    price: 50.00,
    description: 'Test description'
  };

  it('renders item information', () => {
    render(<ItemCard item={mockItem} />);
    
    expect(screen.getByText('Test Item')).toBeInTheDocument();
    expect(screen.getByText('$50.00')).toBeInTheDocument();
  });

  it('calls onClick when clicked', async () => {
    const handleClick = vi.fn();
    render(<ItemCard item={mockItem} onClick={handleClick} />);
    
    await userEvent.click(screen.getByText('Test Item'));
    
    expect(handleClick).toHaveBeenCalledWith(mockItem);
  });
});
```

### Testing Hooks

```javascript
// useAuth.test.js
import { renderHook, act } from '@testing-library/react';
import { useAuth } from './useAuth';

describe('useAuth', () => {
  it('logs in user successfully', async () => {
    const { result } = renderHook(() => useAuth());
    
    await act(async () => {
      await result.current.login('test@test.com', 'password');
    });
    
    expect(result.current.user).toBeDefined();
    expect(result.current.isAuthenticated).toBe(true);
  });
});
```

### Mocking API Calls

```javascript
// setup.js or test file
import { vi } from 'vitest';

vi.mock('../api/items', () => ({
  getItems: vi.fn(() => Promise.resolve([
    { id: 1, title: 'Item 1' },
    { id: 2, title: 'Item 2' }
  ]))
}));
```

---

## Test Coverage

### Viewing Coverage

#### Backend
```bash
cd backend
pytest --cov=app --cov-report=html
open htmlcov/index.html
```

#### Frontend
```bash
cd frontend
npm run test:coverage
open coverage/index.html
```

### Coverage Goals

- **Overall**: >80%
- **Critical paths** (auth, payment): >95%
- **Utilities**: >70%

---

## Continuous Integration

Tests run automatically on:
- Every pull request
- Every push to main branch

GitHub Actions workflow (`.github/workflows/test.yml`):

```yaml
name: Tests

on: [push, pull_request]

jobs:
  backend-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Set up Python
        uses: actions/setup-python@v2
        with:
          python-version: 3.11
      - name: Install dependencies
        run: |
          cd backend
          pip install -r requirements.txt
      - name: Run tests
        run: |
          cd backend
          pytest --cov=app
  
  frontend-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Setup Node
        uses: actions/setup-node@v2
        with:
          node-version: 16
      - name: Install dependencies
        run: |
          cd frontend
          npm install
      - name: Run tests
        run: |
          cd frontend
          npm test
```

---

## Debugging Tests

### Backend

```python
# Add breakpoint
import pdb; pdb.set_trace()

# Or use pytest
pytest --pdb  # Drop into debugger on failure
pytest -x     # Stop on first failure
```

### Frontend

```javascript
// Add console.log or debugger
console.log('Debug info:', variable);
debugger;

// Use VS Code debugger with launch.json
```

---

**Next**: Learn about [Backend Development](Backend-Development.md) and [Frontend Development](Frontend-Development.md).
