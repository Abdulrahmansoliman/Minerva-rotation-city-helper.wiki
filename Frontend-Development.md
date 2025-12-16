# Frontend Development Guide

Complete guide to developing the frontend for Rotation Ready.

## Overview

The frontend is a modern React application built with:
- **React 19.2.0** - UI library
- **Vite** - Build tool and dev server
- **React Router 7.9.6** - Client-side routing
- **Tailwind CSS** - Utility-first CSS framework
- **Radix UI** - Accessible component primitives
- **Vitest** - Testing framework

---

## Getting Started

### Prerequisites

- Node.js 16+
- npm or yarn

### Setup

```bash
cd frontend

# Install dependencies
npm install

# Start development server
npm run dev
```

Server will start at `http://localhost:5173`

---

## Project Structure

```
frontend/src/
├── main.jsx                 # Application entry point
├── App.jsx                  # Root component
├── App.css                  # Global styles
├── index.css               # Tailwind imports
│
├── api/                     # API client layer
│   ├── client.js           # Base API client
│   ├── auth.js             # Auth endpoints
│   ├── items.js            # Item endpoints
│   └── categories.js       # Category endpoints
│
├── routes/                  # Routing
│   ├── index.jsx           # Route configuration
│   ├── ProtectedRoute.jsx # Auth guard
│   └── PublicRoute.jsx    # Public routes
│
├── features/                # Feature modules
│   ├── auth/               # Authentication
│   ├── places/             # Items/Places
│   ├── categories/         # Categories
│   ├── profile/            # User profile
│   └── verifications/      # Verifications
│
├── shared/                  # Shared components
│   ├── components/
│   │   ├── ui/             # UI primitives
│   │   ├── Layout.jsx
│   │   ├── Header.jsx
│   │   └── Footer.jsx
│   └── utils/
│
├── store/                   # State management
├── config/                  # Configuration
└── assets/                  # Static assets
```

---

## Routing

### Route Configuration

```javascript
// routes/index.jsx
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import { ProtectedRoute } from './ProtectedRoute';
import { LoginPage } from '../features/auth/pages/LoginPage';
import { ItemsPage } from '../features/places/pages/ItemsPage';

export function AppRoutes() {
  return (
    <BrowserRouter>
      <Routes>
        {/* Public routes */}
        <Route path="/login" element={<LoginPage />} />
        <Route path="/register" element={<RegisterPage />} />
        
        {/* Protected routes */}
        <Route element={<ProtectedRoute />}>
          <Route path="/" element={<ItemsPage />} />
          <Route path="/items/:id" element={<ItemDetailPage />} />
          <Route path="/profile" element={<ProfilePage />} />
        </Route>
        
        {/* 404 */}
        <Route path="*" element={<NotFoundPage />} />
      </Routes>
    </BrowserRouter>
  );
}
```

### Protected Routes

```javascript
// routes/ProtectedRoute.jsx
import { Navigate, Outlet } from 'react-router-dom';
import { useAuth } from '../features/auth/hooks/useAuth';

export function ProtectedRoute() {
  const { isAuthenticated, loading } = useAuth();
  
  if (loading) {
    return <LoadingSpinner />;
  }
  
  return isAuthenticated ? <Outlet /> : <Navigate to="/login" replace />;
}
```

---

## API Client

### Base Client

```javascript
// api/client.js
const API_BASE_URL = import.meta.env.VITE_API_URL || 'http://localhost:5000/api/v1';

class ApiClient {
  constructor() {
    this.baseURL = API_BASE_URL;
  }
  
  async request(endpoint, options = {}) {
    const url = `${this.baseURL}${endpoint}`;
    
    // Get token from localStorage
    const token = localStorage.getItem('token');
    
    const headers = {
      'Content-Type': 'application/json',
      ...options.headers,
    };
    
    if (token) {
      headers['Authorization'] = `Bearer ${token}`;
    }
    
    const config = {
      ...options,
      headers,
    };
    
    try {
      const response = await fetch(url, config);
      
      if (!response.ok) {
        const error = await response.json();
        throw new Error(error.error || 'Request failed');
      }
      
      return await response.json();
    } catch (error) {
      console.error('API Error:', error);
      throw error;
    }
  }
  
  get(endpoint, options = {}) {
    return this.request(endpoint, { ...options, method: 'GET' });
  }
  
  post(endpoint, data, options = {}) {
    return this.request(endpoint, {
      ...options,
      method: 'POST',
      body: JSON.stringify(data),
    });
  }
  
  put(endpoint, data, options = {}) {
    return this.request(endpoint, {
      ...options,
      method: 'PUT',
      body: JSON.stringify(data),
    });
  }
  
  delete(endpoint, options = {}) {
    return this.request(endpoint, { ...options, method: 'DELETE' });
  }
}

export const apiClient = new ApiClient();
```

