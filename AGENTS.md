# INAI — Working Guidelines

INAI is a Tamil Nadu community support and social-impact platform.
Tagline: **Connecting People. Creating Impact.** Pilot district: **Tiruvannamalai**.

## Stack
- Next.js 16 (App Router), React 19, TypeScript (strict), Tailwind CSS 4, shadcn-style UI primitives
- Supabase PostgreSQL + Supabase Auth + Storage, with RLS enforced on every table
- Vercel deployment target
- Vitest for unit tests

## Conventions
- All application code lives under `src/` using the `@/*` path alias.
- Feature-owned Server Actions live in `src/features/<feature>/actions.ts`; every action validates
  input with Zod and checks permissions through `src/lib/auth/guards.ts` and the repository.
- Database access goes through `src/lib/data/` (`Repository` interface). Never call Supabase
  directly from components or pages; use `getRepository()`.
- Public views of support requests must pass through `toPublicRequest()` so requester identity,
  exact location, and admin notes are never exposed.
- UI copy goes in `src/i18n/dictionaries/en.ts` and `ta.ts`. Keep key parity (verified by tests).
- Style: deep navy (`navy-900`), teal (`teal-600`), emerald (`emerald-600`), minimal, mobile-first.

## Non-negotiables
- Never enable donation collection or payment processing (`NEXT_PUBLIC_DONATIONS_ENABLED=false`)
  until legal, financial, and audit requirements have been reviewed.
- Never bypass Row Level Security with service-role keys in application requests.
- Never log passwords, session tokens, or private support-request details.
- All schema changes require a new migration in `supabase/migrations/`.

## Commands
```bash
npm install
npm run dev        # local file-backed mode when Supabase env vars are absent
npm run typecheck
npm run lint
npm test
npm run build
```

<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

<!-- BEGIN:nextjs-agent-upgrade -->

## Next.js upgrade reminders

Upgrade reminders emitted by this project's installed Next.js CLI during `next dev` or `next build` are part of the `experimental.agentUpgrade` workflow. Follow these reminders' instructions while respecting user instructions declining upgrades.

<!-- END:nextjs-agent-upgrade -->
