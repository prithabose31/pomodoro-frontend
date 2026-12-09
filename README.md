# FocusFlow – Productivity & Pomodoro Application

**FocusFlow** is a full-stack productivity application designed to help users organize their tasks, plan their week, manage focused work sessions, and stay productive with ambient music.

It combines task management, category-based organization, weekly productivity goals, and a customizable Pomodoro timer into a single workspace.

The application is built using **React, ASP.NET Core Web API, Entity Framework Core, and PostgreSQL**, with the frontend and backend deployed independently.

## 🚀 Live Demo

| Resource | Link |
|---|---|
| 🌐 Live Application | [FocusFlow](https://focusflowapp.up.railway.app) |
| 💻 Frontend Repository | [pomodoro-frontend](https://github.com/prithabose31/pomodoro-frontend) |
| ⚙️ Backend Repository | [pomodoro-backend](https://github.com/prithabose31/pomodoro-backend) |

Create an account using the Sign Up page to explore the application.

---

## ✨ Features

### 1. User Authentication
- User registration and login.
- Secure authentication using JWT-based access and refresh tokens.
- HTTP-only cookies for token handling.
- Automatic authentication state restoration.
- Logout functionality.

### 2. Productivity Dashboard
- Centralized overview of tasks and productivity.
- Track completed and pending tasks.
- Monitor focus time and weekly productivity goals.
- Quick navigation to different sections of the application.

### 3. Task Management
- Create, update, and delete tasks.
- Organize tasks using different statuses:
  - New
  - Backlog
  - In Progress
  - On Hold
  - Done
- Associate tasks with specific categories.
- Break larger tasks into smaller subtasks.
- Track time spent working on individual tasks.
- Set weekly focus-time goals for tasks.

### 4. Category Management
- Create custom categories to organize tasks.
- Customize categories with names, descriptions, emojis, and colors.
- Edit and delete existing categories.
- View individual category details and associated tasks.
- Track category-wise productivity.

### 5. Weekly Planning & Productivity Tracking
- Set weekly focus-time targets for individual tasks.
- Track accumulated focus time.
- Monitor progress against weekly goals.
- Review productivity through dashboard insights.

### 6. Pomodoro Timer
- Customizable focus and break durations.
- Configure the number of Pomodoro cycles.
- Start, pause, resume, stop, and skip timer sessions.
- Associate focus sessions with specific tasks.
- Automatically track completed focus time.
- Maintain Pomodoro session history.
- Browser notifications and audio cues for timer transitions, subject to browser permissions.

### 7. Ambient Music Player
- Integrated music player accessible across authenticated pages.
- Browse ambient playlists.
- Search and play music through YouTube.
- Collapse the music player while continuing playback.
- Persistent player experience while navigating between application pages.

### 8. User Interface
- Clean and responsive interface.
- Pastel-inspired visual design.
- Shared navigation across application pages.
- Dedicated pages for task management, categories, and Pomodoro sessions.

---

## 🛠️ Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| React 19 | Component-based UI development |
| Vite | Frontend build tool and development server |
| JavaScript | Application logic |
| React Router | Client-side routing |
| Zustand | Global state management |
| Axios | HTTP communication with backend |
| Tailwind CSS | Styling and responsive layouts |
| YouTube IFrame Player API | Music playback |

### Backend

| Technology | Purpose |
|---|---|
| C# | Backend programming language |
| ASP.NET Core 8 Web API | REST API development |
| Entity Framework Core 8 | ORM and database operations |
| PostgreSQL | Relational database |
| Npgsql | PostgreSQL database provider |
| JWT | Authentication |
| HTTP-only Cookies | Secure token handling |
| Swagger / OpenAPI | API documentation |
| Docker | Containerization |

### Deployment & Infrastructure

| Technology | Purpose |
|---|---|
| Vercel | Frontend hosting |
| Railway | Backend hosting and database infrastructure |
| GitHub | Version control and source code management |

---

## 🏗️ Application Architecture

FocusFlow follows a client-server architecture with a React frontend communicating with an ASP.NET Core Web API.

The backend follows a layered architecture that separates API endpoints, business logic, and data access responsibilities.

### Architecture Overview

\`\`\`text
             USER
               |
               v
    +-----------------------+
    |     React Frontend    |
    |                       |
    | Pages & Components    |
    | Zustand Stores        |
    | Axios API Client      |
    +-----------+-----------+
                |
                | HTTP Requests
                | JSON / Cookies
                v
    +-----------------------+
    |   ASP.NET Core API    |
    |                       |
    | Controllers           |
    |                       |
    | Service Layer         |
    |                       |
    | Data Access Layer     |
    +-----------+-----------+
                |
                | Entity Framework Core
                v
    +-----------------------+
    |      PostgreSQL       |
    |                       |
    | Users                 |
    | Tasks                 |
    | Categories            |
    | Subtasks              |
    | Pomodoro Sessions     |
    +-----------------------+
\`\`\`

### Frontend Architecture

The frontend is organized into reusable components, feature-specific pages, API services, and Zustand stores.

\`\`\`text
src/
│
├── assets/
│
├── components/
│   ├── categories/
│   ├── layout/
│   ├── music/
│   ├── tasks/
│   └── timer/
│
├── hooks/
│
├── pages/
│   ├── Login
│   ├── SignUp
│   ├── Home
│   ├── Categories
│   ├── CategoryDetail
│   ├── TaskBoard
│   └── Pomodoro
│
├── services/
│
├── store/
│   ├── authStore.js
│   ├── categoryStore.js
│   ├── musicStore.js
│   ├── taskStore.js
│   └── timerStore.js
│
├── App.jsx
├── index.css
└── main.jsx
\`\`\`

### State Management

Zustand is used for global state management.

Separate stores manage different application responsibilities:

- **authStore:** Authentication and current user state.
- **categoryStore:** Category data and operations.
- **taskStore:** Task management and task-related operations.
- **timerStore:** Pomodoro timer state and session management.
- **musicStore:** Music player state.

### Timer Implementation

The Pomodoro timer uses a timestamp-based approach to calculate the remaining time instead of relying exclusively on decrementing a counter at fixed intervals.

This helps maintain timer accuracy when browser execution is delayed, such as when the application runs in a background tab.

### Persistent Music Playback

The global music player is rendered across authenticated pages. Its embedded YouTube player remains mounted when the player interface is collapsed, allowing music to continue playing while navigating through the application.

---

## 📂 Application Routes

| Route | Description |
|---|---|
| `/login` | User login |
| `/signup` | User registration |
| `/home` | Productivity dashboard |
| `/categories` | Category management |
| `/categories/:id` | Individual category details |
| `/tasks` | Task management board |
| `/pomodoro` | Pomodoro timer |

---

## ⚙️ Getting Started

Follow these instructions to run the frontend application locally.

### Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/)
- npm
- Git
- A running instance of the FocusFlow backend

### 1. Clone the Repository

\`\`\`bash
git clone https://github.com/prithabose31/pomodoro-frontend.git
\`\`\`

Navigate to the project directory:

\`\`\`bash
cd pomodoro-frontend
\`\`\`

### 2. Install Dependencies

\`\`\`bash
npm install
\`\`\`

### 3. Configure Environment Variables

Create a `.env` file in the root directory.

Add the backend API URL:

\`\`\`env
VITE_API_BASE_URL=https://localhost:7252
\`\`\`

Replace the URL with the address of your running backend instance.

**Important:** Do not append `/api` to the environment variable. The Axios client automatically appends it.

For example:

\`\`\`env
VITE_API_BASE_URL=https://your-backend-domain.com
\`\`\`

### 4. Start the Development Server

\`\`\`bash
npm run dev
\`\`\`

The application will be available at the local URL displayed in your terminal.

### 5. Build for Production

\`\`\`bash
npm run build
\`\`\`

The optimized production build will be generated inside the `dist` directory.

To preview the production build locally:

\`\`\`bash
npm run preview
\`\`\`

### 6. Run Linting

\`\`\`bash
npm run lint
\`\`\`

---

## 🔌 API Integration

The frontend communicates with the backend using Axios.

The shared Axios instance is configured in `src/services/api.js`.

\`\`\`javascript
import axios from 'axios'

const api = axios.create({
  baseURL: \`\${import.meta.env.VITE_API_BASE_URL}/api\`,
  withCredentials: true,
})

export default api
\`\`\`

The `withCredentials: true` configuration allows authentication cookies to be included in cross-origin requests.

The frontend communicates with backend endpoints for:

| API Module | Responsibility |
|---|---|
| Authentication | Registration, login, user details, token refresh, and logout |
| Tasks | Task CRUD operations, subtasks, and time tracking |
| Categories | Category creation and management |
| Pomodoro | Focus session tracking and session history |

For backend implementation details, refer to the [FocusFlow Backend Repository](https://github.com/prithabose31/pomodoro-backend).

---

## ☁️ Deployment

The frontend and backend are deployed independently.

### Frontend – Vercel

The React application is deployed using Vercel.

Build configuration:

- **Framework:** Vite
- **Build Command:** `npm run build`
- **Output Directory:** `dist`

Production environment variable:

\`\`\`env
VITE_API_BASE_URL=<production-backend-url>
\`\`\`

### Backend – Railway

The ASP.NET Core Web API is deployed using Railway.

The backend uses Docker for containerization and PostgreSQL for persistent data storage.

Refer to the [Backend Repository](https://github.com/prithabose31/pomodoro-backend) for backend setup and deployment configuration.

### Production Configuration

For successful frontend-backend communication:

- Configure the production backend URL in Vercel.
- Allow the frontend origin in the backend CORS configuration.
- Enable credentialed CORS requests.
- Configure authentication cookies with appropriate Secure and SameSite settings.
- Keep database credentials and JWT secrets on the backend, never in frontend environment variables.

---

## 🔒 Security Considerations

- Authentication tokens are handled through HTTP-only cookies.
- Cross-origin API requests include credentials.
- Production communication should use HTTPS.
- Sensitive backend credentials must not be exposed in frontend environment variables.
- Backend CORS policies should allow only trusted frontend origins.

---

## 📖 User Guide

For a more detailed walkthrough of the application's features and functionality, refer to the [User Guide](./USER_GUIDE.md).

---

## 🚧 Future Improvements

Some areas that could be explored in future iterations:

- Automated frontend and integration testing.
- More detailed productivity analytics.
- Enhanced keyboard accessibility.
- Improved offline support and network-error handling.
- Additional customization options for focus sessions.

---

## 👩‍💻 Author

**Pritha Bose**

- GitHub: [@prithabose31](https://github.com/prithabose31)

---

**Built with React, ASP.NET Core, and PostgreSQL.**

*Focus better. Work smarter. Stay consistent.*
