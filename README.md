HRMS Lite

HRMS Lite is a web-based Human Resource Management System that enables an admin to manage employee records and track daily attendance.
The application is designed as a lightweight internal HR tool with a simple, clean, and professional user interface.

Key Features
Employee Management

Add employees with unique ID, name, email, and department

View all employee records

Delete employees

Validation for required fields and email format

Attendance Management

Mark attendance by date (Present / Absent)

View attendance records for each employee

Proper handling of loading, empty, and error states

Technology Stack

Frontend: React (Vite), JavaScript, CSS

Backend: FastAPI (Python), SQLAlchemy ORM

Database: PostgreSQL (production), SQLite (local development)

Live Application

Frontend URL: https://hrmslite1.vercel.app/

GitHub Repository: https://github.com/gitsource123/hrms-lite
# Backend
cd backend
pip install -r requirements.txt
uvicorn app.main:app --reload

# Frontend
cd frontend/hrms-frontend
npm install
npm run dev

Notes & Limitations

Assumes a single admin user (no authentication)

Payroll, leave management, and advanced HR features are out of scope

Designed to demonstrate core HR operations with a production-ready structure

Author: Sonali Jaiswal