### API Service Example

```javascript
// api/items.js
import { apiClient } from './client';

export const itemsApi = {
  // Get all items
  getItems: async (filters = {}) => {
    const queryString = new URLSearchParams(filters).toString();
    const endpoint = queryString ? `/item/?${queryString}` : '/item/';
    return await apiClient.get(endpoint);
  },
  
  // Get single item
  getItem: async (id) => {
    return await apiClient.get(`/item/${id}`);
  },
  
  // Create item
  createItem: async (data) => {
    return await apiClient.post('/item/', data);
  },
  
  // Update item
  updateItem: async (id, data) => {
    return await apiClient.put(`/item/${id}`, data);
  },
  
  // Delete item
  deleteItem: async (id) => {
    return await apiClient.delete(`/item/${id}`);
  },
};
```

---

## State Management

### Using React Hooks

```javascript
// features/places/hooks/useItems.js
import { useState, useEffect } from 'react';
import { itemsApi } from '../../../api/items';

export function useItems(filters = {}) {
  const [items, setItems] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  
  useEffect(() => {
    fetchItems();
  }, [JSON.stringify(filters)]);
  
  const fetchItems = async () => {
    try {
      setLoading(true);
      const data = await itemsApi.getItems(filters);
      setItems(data.items);
      setError(null);
    } catch (err) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  };
  
  const createItem = async (itemData) => {
    try {
      const data = await itemsApi.createItem(itemData);
      setItems([...items, data.item]);
      return data.item;
    } catch (err) {
      setError(err.message);
      throw err;
    }
  };
  
  const deleteItem = async (id) => {
    try {
      await itemsApi.deleteItem(id);
      setItems(items.filter(item => item.id !== id));
    } catch (err) {
      setError(err.message);
      throw err;
    }
  };
  
  return {
    items,
    loading,
    error,
    fetchItems,
    createItem,
    deleteItem,
  };
}
```

### Authentication Hook

```javascript
// features/auth/hooks/useAuth.js
import { createContext, useContext, useState, useEffect } from 'react';
import { authApi } from '../../../api/auth';

const AuthContext = createContext(null);

export function AuthProvider({ children }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  
  useEffect(() => {
    // Check if user is logged in
    const token = localStorage.getItem('token');
    const userData = localStorage.getItem('user');
    
    if (token && userData) {
      setUser(JSON.parse(userData));
    }
    setLoading(false);
  }, []);
  
  const login = async (email, password) => {
    const data = await authApi.login(email, password);
    localStorage.setItem('token', data.access_token);
    localStorage.setItem('user', JSON.stringify(data.user));
    setUser(data.user);
  };
  
  const logout = () => {
    localStorage.removeItem('token');
    localStorage.removeItem('user');
    setUser(null);
  };
  
  const register = async (userData) => {
    const data = await authApi.register(userData);
    return data;
  };
  
  return (
    <AuthContext.Provider value={{
      user,
      loading,
      isAuthenticated: !!user,
      login,
      logout,
      register,
    }}>
      {children}
    </AuthContext.Provider>
  );
}

export function useAuth() {
  const context = useContext(AuthContext);
  if (!context) {
    throw new Error('useAuth must be used within AuthProvider');
  }
  return context;
}
```

---

## Components

### Component Structure

Each feature module contains its own components:

