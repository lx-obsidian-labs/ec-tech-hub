# EC Tech Hub — Architecture

**Evidence boundary:** Root README, package manifest and top-level layout inspected. Application routes and Supabase policies were not audited.

## Declared stack
- Next.js 16.2.11, React 19.2.4.
- TypeScript, Tailwind CSS 4 and ESLint.
- Supabase JS and SSR clients.
- Middleware and application source under src/.

## Architecture questions to resolve
- Identify route groups, server components, API handlers and server actions.
- Document Supabase client construction and session refresh.
- Inventory database migrations, tables, storage buckets and RLS policies.
- Establish moderator/admin authorization boundaries.
- Document environment variable names and deployment target.
- Define observability, backup and rollback procedures.

A dependency or directory is not proof of a completed integration.
