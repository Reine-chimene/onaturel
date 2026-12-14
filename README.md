# O'Naturelle

E-commerce website and management tool for a natural products brand (cosmetics, soaps, teas): online store, cart and checkout, and an admin dashboard (products, categories, bundles, promotions, stock). A point-of-sale (POS) screen is in progress.

The application handles several sales zones, each with its own prices in its own currency and its own stock (see "Fixed rules" below).

## Stack

| Layer | Technologies |
|---|---|
| Frontend | Next.js 15, React 19, TypeScript, Prisma |
| API | Python, FastAPI, SQLAlchemy 2, Alembic |
| Data | PostgreSQL, MinIO (image storage) |
| Tooling | Docker Compose, pytest, Vitest |

Built for a single brand: not a SaaS, not multi-tenant.

## Run locally

Requirements: Docker Desktop, Python 3.12, Node 22. The commands below are written for PowerShell, from the repository root.

```powershell
Copy-Item .env.example .env
docker compose up -d postgres minio minio-init
```

### API

```powershell
cd apps/api
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -e ".[dev]"
alembic upgrade head
python -m app.seed
uvicorn app.main:app --reload --port 8000
pytest
```

### Frontend (design system)

```powershell
cd apps/web
npm install
npm run dev
```

- Public home page: http://localhost:3000
- Design system (development only): http://localhost:3000/design-system

Hero photo: `apps/web/public/images/hero.jpg`

`/design-system` is blocked in production (`notFound`) unless `ENABLE_DESIGN_SYSTEM=true`.

### Full Docker stack

```powershell
docker compose up --build
```

- API: http://localhost:8000/docs
- Health: http://localhost:8000/health
- Web stub: http://localhost:3000
- MinIO: http://localhost:9001

Docker Desktop must be running (Linux engine) before `docker compose`.

Seed accounts (change these):

| Role | Email | Password | Zone |
|---|---|---|---|
| OWNER | owner@onaturelle.local | change-me-owner | all |
| SELLER | vendeuse@onaturelle.local | change-me-seller | Cameroon |

## Fixed rules

- Prices per zone, in the zone's currency. No automatic conversion.
- Physical stock per zone. Total = sum of positions.
- A seller is locked to `assigned_zone_id`.
- Order: zone + currency snapshot + products / receiving fees kept separate.
- Revenue aggregated by zone, currency and channel. Never an XAF + EUR total.
- Order stock: decremented at **CONFIRMED**, restored if **CANCELLED**.
