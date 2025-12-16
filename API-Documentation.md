# API Documentation

Complete REST API reference for Rotation Ready backend.

## Base URL

- **Development**: `http://localhost:5000/api/v1`
- **Production**: `https://your-app.onrender.com/api/v1`

## Authentication

Most endpoints require JWT authentication. Include the token in the `Authorization` header:

```
Authorization: Bearer <your_jwt_token>
```

### Obtaining a Token

1. Register a user via `/auth/register`
2. Login via `/auth/login` to receive a JWT token
3. Use the token in subsequent requests

---

## Authentication Endpoints

### Register User

Create a new user account.

**Endpoint**: `POST /auth/register`

**Request Body**:
```json
{
  "email": "user@minerva.edu",
  "password": "SecurePass123!",
  "first_name": "John",
  "last_name": "Doe"
}
```

**Response** (201 Created):
```json
{
  "message": "Registration successful. Please verify your email.",
  "user": {
    "id": 1,
    "email": "user@minerva.edu",
    "first_name": "John",
    "last_name": "Doe",
    "is_verified": false
  }
}
```

**Errors**:
- `400` - Invalid email format or password too weak
- `409` - Email already registered

---

### Login

Authenticate and receive JWT token.

**Endpoint**: `POST /auth/login`

**Request Body**:
```json
{
  "email": "user@minerva.edu",
  "password": "SecurePass123!"
}
```

