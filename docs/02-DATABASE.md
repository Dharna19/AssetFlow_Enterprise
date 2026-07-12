# AssetFlow — Phase 2: Database

Schema lives at `backend/prisma/schema.prisma`. After cloning:

```bash
cd backend
cp .env.example .env      # edit DATABASE_URL if needed
npm install
npm run prisma:migrate    # creates tables
psql "$DATABASE_URL" -f prisma/manual-constraints.sql   # partial unique index, see below
npm run prisma:seed       # demo departments/users/assets/etc.
```

## ERD (text form)

```
Department 1---N User (member)         Department 1---1 User (head, nullable)
Department 1---N Department (parent/children, for hierarchy)
AssetCategory 1---N Asset
Department 1---N Asset (home department, nullable for pooled/bookable assets)

Asset 1---N Allocation ---N--1 User (employee) / Department
Asset 1---N TransferRequest ---1 User(from) ---1 User(to) ---1 User(approvedBy)
Asset 1---N Booking ---1 User(bookedBy) / Department
Asset 1---N MaintenanceRequest ---1 User(raisedBy) / User(approvedBy) / User(technician)
Asset 1---N AuditItem ---N--1 AuditCycle
AuditCycle 1---N AuditAssignment ---1 User(auditor)

User 1---N Notification
User 1---N ActivityLog
```

## Notable decisions

- **Why `Allocation` instead of a status flag on `Asset` alone:** the spec needs allocation
  *history* per asset, plus "who holds it right now." A row-per-allocation table with a
  `status` (`ACTIVE`/`RETURNED`/`OVERDUE`) gives both, and the partial unique index in
  `manual-constraints.sql` makes double-allocation impossible at the database level, not just
  in application code — that's the actual enforcement of the "Priya has AF-0114, Raj is
  blocked" rule.
- **Why `Booking.startTime/endTime` instead of a slot-id:** free-form ranges let overlap
  validation be a single indexed range query (`start < :end AND end > :start`) instead of
  reconciling fixed slot grids, and it matches the spec's example (9:30–10:30 overlaps,
  10:00–11:00 doesn't).
- **Why `previousAssetStatus` on `MaintenanceRequest`:** an asset can be `ALLOCATED` *and*
  need repair. Approval flips it to `UNDER_MAINTENANCE`; resolution needs to know whether to
  restore `ALLOCATED` or `AVAILABLE` — storing the prior state avoids guessing from history.
- **Why `qrCode` is generated at asset-creation time:** the Asset Registration screen and the
  QR-based audit flow both need a stable, scannable identifier; generating and storing the QR
  payload once (as a data URL) avoids regenerating it per-render and keeps printed asset tags
  stable even if the app's QR library changes later.
- **Why category `customFields` is a JSON column, not more tables:** the spec calls these
  "optional category-specific fields" (e.g. warranty period for Electronics). A typed
  entity-attribute-value table would be more "correct" but is overkill for what's essentially
  a small, admin-editable schema per category — JSON keeps it simple and still queryable in
  Postgres via `jsonb` operators if needed later.

## Coming in Phase 3
The service layer (`backend/src/services/*`) is where the actual business rules — double
allocation, overlap validation, workflow transitions, overdue detection — get implemented and
unit tested, sitting on top of this schema.
