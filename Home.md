# Minerva Rotation Cities Helper - Wiki

Welcome to the Rotation Ready wiki! This documentation provides comprehensive information about the project architecture, development, and deployment.

## Table of Contents

### Getting Started
- **[Quick Start Guide](Quick-Start-Guide.md)** - Get up and running in minutes
- **[Installation](Installation.md)** - Detailed installation instructions for backend and frontend
- **[Project Structure](Project-Structure.md)** - Understanding the codebase organization

### Development
- **[Backend Development](Backend-Development.md)** - Backend architecture, models, services, and repositories
- **[Frontend Development](Frontend-Development.md)** - React components, routing, and state management
- **[API Documentation](API-Documentation.md)** - Complete REST API reference
- **[Database Schema](Database-Schema.md)** - Database models and relationships

### Testing
- **[Testing Guide](Testing-Guide.md)** - Running and writing tests
- **[Test Coverage](Test-Coverage.md)** - Coverage reports and best practices

### Deployment
- **[Deployment Guide](Deployment-Guide.md)** - Deploy to Render and Vercel
- **[Environment Configuration](Environment-Configuration.md)** - Environment variables and configuration

### Contributing
- **[Contributing Guidelines](Contributing-Guidelines.md)** - How to contribute to the project
- **[Code Style Guide](Code-Style-Guide.md)** - Coding standards and conventions

---

## About the Project

**Rotation Ready** is a full-stack web application designed to help Minerva University students manage and share items during their rotation city experiences. Students can list items they want to sell, donate, or share with future cohorts arriving in the same cities.

### Key Features

- **Authentication & Authorization** - JWT-based secure user management
- **Item Management** - Create, read, update, and delete items
- **Categorization** - Organize items by categories with custom icons
- **Multi-City Support** - Items specific to rotation cities
- **Verification System** - Email verification for user accounts
- **Advanced Filtering** - Search and filter items by tags and values
- **Rate Limiting** - API rate limiting for security
- **Comprehensive Testing** - 230+ test cases

### Tech Stack

#### Backend
- **Framework**: Flask 3.0.0
- **ORM**: SQLAlchemy 2.0.23
- **Authentication**: Flask-JWT-Extended 4.6.0
- **Database**: SQLite (dev), PostgreSQL (production)
- **Testing**: Pytest with 230+ tests
- **Email**: Flask-Mail for verification
- **Security**: CORS, rate limiting, password hashing

#### Frontend
- **Framework**: React 19.2.0
- **Build Tool**: Vite
- **UI Library**: Radix UI components
- **Styling**: Tailwind CSS
- **Routing**: React Router 7.9.6
- **Testing**: Vitest with Testing Library

### Architecture

The application follows a **layered architecture** pattern:

```
┌─────────────────────────────────────┐
│         Frontend (React)            │
│     Components, Routes, State       │
└──────────────┬──────────────────────┘
               │ HTTP/JSON
┌──────────────▼──────────────────────┐
│      API Layer (Flask Routes)       │
│         /api/v1/auth/               │
│         /api/v1/items/              │
│         /api/v1/categories/         │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│       Service Layer                 │
│    Business Logic & Validation      │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│     Repository Layer                │
│       Data Access Logic             │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│    Database (SQLAlchemy ORM)        │
│         PostgreSQL/SQLite           │
└─────────────────────────────────────┘
```

### Quick Links

- 🐛 [Report a Bug](https://github.com/Abdulrahmansoliman/CS162-assignment-rotation-ready/issues)
- 💡 [Request a Feature](https://github.com/Abdulrahmansoliman/CS162-assignment-rotation-ready/issues)

### Contributors

This project was developed as part of CS162 at Minerva University.

---

**Next Steps**: Check out the [Quick Start Guide](Quick-Start-Guide.md) to begin development!
