
<div align="center">

# Stackly

### Organize. Manage. Deliver.

A modern full-stack Kanban-style project management
application built with scalable frontend patterns,
predictable state management, and modular architecture.

![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=nextdotjs)
![React](https://img.shields.io/badge/React-19-20232A?style=for-the-badge&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript)
![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-764ABC?style=for-the-badge&logo=redux)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb)
![Prisma](https://img.shields.io/badge/Prisma-6-2D3748?style=for-the-badge&logo=prisma)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=for-the-badge&logo=tailwindcss)
![Storybook](https://img.shields.io/badge/Storybook-10-FF4785?style=for-the-badge&logo=storybook)

[Overview](#overview) •
[Features](#features) •
[Architecture](#architecture) •
[Getting Started](#getting-started)

</div>

---

## Overview

Stackly is a full-stack project management application
designed around a flexible board, list, and card hierarchy.

The project explores modern software engineering practices,
including feature-based architecture, reusable component
design, centralized state management, asynchronous API
integration, and persistent data storage.

## Features

### Board Management

- Create and manage project boards.
- Navigate between board-specific views.
- Board colors and customization.
- Structured board and task relationships.

### List Management

- Create and rename lists.
- Organize tasks into logical workflow stages.
- Manage board-specific lists.

### Task Management

- Create, update, and delete task cards.
- Add task comments.
- Manage task completion status.
- Data models for priorities, labels, due dates,
  attachments, checklists, and activity logs.

### User Experience

- Reusable UI components.
- Sidebar-based navigation.
- Dedicated settings view.
- Motion and animation tooling.
- Persistent client-side application state.

Some task data fields are modeled for future or
in-progress UI workflows.

## Tech Stack

| Category | Technology |
|---|---|
| Framework | Next.js 16 — App Router |
| Frontend | React 19 |
| Language | TypeScript 5 |
| State Management | Redux Toolkit |
| State Persistence | Redux Persist |
| API Communication | Axios |
| Backend | Next.js Route Handlers |
| Database | MongoDB |
| ORM | Prisma 6 |
| Validation | Zod 4 |
| Styling | Tailwind CSS 4 |
| UI Components | Radix UI |
| Animation | Motion |
| Icons | Lucide React |
| Component Development | Storybook 10 |
| Testing Tooling | Vitest, Playwright |
| Code Quality | ESLint, Prettier |
| Git Hooks | Husky, lint-staged |
| Commit Standards | Commitlint |
| Package Manager | pnpm |

## Architecture

Stackly follows a feature-based architecture that organizes
application logic around independent business domains.

```mermaid
flowchart TD
    UI[React Components] --> H[Feature Hooks and Wrappers]
    H --> S[Redux Toolkit]
    H --> T[Async Thunks]
    T --> A[API Layer - Axios]
    A --> R[Next.js Route Handlers]
    R --> P[Prisma ORM]
    P --> DB[(MongoDB)]
    T --> S
    S --> UI
    S --> L[Redux Persist]
    L --> LS[(Local Storage)]
```

## Engineering Highlights

### Feature-Based Architecture

Each business domain maintains its own components,
API services, state management, types, and utilities.

This structure improves separation of concerns and
provides a foundation for application growth.

### State Management

Redux Toolkit provides centralized application state
through dedicated feature slices.

The application uses:

- Redux Toolkit slices.
- Typed Redux hooks.
- Async thunks.
- Extra reducers.
- Domain-specific selectors.
- Redux Persist.
- Centralized state reset.

### Separation of Concerns

Presentation components are separated from orchestration
wrappers, API communication, and state management logic.

This approach reduces component complexity and supports
component reuse.

### API Architecture

Next.js Route Handlers expose nested REST resources
that reflect the application's business hierarchy.

```text
/api/boards
/api/boards/:boardId
/api/boards/:boardId/lists
/api/boards/:boardId/lists/:listId
/api/boards/:boardId/lists/:listId/cards
/api/boards/:boardId/lists/:listId/cards/:cardId
/api/boards/:boardId/lists/:listId/cards/:cardId/comments
```

### Database Architecture

MongoDB and Prisma provide persistent storage for
boards, lists, cards, and embedded task data.

```mermaid
erDiagram
    BOARD ||--o{ LIST : contains
    BOARD ||--o{ CARD : contains
    LIST ||--o{ CARD : contains

    BOARD {
        string id
        string title
        string description
        boolean archived
        datetime createdAt
    }

    LIST {
        string id
        string boardId
        string title
        string accentColor
        boolean archived
    }

    CARD {
        string id
        string boardId
        string listId
        string title
        string description
        string priority
        boolean done
        datetime dueDate
    }
```

## Project Structure

```text
Stackly/
├── app/
│   ├── api/
│   ├── layout.tsx
│   ├── loading.tsx
│   └── page.tsx
│
├── components/
│   ├── Navbar/
│   ├── Sidebar/
│   ├── settings/
│   └── ui/
│
├── features/
│   ├── api/
│   ├── boards/
│   │   ├── api/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── mocks/
│   │   └── store/
│   ├── lists/
│   │   ├── api/
│   │   ├── components/
│   │   └── store/
│   └── cards/
│       ├── api/
│       ├── components/
│       └── store/
│
├── hooks/
├── lib/
│   ├── App.store.ts
│   ├── App.hooks.ts
│   ├── AppMainSlice.tsx
│   ├── api.response.ts
│   └── prisma.ts
│
├── prisma/
│   └── schema.prisma
├── utils/
├── public/
├── .storybook/
├── .husky/
└── package.json
```

## Getting Started

### Prerequisites

- Node.js >= 24.11.1
- pnpm >= 8.15.7
- MongoDB Atlas or a MongoDB replica set

### Clone the Repository

```bash
git clone https://github.com/Mohamed-maher50/Stackly.git
cd Stackly
```

### Environment Variables

Create a `.env` file before installing dependencies.

```env
DATABASE_URL="your-mongodb-connection-string"
```

Use a dedicated development database and never commit
database credentials.

### Install Dependencies

```bash
pnpm install
```

### Initialize the Database

```bash
pnpm exec prisma generate
pnpm exec prisma db push
```

### Run the Application

```bash
pnpm start:dev
```

Open http://localhost:3000 in your browser.

## Available Scripts

| Command | Description |
|---|---|
| `pnpm start:dev` | Start development server |
| `pnpm build` | Build application |
| `pnpm start` | Start production server |
| `pnpm lint` | Run ESLint with fixes |
| `pnpm prettier` | Format source code |
| `pnpm storybook` | Start Storybook |
| `pnpm build-storybook` | Build Storybook |
| `pnpm exec vitest` | Run configured testing tooling |

## Component Development

Storybook is configured to support isolated component
development and documentation.

```bash
pnpm storybook
```

Open http://localhost:6006.

## Code Quality

The project includes modern development tooling:

- ESLint
- Prettier
- Husky
- lint-staged
- Commitlint
- TypeScript
- Conventional Commits

## Roadmap

- [x] Feature-based architecture
- [x] Board, list, and card management
- [x] Redux Toolkit integration
- [x] Persistent client state
- [x] REST API integration
- [x] MongoDB and Prisma integration
- [x] Storybook configuration
- [x] Vitest configuration
- [x] Git hooks and commit standards
- [ ] Authentication and authorization
- [ ] Secure development-only reset functionality
- [ ] Expanded automated test coverage
- [ ] Drag-and-drop task management
- [ ] Real-time collaboration
- [ ] CI/CD pipeline
- [ ] Production deployment

## Project Status

Stackly is an active development prototype.

Authentication, authorization, and production security
hardening are required before public deployment.

## Author

### Mohamed Maher

**Frontend Software Engineer**

Focused on modern frontend architecture, maintainable
applications, state management, and user experience.

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github)](https://github.com/Mohamed-maher50)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/mohamed-maher-2937a1204/)

---

<div align="center">

**Stackly — Built with modern web engineering practices.**

</div>
