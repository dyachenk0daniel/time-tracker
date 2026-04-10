# Time Tracker

A monorepo wrapper that combines the backend and frontend of the Time Tracker application using git submodules.

- **API** — Node.js + Express + TypeScript + PostgreSQL + Redis + Prisma → [time-tracker-api](https://github.com/dyachenk0daniel/time-tracker-api)
- **Client** — React 19 + TypeScript + Vite + React Query + Zustand → [time-tracker-client](https://github.com/dyachenk0daniel/time-tracker-client)

## Structure

```
time-tracker/
├── api/                  # submodule: time-tracker-api
├── client/               # submodule: time-tracker-client
├── docker-compose.yml    # combined stack
├── package.json          # root scripts
└── .env.example
```

## Quick Start

### Docker (recommended)

```bash
git clone --recurse-submodules https://github.com/dyachenk0daniel/time-tracker
cd time-tracker
cp .env.example .env     # fill in secrets
docker compose up --build
```

| Service | URL |
|---|---|
| Client | http://localhost |
| API | http://localhost:3000 |
| Swagger | http://localhost:3000/api-docs |

### Local Development

Requirements: Node.js ≥ 18, running PostgreSQL and Redis.

```bash
git clone --recurse-submodules https://github.com/dyachenk0daniel/time-tracker
cd time-tracker
npm run install:all
```

Create `api/.env` based on `.env.example` and add:

```env
HOST=localhost
PORT=3000
POSTGRESQL_URL=postgresql://postgres:<password>@localhost:5432/postgres
REDIS_URL=redis://localhost:6379
```

Apply database migrations:

```bash
cd api && npx prisma migrate dev
```

Start both servers:

```bash
npm run dev
```

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start api and client concurrently |
| `npm run build` | Build both projects |
| `npm run lint` | Lint both projects |
| `npm run test` | Run tests in both projects |
| `npm run install:all` | Install dependencies in api and client |
| `npm run submodules:update` | Update submodules to latest remote commits |

## Environment Variables

All variables are described in `.env.example`. When running via Docker, `docker-compose.yml` reads them from the root `.env`.

| Variable | Description |
|---|---|
| `POSTGRES_USER` | PostgreSQL user |
| `POSTGRES_PASSWORD` | PostgreSQL password |
| `POSTGRES_DB` | Database name |
| `JWT_SECRET` | Secret for access tokens |
| `JWT_EXPIRES_IN` | Access token lifetime (default: `15m`) |
| `REFRESH_SECRET` | Secret for refresh tokens |
| `REFRESH_EXPIRES_IN` | Refresh token lifetime in seconds (default: `604800`) |

## Working with Submodules

Clone with submodules:

```bash
git clone --recurse-submodules <url>
```

If the repo was already cloned without submodules:

```bash
git submodule update --init
```

Update submodules to the latest commits:

```bash
npm run submodules:update
# or manually:
git submodule update --remote --merge
```
