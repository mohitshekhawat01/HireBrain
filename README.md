# 🧠 HireBrain — AI-Powered Interview Preparation Platform

> Generate role-specific interview questions, practice mock sessions, and get deep concept explanations — all powered by Groq AI (Llama 3.1).

---

## 📌 Table of Contents

- [About](#about)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Backend Setup](#backend-setup)
  - [Frontend Setup](#frontend-setup)
- [Environment Variables](#environment-variables)
- [API Endpoints](#api-endpoints)
- [License](#license)

---

## About

**HireBrain** is a full-stack web application that helps job seekers prepare for technical interviews. Simply enter your target role, years of experience, and topics to focus on — HireBrain will instantly generate a personalized set of interview questions with detailed answers. You can also request in-depth concept explanations for any question.

---

## Features

- 🤖 **AI Question Generation** — Generates tailored interview Q&A using Groq's Llama 3.1 model
- 📝 **Custom Sessions** — Create interview sessions by role, experience level, and topics
- 💡 **Concept Explanations** — Get beginner-friendly explanations for any interview question
- 🔐 **JWT Authentication** — Secure login/signup with bcrypt password hashing
- 📂 **Session Management** — Save, view, and revisit past interview sessions
- 📱 **Responsive UI** — Clean, modern React frontend with smooth loading states

---

## Tech Stack

### Frontend
| Technology | Purpose |
|---|---|
| React (Vite) | UI framework |
| React Router | Client-side routing |
| Axios | HTTP client |
| CSS | Styling |

### Backend
| Technology | Purpose |
|---|---|
| Node.js + Express | REST API server |
| MongoDB + Mongoose | Database & ODM |
| Groq SDK (Llama 3.1) | AI question & explanation generation |
| JSON Web Tokens | Authentication |
| bcryptjs | Password hashing |
| Multer | File uploads |

---

## Project Structure

```
HireBrain/
├── backend/
│   ├── config/          # Database connection
│   ├── controllers/     # Route handlers (auth, AI, sessions, questions)
│   ├── middlewares/     # JWT auth middleware
│   ├── models/          # Mongoose models (User, Session, Question)
│   ├── routes/          # Express route definitions
│   ├── utils/           # AI prompt templates
│   └── server.js        # Entry point
│
└── frontend/
    └── interview-prep-ai/
        └── src/
            ├── components/  # Reusable UI components (Cards, Inputs, Loaders, etc.)
            ├── context/     # React context (auth state)
            ├── pages/       # Auth, Home, InterviewPrep, LandingPage
            └── utils/       # Axios instance, API path constants
```

---

## Getting Started

### Prerequisites

- Node.js >= 18
- MongoDB (local or MongoDB Atlas)
- [Groq API Key](https://console.groq.com/) (free tier available)

---

### Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file in the `backend/` directory (see [Environment Variables](#environment-variables)), then run:

```bash
# Development (with auto-reload)
npm run dev

# Production
npm start
```

The server runs on **http://localhost:5000** by default.

---

### Frontend Setup

```bash
cd frontend/interview-prep-ai
npm install
npm run dev
```

The frontend runs on **http://localhost:5173** by default.

---

## Environment Variables

Create a `.env` file inside the `backend/` directory:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=llama-3.1-8b-instant
```

---

## API Endpoints

### Auth
| Method | Endpoint | Description | Access |
|---|---|---|---|
| POST | `/api/auth/register` | Register a new user | Public |
| POST | `/api/auth/login` | Login and receive JWT | Public |

### Sessions
| Method | Endpoint | Description | Access |
|---|---|---|---|
| GET | `/api/sessions` | Get all sessions for user | Private |
| POST | `/api/sessions` | Create a new session | Private |
| GET | `/api/sessions/:id` | Get a single session | Private |
| DELETE | `/api/sessions/:id` | Delete a session | Private |

### Questions
| Method | Endpoint | Description | Access |
|---|---|---|---|
| GET | `/api/questions/:sessionId` | Get questions for a session | Private |
| POST | `/api/questions/add` | Add question to session | Private |
| PUT | `/api/questions/:id/pin` | Toggle pin on a question | Private |
| DELETE | `/api/questions/:id` | Delete a question | Private |

### AI
| Method | Endpoint | Description | Access |
|---|---|---|---|
| POST | `/api/ai/generate-questions` | Generate interview Q&A | Private |
| POST | `/api/ai/generate-explanation` | Explain a concept | Private |

---

## License

This project is licensed under the [ISC License](https://opensource.org/licenses/ISC).

---

<p align="center">Made with ❤️ by <a href="https://github.com/mohitshekhawat01">Mohit Shekhawat</a></p>
