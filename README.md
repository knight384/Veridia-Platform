# Veridia Hiring Platform

A modern hiring platform that allows candidates to register, submit applications (resume upload), and track application status. HR can review, filter, and manage applications from an admin dashboard.

---

## Features

- Candidate registration and secure login  
- Multi-step application form with resume upload and validations  
- Applicant dashboard to view submissions and status  
- HR admin dashboard: filter, search, rate, change status, add comments  
- Automated email notifications for submission and status updates  
- Responsive UI and server-side validation

---

## Tech Stack

- **Frontend:** React + TypeScript, Tailwind CSS  
- **Backend:** Node.js + TypeScript, Express or NestJS  
- **Database:** PostgreSQL  
- **ORM:** Prisma  
- **File storage:** S3-compatible (local storage for dev)  
- **Auth:** JWT or session-based (cookies)  
- **Email:** SMTP / transactional email provider (SendGrid/Mailgun)  
- **Testing:** Jest, Supertest, Cypress (optional)  
- **DevOps:** Docker, GitHub Actions, Deploy to Vercel/Render/etc.

---

## Repo structure

/veridia-hiring-platform
├─ frontend/ # React app
├─ backend/ # Node/Express or NestJS API
├─ infra/ # docker-compose, deployment scripts
├─ docs/ # design screens, API docs
├─ README.md


---

## Database schema (core tables)

- `users` (id, name, email, password_hash, role, created_at)  
- `applicants` (id, user_id, phone, address, linkedin, portfolio_url, created_at)  
- `applications` (id, applicant_id, job_role, resume_url, cover_letter, answers JSON, status, applied_at)  
- `statuses` (id, name)  
- `activity_logs` (id, application_id, actor_id, action, timestamp)

---

## API Endpoints (MVP)

- `POST /api/auth/register` — register  
- `POST /api/auth/login` — login  
- `GET /api/me` — get current user profile  
- `PUT /api/me` — update profile  
- `POST /api/applications` — submit application (multipart/form-data)  
- `GET /api/applications` — applicant: list their applications  
- `GET /api/applications/:id` — get application details  
- `GET /api/admin/applications` — admin: list + filters (status, date, name)  
- `PUT /api/admin/applications/:id/status` — change status (and trigger email)  
- `POST /api/admin/applications/:id/comment` — add internal comment / log

---

## Running locally (example)

### Prerequisites
- Node.js 18+  
- PostgreSQL (or use Docker)  
- Docker & docker-compose (optional)

### Quickstart (dev)

```bash
# Backend
cd backend
cp .env.example .env
npm install
npm run dev

# Frontend
cd frontend
npm install
npm run dev
