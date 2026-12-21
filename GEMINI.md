# Team CRM — Project Context & Review Rules

## Architecture & Stack
- **Framework:** Next.js (App Router) with TypeScript
- **Database & ORM:** PostgreSQL 16 + Drizzle ORM (`src/db/schema.ts`)
- **API Layer:** REST routes under `src/app/api/` (must remain compatible with both the web PWA and a future Expo/React Native mobile client)
- **UI:** Tailwind CSS, shadcn/ui, `@tanstack/react-table`, `dnd-kit`

## Core Data Model Rules
- **Hybrid Relational + JSONB:** Keep core relationships (`accounts` → `contacts` → `deals` → `boards` → `items`) strictly relational with foreign keys. Store dynamic Monday.com-style column definitions in `board_columns` and cell values in `items.column_values` (JSONB).
- **Schema Safety:** Never drop columns or change enum values without noting the migration impact. Always use parameterized Drizzle queries—never interpolate raw SQL.

## API & Mobile-Readiness Rules
- Prefer standard REST route handlers (`GET`, `POST`, `PATCH`, `DELETE`) in `src/app/api/` over web-only Server Actions for any data mutation.
- Validate all incoming request payloads (e.g., with Zod) and return consistent JSON error responses (`{ error: string }`) with proper HTTP status codes.
- Ensure `PATCH /api/items/[id]` supports partial updates so inline cell edits don't overwrite unrelated fields in `column_values` JSONB.

## Security & Performance
- Check that every API route verifies the authenticated user's session before reading or mutating data.
- Flag any N+1 database queries inside loops (especially when loading boards with columns and items).
- Watch for sensitive data (like `passwordHash` or API keys) leaking into API responses or client components.
