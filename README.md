# 🔨 DailyForge
### Organize tasks. Build routines. Make your week more intentional.

DailyForge is a full-stack productivity application that brings task management and weekly routine planning together. Users can create and track tasks, arrange them in a visual seven-day planner, and save routines for reuse.

## ✨ Features

- **Task management** – Create, update, and delete tasks with descriptions, tags, priority levels, and due dates.
- **Progress tracking** – Mark tasks as due or completed, record the time spent on completed tasks, and review daily and weekly progress.
- **Weekly routine planner** – Arrange tasks across a seven-day schedule using drag-and-drop interactions.
- **Saved routines** – Save schedules and duplicate a routine for another day.
- **Schedule validation** – The backend checks scheduled time ranges and rejects overlapping tasks within the same day.
- **User authentication** – Register and log in with email and password, or use Google sign-in through Firebase.

## 🧰 Tech Stack

| Area | Technologies |
|---|---|
| Frontend | React 19, Vite, Tailwind CSS 4, React Router, Axios |
| Drag and drop | `@dnd-kit/core` |
| Authentication | JSON Web Tokens (JWT), bcrypt, Firebase Authentication |
| Backend | Node.js, Express 5 |
| Database | MongoDB, Mongoose |
| Other tools | Framer Motion, Lucide React, Express Validator, dotenv |

## 🏗️ Project Structure

```text
DailyForge/
├── backend/
│   ├── config/          # Database configuration
│   ├── controllers/     # Authentication, task, and routine logic
│   ├── middlewares/     # Request and authentication middleware
│   ├── routes/          # API routes
│   ├── src/models/      # Mongoose models
│   └── utils/           # Shared backend utilities
│
└── frontend/
    └── src/
        ├── api/         # API client configuration
        ├── components/  # Reusable UI components
        ├── context/     # Shared application state
        ├── hooks/       # Custom React hooks
        ├── pages/       # Application pages
        └── utils/       # Frontend helper functions
```

## ⚙️ Getting Started

### Prerequisites

- Node.js **20.19+** or **22.12+**
- npm
- A MongoDB Atlas connection string (or a compatible MongoDB instance)

### 1. Clone the repository

Replace the URL below with the URL of your GitHub copy:

```bash
git clone https://github.com/<your-github-username>/DailyForge.git
cd DailyForge
```

### 2. Configure and start the backend

```bash
cd backend
npm install
```

Create a `.env` file inside the `backend` directory using `.env.example` as a template. Add your own configuration values:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_long_random_secret
CLIENT_ORIGIN=http://localhost:5173
FRONTEND_URL=http://localhost:5173
JWT_EXPIRES_IN=24h

# Required when Google sign-in is configured
FIREBASE_PROJECT_ID=your_firebase_project_id
```

Start the API server:

```bash
npm run dev
```

The backend runs on `http://localhost:5000` with the configuration above.

### 3. Configure and start the frontend

Open a second terminal from the project root:

```bash
cd frontend
npm install
```

Create `frontend/.env` from `frontend/.env.example` and set the local API URL:

```env
VITE_API_URL=http://localhost:5000/api/
```

To enable Google sign-in, also provide the Firebase web-app configuration values shown in `frontend/.env.example`. Enable Google as a sign-in provider in the Firebase Console and use the same Firebase project ID in the frontend and backend configuration.

Start the frontend:

```bash
npm run dev
```

Open `http://localhost:5173` in your browser.

## 🔐 Environment and Security Notes

- Keep `.env` files out of version control. Do not commit database credentials, JWT secrets, or private keys.
- Use a strong, unique value for `JWT_SECRET`.
- Configure `FIREBASE_PROJECT_ID` when using Google sign-in so the backend can verify Firebase ID tokens against the intended project.
- Keep the frontend API URL and backend CORS origin aligned with the URLs used in your local or deployed setup.

## 📌 Useful Scripts

| Directory | Command | Description |
|---|---|---|
| `backend` | `npm run dev` | Start the backend with Nodemon |
| `backend` | `npm start` | Start the backend |
| `frontend` | `npm run dev` | Start the Vite development server |
| `frontend` | `npm run build` | Create a production build |
| `frontend` | `npm run preview` | Preview the production build locally |

## 📄 Project Origin and License

This repository is based on **DailyForge**, an MIT-licensed project originally created by [Aryan Das](https://github.com/aryandas2911/DailyForge). Please retain the original `LICENSE` file and its copyright and permission notices when using or redistributing this code. Any additional changes made in this repository should be described separately.

---

⭐ Thanks for checking out DailyForge!