```
features/places/
├── components/
│   ├── ItemCard.jsx        # Item display card
│   ├── ItemList.jsx        # List of items
│   ├── ItemForm.jsx        # Create/edit form
│   └── FilterBar.jsx       # Filter controls
├── pages/
│   ├── ItemsPage.jsx       # Main items page
│   ├── ItemDetailPage.jsx # Single item view
│   └── CreateItemPage.jsx # Create item page
└── hooks/
    └── useItems.js         # Items state hook
```

### Component Example

```javascript
// features/places/components/ItemCard.jsx
import { Card, CardHeader, CardContent } from '../../../shared/components/ui/card';
import { Button } from '../../../shared/components/ui/button';

export function ItemCard({ item, onView, onDelete }) {
  return (
    <Card className="hover:shadow-lg transition-shadow">
      <CardHeader>
        <h3 className="text-lg font-semibold">{item.title}</h3>
        <p className="text-sm text-gray-500">{item.city.name}</p>
      </CardHeader>
      
      <CardContent>
        <p className="text-gray-700 mb-4">
          {item.description?.substring(0, 100)}...
        </p>
        
        <div className="flex justify-between items-center">
          <span className="text-xl font-bold text-green-600">
            ${item.price.toFixed(2)}
          </span>
          
          <div className="space-x-2">
            <Button onClick={() => onView(item.id)} variant="outline">
              View
            </Button>
            <Button onClick={() => onDelete(item.id)} variant="destructive">
              Delete
            </Button>
          </div>
        </div>
      </CardContent>
    </Card>
  );
}
```

### Form Component

```javascript
// features/places/components/ItemForm.jsx
import { useState } from 'react';
import { Button } from '../../../shared/components/ui/button';
import { Input } from '../../../shared/components/ui/input';
import { Textarea } from '../../../shared/components/ui/textarea';
import { Select } from '../../../shared/components/ui/select';

export function ItemForm({ onSubmit, initialData = {} }) {
  const [formData, setFormData] = useState({
    title: initialData.title || '',
    description: initialData.description || '',
    price: initialData.price || 0,
    city_id: initialData.city_id || '',
    category_id: initialData.category_id || '',
  });
  
  const [errors, setErrors] = useState({});
  
  const handleChange = (field, value) => {
    setFormData({ ...formData, [field]: value });
    if (errors[field]) {
      setErrors({ ...errors, [field]: null });
    }
  };
  
  const validate = () => {
    const newErrors = {};
    
    if (!formData.title.trim()) {
      newErrors.title = 'Title is required';
    }
    
    if (formData.price < 0) {
      newErrors.price = 'Price cannot be negative';
    }
    
    if (!formData.city_id) {
      newErrors.city_id = 'City is required';
    }
    
    setErrors(newErrors);
    return Object.keys(newErrors).length === 0;
  };
  
  const handleSubmit = (e) => {
    e.preventDefault();
    
    if (validate()) {
      onSubmit(formData);
    }
  };
  
  return (
    <form onSubmit={handleSubmit} className="space-y-4">
      <div>
        <label className="block text-sm font-medium mb-1">
          Title *
        </label>
        <Input
          value={formData.title}
          onChange={(e) => handleChange('title', e.target.value)}
          placeholder="Item title"
        />
        {errors.title && (
          <p className="text-sm text-red-500 mt-1">{errors.title}</p>
        )}
      </div>
      
      <div>
        <label className="block text-sm font-medium mb-1">
          Description
        </label>
        <Textarea
          value={formData.description}
          onChange={(e) => handleChange('description', e.target.value)}
          placeholder="Describe your item"
          rows={4}
        />
      </div>
      
      <div>
        <label className="block text-sm font-medium mb-1">
          Price *
        </label>
        <Input
          type="number"
          step="0.01"
          value={formData.price}
          onChange={(e) => handleChange('price', parseFloat(e.target.value))}
          placeholder="0.00"
        />
        {errors.price && (
          <p className="text-sm text-red-500 mt-1">{errors.price}</p>
        )}
      </div>
      
      <Button type="submit" className="w-full">
        Submit
      </Button>
    </form>
  );
}
```

---

## Styling with Tailwind

### Utility Classes

