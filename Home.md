### Home Page
The Rotation City Guide is a full-stack web application that helps users find and verify trusted local places such as restaurants, coworking spaces, gyms, and cafes in their rotation cities.
Users can explore community-verified listings, filter by categories or tags, and contribute their own discoveries.

The platform combines:
	• Flask + SQLAlchemy (Backend) — for data models, authentication, and APIs
	• React + TypeScript (Frontend) — for interactive UI and state management
	• Optional AI Integration — future chatbot and analytics services

The system follows a modular architecture:
#Backend (Flask API)
├── api/              → Endpoints (v1/)
├── models/           → SQLAlchemy ORM models
├── services/         → Business logic (auth, places, analytics)
├── repositories/     → Database access layer
├── schemas/          → Validation via Pydantic / Marshmallow
├── utils/            → Helpers (email, distance, validators)
├── config/           → Environment configs (dev, prod, test)
└── extensions.py     → DB, cache, and other service init

#Frontend (React)
├── features/         → Feature modules (auth, places, categories, etc.)
├── shared/           → Common components, hooks, and utils
├── store/            → Redux store setup
├── routes/           → Route definitions
├── types/            → TypeScript type definitions
└── config/           → Constants & environment variables

The core features are:
#User Management
	•Magic link–based login and registration
	•Minerva-domain email restriction
	•City selection upon registration

#Rotation Cities
	•Backend API endpoint: GET /api/v1/rotation_cities
	•Each user belongs to one city

#Items (Core Entity)
	•Represents any discoverable place (restaurant, gym, coworking space, etc.)
	•Each item includes:
	•Unique ID
	•Optional location + walking distance
	•Associated rotation city
	•Creator (user)

#Tags & Attributes with flexible metadata supporting:
	•Boolean (e.g., Halal → true/false)
	•String (e.g., “Open late”)
	•Numeric (e.g., “Minimum price: 15”)

#Verifications
	•Users can verify items to indicate trust
	•Tracks verifier, item, timestamp, and verification count


Current development Increments:
Configure app + code structure
Registration (Minerva email restriction)
Login (Magic link)
Place CRUD + verification
Filters & search

