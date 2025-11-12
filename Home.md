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

The system follows a modular architecture for maintainability, scalability, and clear separation of concerns.

### Backend (Flask API)

The backend is organized by domain with clear separation between API, services, models, repositories, and schemas. It uses PostgreSQL with SQLAlchemy and Alembic for migrations.

Key directories:

- `app/`
  - `api/` – Versioned endpoints (e.g., `v1/`)
  - `models/` – SQLAlchemy ORM models (`user.py`, `place.py`, `verification.py`, etc.)
  - `services/` – Business logic (e.g., `auth_service.py`, `place_service.py`, `verification_service.py`)
  - `repositories/` – Data access layer (`user_repository.py`, `place_repository.py`)
  - `schemas/` – Request/response validation
  - `utils/` – Helpers (email sending, distance calculation, validators)
  - `config/` – Environment-specific configuration (development, production, testing)
  - `extensions.py` – Initialization of database, cache, and other extensions

Database stack:

- PostgreSQL  
- SQLAlchemy ORM  
- Alembic migrations  

### Frontend (React + Redux + TypeScript)

The frontend uses a feature-based structure with shared components and centralized state management via Redux.

Key directories:

- `src/`
  - `features/` – Feature modules (e.g., `auth`, `places`, `categories`, `verifications`, `qna`)
  - `shared/` – Common components, hooks, and utilities
  - `store/` – Redux store setup and root reducer
  - `routes/` – Route definitions and top-level routing logic
  - `types/` – Global TypeScript types and API interfaces
  - `config/` – Constants and environment variables

---

## Frontend Routes

Below are the main routes that define navigation in the Rotation City Guide:

### Public routes

- `/` – **Home page**: Featured and verified places in the selected rotation city  
- `/login` – **Login page**: Magic-link login for Minerva users  
- `/register` – **Register page**: New user registration and rotation city selection  
- `/about` – **About page**: (Optional) explains the app’s purpose and development team  

### Places

- `/places` – **Places list**: All discoverable places with filters and sorting  
- `/places/:id` – **Place details**: Information, tags, and verification stats for a single place  
- `/add-place` – **Add place**: Form to submit a new location within the user’s city  

### User

- `/profile` – **Profile page**: User information, verified places, and contributions  
- `/settings` – **Settings page**: (Optional) user preferences and notifications  

### System

- `*` – **Not found page**: Catch-all route for undefined pages  

---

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