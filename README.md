# AURAK Internship — Web Development Portfolio

**Abdalqader Ahmed**

University: American University of Ras Al Khaimah (AURAK)

Internship: Sohail Smart Solutions — Tech & Product Track

Duration: June – July 2026 (8 weeks)

---

## Introduction

I am a second-year Computer Engineering student at AURAK who completed an 8-week web development internship at Sohail Smart Solutions. Coming from a background in C++ and hardware, I built up from HTML, CSS, and JavaScript fundamentals through React, then into full-stack development with Node.js and Express, finishing with TaskFlow, a full-stack project and task management app I designed, built, and deployed on my own.

---

## Featured Project: TaskFlow

TaskFlow is a full-stack project and task manager built as the internship capstone. It has a React frontend and an Express/Node.js backend with a two-resource data model (projects and tasks) connected through cascading deletes, full CRUD on both resources, a mobile-first responsive design with a light/dark theme system, and reusable components (Modal, ConfirmDialog, FormField, Toast).

**Live app:** [taskflow-qadoory.vercel.app](https://taskflow-qadoory.vercel.app)
**Code:** [/taskflow-frontend](./taskflow-frontend) and [/taskflow-backend](./taskflow-backend)

The frontend is deployed on Vercel and the backend API is deployed on Render: [taskflow-backend-mrtp.onrender.com](https://taskflow-backend-mrtp.onrender.com). The backend runs on Render's free tier, so the first load after a period of inactivity can take up to a minute while it wakes up.

---

## Projects

### Week 1 — Web Foundations

| Project | Description | Technologies |
|---|---|---|
| [Sorting Algorithms](./sorting-algorithms) | Performance analysis of five sorting algorithms (standard and optimized versions) across random, sorted, and reverse-sorted datasets | C++ |
| [To-Do List App](./todo-app) | Interactive task manager with add, complete, and delete functionality | HTML, CSS, JavaScript |

### Week 2 — Modern JavaScript & Working With Data

| Project | Description | Technologies |
|---|---|---|
| [To-Do List Refactor](./todo-app) | Modernized codebase using ES6+ JavaScript, addEventListener, and array-based state | HTML, CSS, JavaScript |
| [Data Viewer](./data-viewer) | Fetches live user data from a public API and renders it as a dynamic card grid, split into api.js and ui.js | HTML, CSS, JavaScript, Fetch API |

### Weeks 3–5 — React

| Project | Description | Technologies |
|---|---|---|
| [User Directory](./first-react-app) | React app with reusable components, props, useState search filtering, useEffect live data fetching, controlled forms, React Router, and Context API theming | React, Vite, React Router, Context API |
| [Notes & Tasks App](./notes-tasks-app) | Self-planned and self-built app for adding, filtering, and deleting notes/tasks by category, with Context-managed state and localStorage persistence | React, Vite, Context API, localStorage |

**Live apps:**
- [User Directory](https://aurak-internship-web-development.vercel.app)
- [Notes & Tasks App](https://notes-tasks-app-mu.vercel.app)

### Week 6 — Backend Foundations & Full-Stack Connection

| Project | Description | Technologies |
|---|---|---|
| [Notes & Tasks API](./backend) | Custom REST API with full CRUD, validation, and proper status codes, connected live to the Notes & Tasks React frontend via fetch and CORS | Node.js, Express, CORS |

### Weeks 7–8 — Capstone: TaskFlow

| Project | Description | Technologies |
|---|---|---|
| [TaskFlow Backend](./taskflow-backend) | REST API for a two-resource data model (projects and tasks) with cascading deletes, validation, and centralized error handling | Node.js, Express, CORS |
| [TaskFlow Frontend](./taskflow-frontend) | Full-stack project/task manager with Context-driven state, controlled create/edit forms, responsive design tokens, dark mode, and reusable UI components | React, Vite, React Router, Context API |

**Live app:** [taskflow-qadoory.vercel.app](https://taskflow-qadoory.vercel.app)

---

## Skills Learned

**Frontend Development**
- HTML5 structure and semantics
- CSS3 styling, responsive layout, and design tokens
- JavaScript DOM manipulation and event handling
- Component-based thinking, first in vanilla JavaScript, then in React

**React**
- Components, props, and one-way data flow
- State management with useState
- Side effects and data fetching with useEffect
- Controlled forms and input validation
- Client-side routing with React Router (including route and query params)
- Global state management with the Context API

**Backend Development**
- Node.js and the Express framework
- REST API design and CRUD-to-HTTP-method mapping
- Middleware, route parameters, and status codes
- Data validation and centralized error handling

**Full-Stack Integration**
- Connecting a React frontend to a self-built Express API
- CORS and cross-origin requests
- Diagnosing silent frontend/backend contract mismatches (field names, data types)
- Environment variables for configuration across environments

**Software Engineering Practices**
- Git and GitHub workflow, repository structure, and documentation
- Debugging using terminal verification rather than trusting an editor view
- Deployment to Vercel, including build configuration and continuous deployment
- Writing professional READMEs, including honest documentation of known limitations

---

## Repository Structure

```
aurak-internship-web-development/
├── sorting-algorithms/
├── todo-app/
├── data-viewer/
├── first-react-app/
├── notes-tasks-app/
├── backend/
├── taskflow-frontend/
├── taskflow-backend/
└── LEARNING.md
```

---

## GitHub

[github.com/Qadoory123/aurak-internship-web-development](https://github.com/Qadoory123/aurak-internship-web-development)
