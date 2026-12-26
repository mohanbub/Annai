# Architecture

## Layers
```
src/app/            Next.js App Router: public routes, (auth), (dashboard) groups, API routes
src/components/     Shared UI primitives (shadcn/ui style), layout, navigation, status badges
src/features/       Feature-scoped Server Actions and client forms (auth, requests, organizations,
                    initiatives, volunteer, admin, contact)
src/lib/            Repository abstraction, Supabase & local adapters, validation, guards, utils
src/hooks/          Client hooks (useActionForm, useI18n)
src/i18n/           English/Tamil dictionaries, locale cookie, provider, server helpers
src/types/          Domain unions and entity interfaces
supabase/migrations SQL schema, RLS policies, triggers, indexes, storage policies
```
Every route runs on the server by default. Mutations use Server Actions with `useActionState`
and Zod validation; public JSON endpoints live under `src/app/api/`.

## Data access
`src/lib/data/index.ts` selects `SupabaseRepository` when Supabase env vars are present, otherwise
`LocalRepository` (file-backed development store). Both implement the same `Repository` contract,
so authorization rules and page logic are identical in both modes.

All RLS enforcement lives in PostgreSQL (`supabase/migrations/`). The repository layer adds
explicit role checks as defense in depth before sensitive operations.

## Roles
| Role | Capabilities |
| --- | --- |
| `user` | Submit/view own support requests, apply to volunteer, manage profile |
| `volunteer` | All user capabilities; may be assigned to matched requests |
| `organization` | All user capabilities + organization profile and initiative proposals/progress reports |
| `admin` | Full review, verification, role management, impact reports, audit log |

Admin accounts cannot be self-registered. The first admin is created in Supabase Auth and promoted
via SQL (see `DATABASE.md`).

## Privacy model
Support requests support `public`, `limited`, and `private` visibility. `public` requests appear in
the public listing only after passing through `toPublicRequest()`, which removes `requester_id`,
`location_detail`, `needed_by`, `assigned_volunteer_id`, and `admin_notes`.

## Internationalization
Locale is stored in the `inai_locale` cookie; `I18nProvider` updates optimistically on switch and
server-renders translated content. Dictionary key parity between `en` and `ta` is enforced by a test.

## Financial readiness
No payment tables, endpoints, or UI flows exist. `NEXT_PUBLIC_DONATIONS_ENABLED` defaults to `false`
and `/api/health` reports its state. Donations remain disabled until legal/financial review.
