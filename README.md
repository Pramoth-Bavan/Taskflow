# TaskFlow

> Modern SaaS Task Management Platform — Built for high-performing teams.

[![TypeScript](https://img.shields.io/badge/TypeScript-5.5-blue?logo=typescript)](https://typescriptlang.org)
[![React](https://img.shields.io/badge/React-18.3-61DAFB?logo=react)](https://reactjs.org)
[![Node.js](https://img.shields.io/badge/Node.js-20_LTS-339933?logo=nodedotjs)](https://nodejs.org)
[![MongoDB](https://img.shields.io/badge/MongoDB-8.x-47A248?logo=mongodb)](https://mongodb.com)

---

## Overview

TaskFlow is a production-ready SaaS task management platform built with modern web technologies. It provides teams with tools for project management, task tracking, kanban boards, calendar views, real-time notifications, and analytics dashboards.

**Design philosophy:** Minimal, premium, professional — inspired by Linear, Notion, and Vercel.

---

## Tech Stack

### Frontend
| Tool | Version | Purpose |
|------|---------|---------|
| React | 18.3 | UI framework |
| TypeScript | 5.5 | Type safety |
| Vite | 5.x | Build tool + dev server |
| Tailwind CSS | 3.4 | Utility-first styling |
| shadcn/ui | latest | Accessible UI components |
| Framer Motion | 11 | Animations |
| TanStack Query | 5 | Server state management |
| Zustand | 4 | Client UI state |
| React Router | 6 | Client-side routing |
| React Hook Form + Zod | 7 + 3 | Forms + validation |

### Backend
| Tool | Version | Purpose |
|------|---------|---------|
| Node.js | 20 LTS | Runtime |
| Express | 4.x | HTTP framework |
| TypeScript | 5.5 | Type safety |
| MongoDB + Mongoose | Atlas + 8.x | Database + ODM |
| JWT + Refresh Tokens | — | Authentication |
| Zod | 3.x | Schema validation |
| Cloudinary | 2.x | File uploads |
| Nodemailer | 6.x | Transactional emails |

---

## Project Structure

```
Task management/
├── apps/
│   ├── client/          # React + TypeScript frontend
│   └── server/          # Node.js + Express backend
├── package.json         # Root workspace config
├── .gitignore
└── README.md
```

---

## Quick Start

### Prerequisites
- Node.js 20+
- npm 10+
- MongoDB Atlas account

### 1. Clone and Install
```bash
git clone <repo-url>
cd "Task management"
npm install
```

### 2. Configure Environment Variables

**Server:**
```bash
cd apps/server
cp .env.example .env
# Fill in MONGODB_URI, JWT secrets, Cloudinary, Email credentials
```

**Client:**
```bash
cd apps/client
cp .env.example .env.local
# Set VITE_API_URL
```

### 3. Run Development Servers
```bash
# From root — runs both client and server
npm run dev

# Or individually:
npm run dev:client    # http://localhost:5173
npm run dev:server    # http://localhost:5000
```

---

## Architecture

### Backend: Layered Architecture
```
Request → Route → Middleware → Controller → Service → Repository → Model → Database
```

- **Routes**: URL mapping + middleware chain
- **Controllers**: HTTP layer — parse request, call service, send response
- **Services**: Business logic — orchestrates repositories
- **Repositories**: Database queries (abstracted from business logic)
- **Models**: Mongoose schemas with validation

### Frontend: Feature-based Structure
```
pages/ (routes) → features/ (domain logic) → components/ui (primitives)
```

### State Management
- **TanStack Query**: All server data (caching, background sync, optimistic updates)
- **Zustand**: UI state only (theme, sidebar, active workspace)

---

## Authentication Flow

```
Register → Email Verification → Login
  → Access Token (15min, memory) + Refresh Token (7d, httpOnly cookie)
  → Silent Refresh on 401 → Logout on refresh failure
```

---

## Development Milestones

| Phase | Status | Description |
|-------|--------|-------------|
| 1 — Architecture | ✅ Complete | Monorepo scaffold, configs, types |
| 2 — Backend Foundation | ⏳ Next | Express, middleware, DB |
| 3 — Database Models | ⏳ Pending | Mongoose schemas |
| 4 — Auth Backend | ⏳ Pending | JWT, refresh, email verify |
| 5 — Core APIs | ⏳ Pending | Workspace, Project, Task CRUD |
| 6 — Frontend Foundation | ⏳ Pending | shadcn/ui, routing |
| 7 — Landing Page | ⏳ Pending | Premium landing page |
| 8 — Auth Pages | ⏳ Pending | Login, Register, Forgot Password |
| 9 — App Shell | ⏳ Pending | Sidebar, Header, Layout |
| 10 — Dashboard | ⏳ Pending | Overview + stats |
| 11 — Kanban Board | ⏳ Pending | Drag-and-drop |
| 12 — Calendar | ⏳ Pending | Task scheduling |
| 13 — Analytics | ⏳ Pending | Charts + reports |
| 14 — Notifications | ⏳ Pending | Real-time center |
| 15 — Settings | ⏳ Pending | Profile + workspace settings |
| 16 — Admin Panel | ⏳ Pending | User management |
| 17 — Testing | ⏳ Pending | Unit + integration |
| 18 — Deployment | ⏳ Pending | Vercel + Render + Atlas |

---

## API Documentation

Base URL: `http://localhost:5000/api/v1`

See [API Documentation](./docs/api.md) (generated in Phase 5).

---

## License

MIT © TaskFlow
