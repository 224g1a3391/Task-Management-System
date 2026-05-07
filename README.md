# Task Management System

This repository contains a fullstack task manager with JWT-based authentication, role-based access control, and SQLite database persistence.

## Features

- User/Admin registration and login with role selection
- Admin creates tasks and assigns them to users
- Users view their assigned tasks and mark them as completed
- Dashboard shows task statistics (total, completed, pending)
- Task CRUD: create, view, update status, delete
- Role-based access control with admin-level task management
- SQLite database for persistent data storage
- Responsive React dashboard with form validation, loading states, and error handling

## Setup

### Backend

```powershell
cd "C:\Users\saisi\Downloads\Task Management System\backend"
npm install
npm run dev
```

The backend listens on `http://localhost:4000`.

#### SMTP setup

Create a `.env` file in the `backend` folder and add SMTP settings:

```dotenv
EMAIL_HOST=smtp.example.com
EMAIL_PORT=587
EMAIL_USER=your-smtp-username
EMAIL_PASS=your-smtp-password
EMAIL_FROM=no-reply@task-manager.local
APP_URL=http://localhost:5173
```

If SMTP is not configured, the backend will log email content instead of sending real messages.

### Frontend

```powershell
cd "C:\Users\saisi\Downloads\Task Management System\frontend"
npm install
npm run dev
```

The frontend runs at `http://localhost:5173`.

## Notes

- The backend uses SQLite database for persistent data storage.
- Default accounts are pre-loaded on first run:
  - Admin: `admin / admin123`
  - User: `user1 / user123`
- The admin role allows creating and assigning tasks to users.
- Regular users can only view and update their assigned tasks.
- Registration allows selecting user or admin role.

