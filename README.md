# College Event & Hackathon Management System

A full-stack MERN (MongoDB, Express, React, Node.js) portal for managing college courses, hackathons, workshops, and student schedule allotments with built-in schedule collision detection.

## Features

- **Role-Based Authentication & Institutional Email Validation**
  - Session-based authentication using `express-session` and `bcryptjs` password hashing.
  - Enforces `@vishnu.edu.in` institutional emails:
    - **Students:** `<reg_number>@vishnu.edu.in` (e.g., `21b91a0501@vishnu.edu.in`)
    - **Faculty:** `<name>@vishnu.edu.in` (alphabetic/dots only, e.g., `kiran.kumar@vishnu.edu.in`)
- **Event, Course & Hackathon Management**
  - Browse events, courses, hackathons, and workshops with participant counts and capacity tracking.
  - Faculty-only endpoints and UI to create, edit, and delete events.
- **Schedule Collision Detection & Student Allotments**
  - Faculty can allot students to events by selecting existing students or specifying a student name and registration number.
  - Real-time conflict preview (`/api/enrollments/check-conflict`) and server-side overlap validation (`hasEventOverlap`) across dates, recurring days, and time windows (`HH:MM`).
  - Prevents duplicate enrollments via a compound unique index on `(studentId, eventId)`.
- **Automatic Seed Data & In-Memory MongoDB Fallback**
  - Connects to local MongoDB (`MONGO_URI`) and automatically falls back to `mongodb-memory-server` if a local `mongod` instance is unavailable.
  - Automatically seeds sample faculty, students, events, and enrollments when the database is empty.

## Tech Stack

- **Frontend:** React 18, React Router v6, Vite 6
- **Backend:** Node.js, Express 4, Mongoose 8, `express-session`, `cookie-parser`, `bcryptjs`, `cors`, `dotenv`
- **Database:** MongoDB (with `mongodb-memory-server` fallback for zero-setup local runs)

## Project Structure

```text
.
├── backend/
│   ├── config/
│   │   └── db.js                   # MongoDB connection with in-memory fallback
│   ├── controllers/
│   │   ├── authController.js       # Register, login, logout, current user, student list
│   │   ├── enrollmentController.js # Schedule allotments & collision detection
│   │   └── eventController.js      # CRUD for courses, hackathons, workshops
│   ├── middleware/
│   │   ├── auth.js                 # isAuthenticated and isFaculty guards
│   │   └── validateEmail.js        # @vishnu.edu.in role-based email validation
│   ├── models/
│   │   ├── CourseOrEvent.js
│   │   ├── Enrollment.js
│   │   └── User.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── enrollmentRoutes.js
│   │   └── eventRoutes.js
│   ├── utils/
│   │   ├── seedData.js             # Initial seed data for users, events, enrollments
│   │   └── timeUtils.js            # Date/day/time overlap utilities
│   ├── .env.example
│   ├── package.json
│   └── server.js
├── frontend/
│   ├── src/
│   │   ├── components/             # AlertBanner, Badge, Navbar
│   │   ├── context/                # AuthContext
│   │   ├── pages/                  # Home, Login, Register, BrowseEvents, Dashboards, Allotments
│   │   ├── services/               # Fetch API wrapper with session cookies
│   │   ├── App.jsx
│   │   ├── index.css
│   │   └── main.jsx
│   ├── index.html
│   ├── package.json
│   └── vite.config.js              # Proxies /api requests to http://localhost:5000
├── package.json
└── test-suite.js                   # End-to-end API verification script
```

## Getting Started

### Prerequisites

- **Node.js** (v18+ recommended) and **npm**
- **MongoDB** (optional — if local MongoDB is not running, the backend automatically starts an embedded `mongodb-memory-server`)

### 1. Install Dependencies

From the project root:

```bash
npm run install:all
```

Or install manually in each directory:

```bash
cd backend && npm install
cd ../frontend && npm install
```

### 2. Configure Environment Variables

Copy `backend/.env.example` to `backend/.env` and update values as needed:

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/college_portal
SESSION_SECRET=change_this_to_a_secure_session_secret
```

### 3. Run the Application

Start the backend API server (default port `5000`):

```bash
npm run dev:backend
```

In a separate terminal, start the React frontend dev server (default port `5173`):

```bash
npm run dev:frontend
```

Open `http://localhost:5173` in your browser. Vite proxies `/api` requests to `http://localhost:5000`.

### 4. Seed Data & Demo Accounts

When the database has no users, the backend automatically seeds demo accounts and sample events on startup. You can also trigger seeding manually with:

```bash
npm run seed
```

Seeded demo credentials (all use password `password123`):

- **Faculty:** `kiran.kumar@vishnu.edu.in` / `password123`
- **Student:** `21b91a0501@vishnu.edu.in` / `password123`

## Running Verification Tests

With the backend server running on `http://localhost:5000`, run the API verification suite from the project root:

```bash
node test-suite.js
```

## API Overview

| Prefix | Endpoints | Description |
| --- | --- | --- |
| `/api/health` | `GET /` | Server health and active session check |
| `/api/auth` | `POST /register`, `POST /login`, `POST /logout`, `GET /me`, `GET /students` | Authentication and faculty student lookup |
| `/api/events` | `GET /`, `GET /:id`, `POST /`, `PUT /:id`, `DELETE /:id` | Event listing and faculty CRUD operations |
| `/api/enrollments` | `GET /my-schedule`, `GET /check-conflict`, `POST /allot`, `DELETE /:enrollmentId`, `GET /all` | Student schedules, conflict checks, and allotments |
