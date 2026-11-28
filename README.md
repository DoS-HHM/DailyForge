# DailyForge

A full-stack productivity application for creating tasks and organising them into reusable weekly routines.

## Features

- User registration and login with JWT-based authentication
- Task library with options to create, edit and delete tasks
- Weekly routine planner with drag-and-drop task placement
- Schedule conflict checks to prevent overlapping tasks on the same day
- Routine creation, editing, deletion and reusable templates
- Dashboard for viewing saved routines and weekly schedules

## Tech Stack

**Frontend:** React, Vite, Tailwind CSS, React Router, Axios, dnd-kit, Firebase

**Backend:** Node.js, Express, MongoDB, Mongoose, JSON Web Tokens (JWT), bcrypt

## Getting Started

### Prerequisites

- Node.js `20.19+` or `22.12+`
- npm
- A MongoDB database (for example, MongoDB Atlas)

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd DailyForge
```

### 2. Configure and run the backend

```bash
cd backend
npm install
```

Create a `.env` file using `backend/.env.example` as a reference, then provide your database connection string and JWT secret.

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_long_random_secret
FRONTEND_URL=http://localhost:5173
```

Start the backend:

```bash
npm run dev
```

The backend runs on `http://localhost:5000` by default.

### 3. Configure and run the frontend

Open a second terminal:

```bash
cd frontend
npm install
```

Create a `.env` file using `frontend/.env.example` as a reference. For local development, set the API URL to:

```env
VITE_API_URL=http://localhost:5000/api/
```

Start the frontend:

```bash
npm run dev
```

Open `http://localhost:5173` in your browser.

### Google Sign-In

Google Sign-In requires Firebase configuration. Add the Firebase client settings to `frontend/.env` and the corresponding Firebase project ID to `backend/.env`, using the variable names in the provided `.env.example` files.

## Project Structure

```text
DailyForge/
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middlewares/
│   ├── routes/
│   └── src/
│       ├── models/
│       └── server.js
└── frontend/
    └── src/
        ├── api/
        ├── components/
        ├── context/
        ├── hooks/
        ├── pages/
        └── utils/
```

## Notes

- Keep environment variables and credentials in local `.env` files. Do not commit secrets to the repository.
- The frontend and backend are installed and started separately.

## Attribution

This repository is based on the open-source [DailyForge project](https://github.com/aryandas2911/DailyForge). The original MIT license and copyright notice are retained in the `LICENSE` file.
