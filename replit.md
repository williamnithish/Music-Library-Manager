# Feature Flag Management System

A multi-tenant feature flag management system with three separate portals and a shared REST API backend.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- API: Express 5, JWT (`jsonwebtoken`) + `bcryptjs`
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)
- Frontend: React + Vite, shadcn/ui, wouter, TanStack Query

## Where things live

- `lib/api-spec/openapi.yaml` — OpenAPI spec (source of truth for all API contracts)
- `lib/api-client-react/src/generated/api.ts` — Generated React Query hooks
- `lib/api-zod/src/generated/api.ts` — Generated Zod validation schemas
- `lib/db/src/schema/` — Drizzle ORM schema (organizations, admins, feature_flags)
- `artifacts/api-server/src/routes/` — Express route handlers
- `artifacts/api-server/src/lib/auth.ts` — JWT signing/verification + auth middleware
- `artifacts/end-user-portal/` — End User Portal (path: `/`)
- `artifacts/admin-portal/` — Organization Admin Portal (path: `/admin/`)
- `artifacts/super-admin-portal/` — Super Admin Portal (path: `/super-admin/`)

## Architecture decisions

- Contract-first: OpenAPI spec drives codegen for both client hooks and server Zod schemas
- JWT-based auth: tokens stored in `localStorage` on frontends, passed as `Authorization: Bearer`
- Super admin credentials are static (env vars), no DB row needed
- `bcryptjs` used instead of `bcrypt` to avoid native build script requirements
- Role-based authorization: `superadmin` role can manage organizations, `admin` role can manage flags within their org

## Product

- **End User Portal** (`/`): Look up whether a feature flag is enabled for any organization — no auth required
- **Organization Admin Portal** (`/admin/`): Admins sign up (linked to an org), log in, view dashboard stats, create/toggle/delete feature flags
- **Super Admin Portal** (`/super-admin/`): Super admin logs in, creates organizations, views all tenants

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- After modifying the OpenAPI spec, run codegen before using updated types
- After adding new DB schema files, run `pnpm --filter @workspace/db run push` to apply changes
- Run `pnpm run typecheck:libs` before typechecking artifact packages — lib declarations must be built first
- Super admin login: `superadmin@featureflags.io` / `SuperAdmin@2024!` (set via `SUPER_ADMIN_EMAIL` / `SUPER_ADMIN_PASSWORD` env vars)

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
