# Social Media App

A full-stack social media application built with Django and React. The project is intended to provide a modern web experience for creating user profiles, publishing posts, interacting with content, and building social connections.

## Tech Stack

- **Backend:** Django, Django REST Framework
- **Frontend:** React
- **Database:** SQLite for local development, with PostgreSQL recommended for production
- **Authentication:** Token-based or JWT authentication
- **API Format:** REST

## Features

- User registration and authentication
- User profiles
- Create, edit, and delete posts
- Like and comment on posts
- Follow and unfollow users
- Personalized feed
- Responsive React interface
- REST API for frontend and future mobile clients

## Project Structure

This repository is currently prepared for a Django and React application. A common structure for the project is:

```text
social-media-app/
├── backend/              # Django project and API apps
│   ├── manage.py
│   ├── requirements.txt
│   └── ...
├── frontend/             # React application
│   ├── package.json
│   ├── src/
│   └── ...
├── README.md
└── .gitignore
```

## Getting Started

### Prerequisites

Make sure you have the following installed:

- Python 3.10+
- Node.js 18+
- npm or yarn
- Git

## Backend Setup

From the repository root:

```bash
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

The Django API should now be running at:

```text
http://127.0.0.1:8000/
```

## Frontend Setup

Open a second terminal and run:

```bash
cd frontend
npm install
npm run dev
```

The React app should now be running at the URL printed in the terminal, commonly:

```text
http://localhost:5173/
```

## Environment Variables

Create environment files for local configuration instead of committing secrets.

Example backend `.env`:

```env
SECRET_KEY=your-django-secret-key
DEBUG=True
ALLOWED_HOSTS=127.0.0.1,localhost
DATABASE_URL=sqlite:///db.sqlite3
```

Example frontend `.env`:

```env
VITE_API_BASE_URL=http://127.0.0.1:8000
```

## API Overview

Expected API resources include:

- `/api/auth/` - authentication endpoints
- `/api/users/` - user accounts and profiles
- `/api/posts/` - posts and feed data
- `/api/comments/` - post comments
- `/api/likes/` - post likes
- `/api/follows/` - follow relationships

Endpoint names may change as the backend is implemented.

## Development Workflow

1. Start the Django development server.
2. Start the React development server.
3. Build frontend features against the Django REST API.
4. Keep backend logic covered with Django tests.
5. Keep frontend UI behavior covered with component or integration tests where useful.

## Running Tests

Backend:

```bash
cd backend
source venv/bin/activate
python manage.py test
```

Frontend:

```bash
cd frontend
npm test
```

## Production Notes

For production deployment, consider:

- PostgreSQL instead of SQLite
- Environment-based Django settings
- Secure `SECRET_KEY` storage
- `DEBUG=False`
- Proper `ALLOWED_HOSTS` configuration
- Static file hosting
- CORS configuration for the frontend domain
- HTTPS

## Contributing

1. Create a new branch for your feature or fix.
2. Make focused changes.
3. Run the relevant tests.
4. Open a pull request with a clear summary.

## License

No license has been selected yet. Add one before distributing or accepting external contributions.
