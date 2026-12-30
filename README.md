# Team Task Manager

A full-stack team task management application built with **Python, Flask, JWT authentication and SQLAlchemy**. The application provides user authentication, role-based permissions, project organization, task assignment, progress tracking and dashboard analytics.

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white)](https://www.sqlalchemy.org/)
[![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)](https://jwt.io/)
[![Railway](https://img.shields.io/badge/Deployed_on-Railway-0B0D0E?style=for-the-badge&logo=railway&logoColor=white)](https://railway.app/)

---

## Live Application

**Live Demo:** https://web-production-78641.up.railway.app

The application includes authentication, project and task workflows, and a dashboard for monitoring team activity.

---

## Key Features

### Authentication and Access Control
- User registration and login.
- JWT-based authentication.
- Password hashing using Flask-Bcrypt.
- Admin and member roles.
- Protected API routes.
- Role-based restrictions on administrative operations.

### Project Management
- Create projects.
- Retrieve project listings.
- Associate projects with their owners.
- Store project names, descriptions and creation timestamps.

### Task Management
- Create tasks within projects.
- Assign tasks to users.
- Retrieve tasks assigned to the authenticated user.
- Update task status.
- Track task completion.

### Dashboard Analytics
- Total project count.
- Total task count.
- Tasks assigned to the current user.
- Completed tasks assigned to the current user.

---

## Technology Stack

| Layer | Technologies |
|---|---|
| Backend | Python, Flask |
| Authentication | Flask-JWT-Extended, Flask-Bcrypt |
| ORM | Flask-SQLAlchemy |
| Database | SQLite locally, PostgreSQL-compatible configuration |
| Frontend | HTML, CSS, JavaScript |
| API | Flask Blueprint, JSON |
| CORS | Flask-CORS |
| Deployment | Railway, Gunicorn |

---

## Application Architecture

The application follows a modular Flask backend structure:

- **Application layer:** Initializes Flask, extensions, database and routes.
- **Configuration layer:** Loads environment-based application and database settings.
- **Data layer:** SQLAlchemy models represent users, projects and tasks.
- **API layer:** Flask Blueprint handles authentication, project, task and dashboard requests.
- **Presentation layer:** HTML templates and static assets provide the web interface.

### Core Data Models

| Model | Main attributes |
|---|---|
| User | ID, username, email, password hash, role |
| Project | ID, name, description, owner ID, creation timestamp |
| Task | ID, title, description, status, project ID, assignee ID, creation timestamp |

---

## API Reference

All routes are served by the Flask application. Protected routes require a valid JWT access token.

### Authentication

| Method | Endpoint | Description | Authentication |
|---|---|---|---|
| POST | `/auth/register` | Register a user | No |
| POST | `/auth/login` | Authenticate and receive a JWT | No |

### Projects

| Method | Endpoint | Description | Authentication |
|---|---|---|---|
| POST | `/projects` | Create a project (admin only) | JWT |
| GET | `/projects` | Retrieve projects | JWT |

### Tasks

| Method | Endpoint | Description | Authentication |
|---|---|---|---|
| POST | `/tasks` | Create a task (admin only) | JWT |
| GET | `/tasks` | Retrieve tasks assigned to the current user | JWT |
| PUT | `/tasks/<task_id>` | Update task status | JWT |

### Dashboard

| Method | Endpoint | Description | Authentication |
|---|---|---|---|
| GET | `/dashboard` | Retrieve dashboard statistics | JWT |

---

## Local Setup

### 1. Clone the repository

```bash
git clone https://github.com/prinithlejose153-cmyk/team-task-manager.git
cd team-task-manager
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

**Windows**
```bash
venv\Scripts\activate
```

**macOS / Linux**
```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Configure the following variables for your environment:

```env
SECRET_KEY=your-secret-key
JWT_SECRET_KEY=your-jwt-secret
DATABASE_URL=sqlite:///db.sqlite3
```

For a PostgreSQL deployment, provide the appropriate PostgreSQL connection URL through `DATABASE_URL`.

### 5. Run the application

```bash
python -m backend.app
```

The application will be available at:

```text
http://127.0.0.1:5000
```

---

## Deployment

The application is configured for Railway deployment using Gunicorn.

The repository's `Procfile` defines the production startup command:

```bash
gunicorn backend.app:app
```

The database connection is configurable through `DATABASE_URL`, allowing the application to use a PostgreSQL connection in a hosted environment.

---

## Engineering Highlights

- JWT-based authentication and protected API operations.
- Role-aware authorization using JWT claims.
- Password hashing with Flask-Bcrypt.
- Relational data modelling using SQLAlchemy.
- Modular routing through Flask Blueprints.
- Environment-driven database configuration.
- Production application serving through Gunicorn.
- Frontend and backend integration through JSON APIs and CORS.

---

## Developer

**N. Lejose Prinith**

- GitHub: https://github.com/prinithlejose153-cmyk
- LinkedIn: https://linkedin.com/in/lejose-prinith

---

*Built as a full-stack engineering project demonstrating backend API development, authentication, database integration and cloud deployment.*