```javascript
// Example component with Tailwind
function ItemCard({ item }) {
  return (
    <div className="bg-white rounded-lg shadow-md p-6 hover:shadow-xl transition-shadow">
      <h3 className="text-xl font-bold text-gray-900 mb-2">
        {item.title}
      </h3>
      <p className="text-gray-600 text-sm mb-4">
        {item.description}
      </p>
      <div className="flex items-center justify-between">
        <span className="text-2xl font-bold text-green-600">
          ${item.price}
        </span>
        <button className="px-4 py-2 bg-blue-600 text-white rounded-md hover:bg-blue-700">
          View Details
        </button>
      </div>
    </div>
  );
}
```

### Responsive Design

```javascript
<div className="
  grid 
  grid-cols-1 
  sm:grid-cols-2 
  md:grid-cols-3 
  lg:grid-cols-4 
  gap-4
">
  {items.map(item => <ItemCard key={item.id} item={item} />)}
</div>
```

---

## Environment Variables

### Configuration

```javascript
// config/constants.js
export const API_BASE_URL = import.meta.env.VITE_API_URL || 'http://localhost:5000/api/v1';
export const APP_NAME = 'Rotation Ready';
export const MAX_FILE_SIZE = 5 * 1024 * 1024; // 5MB
```

### .env File

```env
# .env.local
VITE_API_URL=http://localhost:5000/api/v1
```

Production:
```env
# .env.production
VITE_API_URL=https://your-api.onrender.com/api/v1
```

---

## Testing

### Component Tests

```javascript
// __tests__/ItemCard.test.jsx
import { render, screen, fireEvent } from '@testing-library/react';
import { ItemCard } from '../ItemCard';

describe('ItemCard', () => {
  const mockItem = {
    id: 1,
    title: 'Test Item',
    description: 'Test description',
    price: 50.00,
    city: { name: 'Berlin' }
  };
  
  it('renders item information', () => {
    render(<ItemCard item={mockItem} />);
    
    expect(screen.getByText('Test Item')).toBeInTheDocument();
    expect(screen.getByText('$50.00')).toBeInTheDocument();
    expect(screen.getByText('Berlin')).toBeInTheDocument();
  });
  
  it('calls onView when view button is clicked', () => {
    const onView = vi.fn();
    render(<ItemCard item={mockItem} onView={onView} />);
    
    fireEvent.click(screen.getByText('View'));
    expect(onView).toHaveBeenCalledWith(1);
  });
});
```

### Hook Tests

```javascript
// __tests__/useItems.test.js
import { renderHook, waitFor } from '@testing-library/react';
import { useItems } from '../useItems';

vi.mock('../../../api/items');

describe('useItems', () => {
  it('fetches items on mount', async () => {
    const { result } = renderHook(() => useItems());
    
    expect(result.current.loading).toBe(true);
    
    await waitFor(() => {
      expect(result.current.loading).toBe(false);
    });
    
    expect(result.current.items).toHaveLength(2);
  });
});
```

---

## Best Practices

### 1. Component Organization

- Keep components small and focused
- Extract reusable logic into hooks
- Use composition over inheritance

### 2. Performance

```javascript
import { memo, useMemo, useCallback } from 'react';

// Memoize expensive computations
const sortedItems = useMemo(() => {
  return items.sort((a, b) => a.price - b.price);
}, [items]);

// Memoize callbacks
const handleClick = useCallback(() => {
  // handler logic
}, [dependencies]);

// Memoize components
export const ItemCard = memo(function ItemCard({ item }) {
  // component logic
});
```

### 3. Error Handling

```javascript
function ItemsPage() {
  const { items, loading, error } = useItems();
  
  if (loading) return <LoadingSpinner />;
  if (error) return <ErrorMessage message={error} />;
  
  return <ItemList items={items} />;
}
```

### 4. Accessibility

```javascript
// Use semantic HTML
<button aria-label="Delete item">🗑️</button>

// Add ARIA attributes
<input
  type="text"
  aria-required="true"
  aria-invalid={!!error}
  aria-describedby="error-message"
/>

// Focus management
<button ref={buttonRef} autoFocus>
  Submit
</button>
```

---

**Next**: Learn about [API Documentation](API-Documentation.md) and [Testing Guide](Testing-Guide.md).
