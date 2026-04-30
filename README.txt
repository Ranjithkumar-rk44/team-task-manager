# TaskFlow — Team Task Manager
## Full-Stack Assignment | Ethara.AI

---

## 🔗 Live URL
https://your-app.up.railway.app   ← Replace after Railway deployment

## 🐙 GitHub Repository
https://github.com/yourusername/taskflow   ← Replace with your repo URL

---

## 📌 Project Overview
TaskFlow is a full-stack Team Task Manager built with:
- Backend: Python (Flask) REST API with SQLite/PostgreSQL database
- Frontend: Vanilla HTML/CSS/JavaScript (Single Page Application)
- Auth: JWT-based authentication with role-based access (Admin / Member)

---

## 🚀 Features Implemented

### Authentication
- User Signup with name, email, password, role selection
- User Login with JWT token generation
- Protected routes (all API endpoints require valid JWT)

### Role-Based Access Control
- Admin:
  - Create / edit / delete projects
  - Create / delete tasks
  - Add / remove project members
  - View all projects and users
  - Update any task field
- Member:
  - View projects they are assigned to
  - View and update status of tasks assigned to them
  - Cannot create projects or delete tasks

### Project Management
- Create projects (Admin only)
- View all accessible projects with progress stats
- Kanban board view (Todo / In Progress / Done columns) per project
- Member management per project

### Task Management
- Create tasks with title, description, priority, assignee, due date
- Update task status (drag-free, click-to-update)
- Delete tasks (Admin only)
- Priority levels: Low / Medium / High
- Overdue detection (due_date < today and status != Done)

### Dashboard
- Summary stats: total projects, tasks, my tasks, overdue count
- My Tasks panel (tasks assigned to logged-in user)
- Recent Activity panel
- Overdue tasks view

---

## ⚙️ Tech Stack

| Layer      | Technology                          |
|------------|-------------------------------------|
| Backend    | Python 3.12, Flask 3.0              |
| ORM        | Flask-SQLAlchemy                    |
| Database   | SQLite (dev) / PostgreSQL (prod)    |
| Auth       | Flask-JWT-Extended, bcrypt          |
| Frontend   | HTML5, CSS3, Vanilla JavaScript     |
| Deployment | Railway (backend + static frontend) |

---

## 🏃 Running Locally

### Backend
```bash
cd backend
pip install -r requirements.txt
python server.py
# Runs on http://localhost:5000
```

### Frontend
Open frontend/index.html in any browser (or serve with Live Server).

---

## 🎯 Demo Credentials
- Admin: admin@demo.com / admin123
- Member: member@demo.com / member123

---

## 🌐 Deployment on Railway

1. Create account at https://railway.app
2. New Project → Deploy from GitHub Repo
3. Set Root Directory to `backend/`
4. Add environment variables:
   - DATABASE_URL=postgresql://... (from Railway Postgres plugin)
   - JWT_SECRET=your-strong-secret-key
5. Deploy → Railway auto-detects Procfile and runs gunicorn
6. For frontend: add a second service, set Root Directory to `frontend/`
   - Or serve from same Flask app using static files

---

## 📁 Project Structure
```
taskflow/
├── backend/
│   ├── server.py          # Main Flask app (models + routes)
│   ├── requirements.txt   # Python dependencies
│   └── Procfile           # Railway/Heroku deployment config
├── frontend/
│   └── index.html         # Complete SPA frontend
└── README.txt             # This file
```

---

## 🔌 API Endpoints

### Auth
POST   /api/auth/signup    - Register new user
POST   /api/auth/login     - Login, returns JWT token
GET    /api/auth/me        - Get current user

### Users
GET    /api/users          - List all users (Auth required)

### Projects
GET    /api/projects           - List accessible projects
POST   /api/projects           - Create project (Admin)
GET    /api/projects/:id       - Get project details
PUT    /api/projects/:id       - Update project (Admin)
DELETE /api/projects/:id       - Delete project (Admin)
GET    /api/projects/:id/members   - List members
POST   /api/projects/:id/members   - Add member (Admin)
DELETE /api/projects/:id/members/:uid - Remove member (Admin)

### Tasks
GET    /api/projects/:id/tasks    - List project tasks
POST   /api/projects/:id/tasks    - Create task
GET    /api/tasks/:id             - Get task detail
PUT    /api/tasks/:id             - Update task
DELETE /api/tasks/:id             - Delete task (Admin)

### Dashboard
GET    /api/dashboard   - Summary stats, my tasks, overdue, recent

---

## ✅ All Requirements Met
[x] Authentication (Signup/Login with JWT)
[x] Project & team management (create, assign members)
[x] Task creation, assignment & status tracking
[x] Dashboard with task stats, overdue, recent activity
[x] REST API with proper structure
[x] SQLite/PostgreSQL database with relationships
[x] Proper validations on all inputs
[x] Role-based access control (Admin / Member)
[x] Deployment-ready (Railway Procfile + requirements.txt)

---

Built by Ranjith Kumar Ettaboina
ranjithkumaryadav984@gmail.com
