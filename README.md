# AssetFlow

Enterprise Asset & Resource Management System — departments, assets, allocations/transfers,
resource booking, maintenance approvals, audit cycles, notifications, and analytics.

Being built in phases (see `docs/`):

- [x] Phase 1 — Product & architecture plan → `docs/01-PLANNING.md`
- [x] Phase 2 — Database schema → `docs/02-DATABASE.md`, `backend/prisma/schema.prisma`
- [ ] Phase 3 — Backend API
- [ ] Phase 4 — Frontend (Next.js)
- [ ] Phase 5 — Deployment, tests, full README

## Quick start (Phase 2 checkpoint — database only, for now)

```bash
docker compose up -d postgres
cd backend
cp .env.example .env
npm install
npm run prisma:migrate
psql "$(grep DATABASE_URL .env | cut -d '=' -f2- | tr -d '"')" -f prisma/manual-constraints.sql
npm run prisma:seed
npx prisma studio     # browse the seeded data visually
```

Demo accounts after seeding (password `Password123!` for all):

| Email | Role |
|---|---|
| admin@assetflow.app | Admin |
| priya@assetflow.app | Asset Manager |
| kabir@assetflow.app | Department Head |
| raj@assetflow.app | Employee |
| neha@assetflow.app | Employee |

Backend API and frontend app arrive in Phases 3–4.
