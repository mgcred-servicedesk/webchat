# Evolution Webchat

A two-tier web chat platform inspired by Chatwoot that integrates WhatsApp, Facebook, and Instagram through the Evolution API. The stack pairs a NestJS backend (API, auth, persistence) with a Next.js operator console.

## Project Structure

- `backend/` – NestJS service that exposes REST APIs, JWT auth, PostgreSQL/TypeORM entities for tenants, users, channels, conversations, and messages.
- `frontend/` – Next.js (App Router) client with registration, login, and a preview dashboard.
- `docker-compose.yml` – Local orchestration for PostgreSQL, Redis, backend, and frontend services.

## Getting Started

### Prerequisites

- Node.js 20+
- npm 10+
- Docker (optional, for containerised dev)

### Backend (NestJS)

```bash
cp backend/.env.example backend/.env
cd backend
npm install
npm run start:dev
```

The API listens on `http://localhost:3000/api` and exposes `POST /auth/login`, `POST /auth/register`, and `GET /users/me`.

#### Running database migrations

```bash
cd backend
npm run migration:run
```

To generate a new migration from the current entity state:

```bash
cd backend
npm run typeorm -- migration:generate src/database/migrations/<MigrationName> -d src/database/data-source.ts
```

You can revert the latest migration with `npm run migration:revert`.

### Frontend (Next.js)

```bash
cp frontend/.env.example frontend/.env
cd frontend
npm install
npm run dev
```

The operator console runs on `http://localhost:3001` by default (`NEXT_PUBLIC_API_URL` controls the backend base URL).

### Docker Compose

```bash
docker compose up --build
```

This boots PostgreSQL, Redis, the backend (`http://localhost:3000`) and the frontend (`http://localhost:3001`). Update the `.env` files as needed before starting containers.

> The backend container runs `npm run migration:run` on startup (with retries) to keep the schema up to date. Set `SKIP_MIGRATIONS=1` on the backend service if you need to bypass this behaviour.

## Next Steps

1. Implement Evolution API webhook ingestion and outbound messaging adapters under `backend/src/modules`.
2. Model queues/workers (BullMQ) for delivery tracking and automation.
3. Enrich the Next.js dashboard with real conversations, SLA views, and channel management settings.
4. Add automated tests (Jest for backend, Playwright/React Testing Library for frontend) before moving to production.