**Response** (200 OK):
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": 1,
    "email": "user@minerva.edu",
    "first_name": "John",
    "last_name": "Doe",
    "is_verified": true
  }
}
```

**Errors**:
- `401` - Invalid credentials
- `403` - Account not verified

---

### Verify Email

Verify user email with verification code.

**Endpoint**: `POST /auth/verify`

**Request Body**:
```json
{
  "email": "user@minerva.edu",
  "code": "123456"
}
```

**Response** (200 OK):
```json
{
  "message": "Email verified successfully",
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Errors**:
- `400` - Invalid or expired code
- `404` - User not found

---

### Resend Verification Code

Request a new verification code.

**Endpoint**: `POST /auth/resend-verification`

**Request Body**:
```json
{
  "email": "user@minerva.edu"
}
```

**Response** (200 OK):
```json
{
  "message": "Verification code resent"
}
```

---

## Category Endpoints

### List All Categories

Get all available categories.

**Endpoint**: `GET /category/`

**Authentication**: Required

**Response** (200 OK):
```json
{
  "categories": [
    {
      "id": 1,
      "name": "Furniture",
      "description": "Beds, chairs, tables, etc.",
      "icon_url": "/icons/furniture.svg"
    },
    {
      "id": 2,
      "name": "Electronics",
      "description": "Laptops, phones, accessories",
      "icon_url": "/icons/electronics.svg"
    }
  ]
}
```

---

### Get Category by ID

Get details of a specific category.

**Endpoint**: `GET /category/<int:category_id>`

**Authentication**: Required

**Response** (200 OK):
```json
{
  "id": 1,
  "name": "Furniture",
  "description": "Beds, chairs, tables, etc.",
  "icon_url": "/icons/furniture.svg",
  "item_count": 15
}
```

**Errors**:
- `404` - Category not found

---

## Item Endpoints

### List All Items

Get all items with optional filtering.

**Endpoint**: `GET /item/`

**Authentication**: Required

**Query Parameters**:
- `category_id` (int, optional) - Filter by category
- `city_id` (int, optional) - Filter by rotation city
- `user_id` (int, optional) - Filter by owner
- `page` (int, optional, default: 1) - Page number
- `per_page` (int, optional, default: 20) - Items per page

**Example**: `GET /item/?category_id=1&city_id=2&page=1`

**Response** (200 OK):
```json
{
  "items": [
    {
      "id": 1,
      "title": "IKEA Desk",
      "description": "Well-maintained wooden desk",
      "price": 50.00,
      "category": {
        "id": 1,
        "name": "Furniture"
      },
      "city": {
        "id": 2,
        "name": "Berlin"
      },
      "owner": {
        "id": 1,
        "first_name": "John",
        "last_name": "Doe"
      },
      "tags": [
        {
          "tag_id": 1,
          "tag_name": "Condition",
          "value": "Good"
        }
      ],
      "images": [],
      "created_at": "2024-12-01T10:30:00Z"
    }
  ],
  "total": 1,
  "page": 1,
  "per_page": 20,
  "total_pages": 1
}
```

---

### Get Item by ID

Get details of a specific item.

**Endpoint**: `GET /item/<int:item_id>`

**Authentication**: Required

**Response** (200 OK):
```json
{
  "id": 1,
  "title": "IKEA Desk",
  "description": "Well-maintained wooden desk, perfect for studying",
  "price": 50.00,
  "category": {
    "id": 1,
    "name": "Furniture",
    "icon_url": "/icons/furniture.svg"
  },
  "city": {
    "id": 2,
    "name": "Berlin",
    "country": "Germany"
  },
  "owner": {
    "id": 1,
    "email": "john@minerva.edu",
    "first_name": "John",
    "last_name": "Doe"
  },
  "tags": [
    {
      "tag_id": 1,
      "tag_name": "Condition",
      "value_id": 1,
      "value": "Good"
    },
    {
      "tag_id": 2,
      "tag_name": "Delivery",
      "value_id": 3,
      "value": "Pickup Only"
    }
  ],
  "images": [
    {
      "id": 1,
      "url": "https://example.com/images/desk1.jpg"
    }
  ],
  "created_at": "2024-12-01T10:30:00Z",
  "updated_at": "2024-12-01T10:30:00Z"
}
```

**Errors**:
- `404` - Item not found

---

### Create Item

Create a new item listing.

**Endpoint**: `POST /item/`

**Authentication**: Required

**Request Body**:
```json
{
  "title": "IKEA Desk",
  "description": "Well-maintained wooden desk",
  "price": 50.00,
  "category_id": 1,
  "city_id": 2,
  "tags": [
    {
      "tag_id": 1,
      "value_id": 1
    },
    {
      "tag_id": 2,
      "value_id": 3
    }
  ]
}
```

**Response** (201 Created):
```json
{
  "message": "Item created successfully",
  "item": {
    "id": 1,
    "title": "IKEA Desk",
    "description": "Well-maintained wooden desk",
    "price": 50.00
  }
}
```

**Errors**:
- `400` - Invalid request body
- `404` - Category or city not found

---

### Update Item

Update an existing item.

**Endpoint**: `PUT /item/<int:item_id>`

**Authentication**: Required (must be item owner)

**Request Body**:
```json
{
  "title": "IKEA Desk - Updated",
  "price": 45.00,
  "description": "Updated description"
}
```

**Response** (200 OK):
```json
{
  "message": "Item updated successfully",
  "item": {
    "id": 1,
    "title": "IKEA Desk - Updated",
    "price": 45.00
  }
}
```

**Errors**:
- `403` - Not authorized to update this item
- `404` - Item not found

---

### Delete Item

Delete an item listing.

**Endpoint**: `DELETE /item/<int:item_id>`

**Authentication**: Required (must be item owner)

**Response** (200 OK):
```json
{
  "message": "Item deleted successfully"
}
```

**Errors**:
- `403` - Not authorized to delete this item
- `404` - Item not found

---

## Rotation City Endpoints

### List All Cities

Get all rotation cities.

**Endpoint**: `GET /rotation-city/`

**Authentication**: Required

**Response** (200 OK):
```json
{
  "cities": [
    {
      "id": 1,
      "name": "Berlin",
      "country": "Germany",
      "continent": "Europe"
    },
    {
      "id": 2,
      "name": "Buenos Aires",
      "country": "Argentina",
      "continent": "South America"
    }
  ]
}
```

---

## Tag & Value Endpoints

### List All Tags

Get all available tags for items.

**Endpoint**: `GET /tag/`

**Authentication**: Required

**Response** (200 OK):
```json
{
  "tags": [
    {
      "id": 1,
      "name": "Condition",
      "description": "Item condition"
    },
    {
      "id": 2,
      "name": "Delivery",
      "description": "Delivery options"
    }
  ]
}
```

---

### Get Tag Values

Get all possible values for a specific tag.

**Endpoint**: `GET /value/tag/<int:tag_id>`

**Authentication**: Required

**Response** (200 OK):
```json
{
  "tag_id": 1,
  "tag_name": "Condition",
  "values": [
    {
      "id": 1,
      "text_value": "New"
    },
    {
      "id": 2,
      "text_value": "Good"
    },
    {
      "id": 3,
      "text_value": "Fair"
    }
  ]
}
```

---

## User Endpoints

### Get User Profile

Get current user's profile.

**Endpoint**: `GET /user/me`

**Authentication**: Required

**Response** (200 OK):
```json
{
  "id": 1,
  "email": "user@minerva.edu",
  "first_name": "John",
  "last_name": "Doe",
  "is_verified": true,
  "created_at": "2024-11-01T10:00:00Z",
  "items_count": 5
}
```

---

### Update User Profile

Update user information.

**Endpoint**: `PUT /user/me`

**Authentication**: Required

**Request Body**:
```json
{
  "first_name": "Jane",
  "last_name": "Smith"
}
```

**Response** (200 OK):
```json
{
  "message": "Profile updated successfully",
  "user": {
    "id": 1,
    "first_name": "Jane",
    "last_name": "Smith"
  }
}
```

---

## Error Responses

All error responses follow this format:

```json
{
  "error": "Error message description",
  "code": "ERROR_CODE"
}
```

### Common HTTP Status Codes

- `200` - Success
- `201` - Created
- `400` - Bad Request (validation error)
- `401` - Unauthorized (missing or invalid token)
- `403` - Forbidden (insufficient permissions)
- `404` - Not Found
- `409` - Conflict (duplicate resource)
- `429` - Too Many Requests (rate limit exceeded)
- `500` - Internal Server Error

---

## Rate Limiting

API endpoints are rate-limited to prevent abuse:

- **General endpoints**: 100 requests per minute
- **Auth endpoints**: 10 requests per minute

Rate limit headers are included in responses:

```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1638360000
```

When rate limit is exceeded:

```json
{
  "error": "Rate limit exceeded. Please try again later.",
  "retry_after": 60
}
```

---

## Testing with curl

### Register and Login Flow

```bash
# 1. Register
curl -X POST http://localhost:5000/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@minerva.edu",
    "password": "SecurePass123!",
    "first_name": "Test",
    "last_name": "User"
  }'

# 2. Verify (if verification code is sent)
curl -X POST http://localhost:5000/api/v1/auth/verify \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@minerva.edu",
    "code": "123456"
  }'

# 3. Login
curl -X POST http://localhost:5000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@minerva.edu",
    "password": "SecurePass123!"
  }'

# Save the token from response
TOKEN="your_jwt_token_here"

# 4. Make authenticated request
curl -X GET http://localhost:5000/api/v1/category/ \
  -H "Authorization: Bearer $TOKEN"
```

---

**Next**: Learn about [Database Schema](Database-Schema.md) and [Backend Development](Backend-Development.md).
