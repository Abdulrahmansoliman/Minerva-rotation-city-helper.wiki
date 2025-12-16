# Quick Start Guide

Get the Rotation Ready application running on your local machine in less than 10 minutes!

## Prerequisites

Before you begin, ensure you have the following installed:

- **Python 3.11+** - [Download Python](https://www.python.org/downloads/)
- **Node.js 16+** and npm - [Download Node.js](https://nodejs.org/)
- **Git** - [Download Git](https://git-scm.com/downloads/)
- A code editor (VS Code recommended)

## 1. Clone the Repository

```bash
git clone https://github.com/Abdulrahmansoliman/CS162-assignment-rotation-ready.git
cd CS162-assignment-rotation-ready
```

## 2. Backend Setup (5 minutes)

### Create Virtual Environment

```bash
cd backend
python -m venv venv
```

### Activate Virtual Environment

**On macOS/Linux:**
```bash
source venv/bin/activate
```

**On Windows (PowerShell):**
```powershell
.\venv\Scripts\activate
```

**On Windows (Command Prompt):**
```cmd
venv\Scripts\activate.bat
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Initialize Database

```bash
python -c "from app.models import create_all_tables; create_all_tables()"
```

### Run Backend Server

```bash
python run.py
```

Backend should now be running at `http://localhost:5000`

You should see:
```
 * Running on http://127.0.0.1:5000
 * Debug mode: on
```

## 3. Frontend Setup (5 minutes)

Open a **new terminal window** (keep the backend running):

```bash
cd frontend
npm install
npm run dev
```

Frontend should now be running at `http://localhost:5173`

You should see:
```
  VITE v5.x.x  ready in xxx ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
```

## 4. Verify Installation

### Test Backend API

Open your browser or use curl:

```bash
curl http://localhost:5000/api/v1/category/
```

Expected response (empty list since database is fresh):
```json
{
  "categories": []
}
```

### Test Frontend

1. Open `http://localhost:5173` in your browser
2. You should see the Rotation Ready homepage
3. Try navigating to different pages

## 5. Create Your First User

You can register a user through the frontend or via API:

### Using curl:

```bash
curl -X POST http://localhost:5000/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@minerva.edu",
    "password": "SecurePass123!",
    "first_name": "John",
    "last_name": "Doe"
  }'
```

### Using the Frontend:

1. Navigate to the registration page
2. Fill in the form
3. Click "Register"
4. Check your email for verification code (if email is configured)

## 6. Seed Sample Data (Optional)

To populate the database with sample data:

```bash
cd backend
python seed/seed.py
```

This will create:
- Sample categories (Furniture, Electronics, Kitchen, etc.)
- Sample rotation cities (Berlin, Buenos Aires, Hyderabad, etc.)
- Sample items and tags

## Common Issues & Solutions

### Issue: Port Already in Use

**Backend (Port 5000):**
```bash
# Find process using port 5000
lsof -i :5000
# Kill the process
kill -9 <PID>
```

**Frontend (Port 5173):**
```bash
# Find process using port 5173
lsof -i :5173
# Kill the process
kill -9 <PID>
```

### Issue: Module Not Found Error

Make sure your virtual environment is activated:
```bash
# Check if (venv) appears in your prompt
which python  # Should point to venv/bin/python
```

If not activated, run:
```bash
source venv/bin/activate  # macOS/Linux
.\venv\Scripts\activate   # Windows
```

### Issue: Database Errors

If you encounter database errors, try resetting:

```bash
cd backend
rm instance/app.db  # Remove existing database
python -c "from app.models import create_all_tables; create_all_tables()"
```

### Issue: npm install Fails

Try clearing npm cache:
```bash
npm cache clean --force
rm -rf node_modules package-lock.json
npm install
```

## Next Steps

- 📖 Read the [API Documentation](API-Documentation.md) to understand available endpoints
- 🏗️ Explore [Project Structure](Project-Structure.md) to understand the codebase
- 🧪 Run tests following the [Testing Guide](Testing-Guide.md)
- 🚀 Deploy your app using the [Deployment Guide](Deployment-Guide.md)

## Development Workflow

### Starting Development

```bash
# Terminal 1: Backend
cd backend
source venv/bin/activate
python run.py

# Terminal 2: Frontend
cd frontend
npm run dev
```

### Running Tests

```bash
# Backend tests
cd backend
pytest

# Frontend tests
cd frontend
npm test
```

### Code Quality

```bash
# Frontend linting
cd frontend
npm run lint
```

---

**Questions?** Check the [FAQ](FAQ.md) or [open an issue](https://github.com/Abdulrahmansoliman/CS162-assignment-rotation-ready/issues).
