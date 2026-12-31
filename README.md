# Employee Management App

A web application for managing employees, attendance, leave and user accounts.

## Features

- **Employee management:** add, update, view and delete employee details.
- **Attendance:** employee check-in, check-out and daily attendance tracking.
- **Leave management:** employees apply for leave; admins approve or reject requests.
- **User management:** admin and employee accounts with role-based access control.
- **Dashboard:** total employees, today's attendance and pending leave requests.

## Tech stack

- Frontend: React
- Backend: Node.js / Express
- Database: PostgreSQL

## Security baseline

- Email/password sign-in with hashed passwords (bcrypt/Argon2)
- JWT sessions in secure HTTP-only cookies
- Password reset flow
- Role checks on both client routes and API endpoints
