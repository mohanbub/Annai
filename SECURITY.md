# Security

## Authentication
- **Supabase mode**: Supabase Auth with `@supabase/ssr` cookie sessions, email/password, and PKCE
  callback at `/auth/callback`. `getCurrentUser()` resolves via `auth.getUser()` (not raw JWT claims).
- **Local mode**: scrypt-hashed passwords with random per-user salt, HMAC-SHA256 signed HttpOnly
  session cookies (7-day TTL), constant-time signature comparison. A persistent secret is generated
  in `.data/.secret` when `SESSION_SECRET` is not set.

## Authorization
- PostgreSQL Row Level Security is enabled on all 9 application tables plus storage buckets.
- `public.is_admin()` and `public.is_verified_organization()` are `SECURITY DEFINER` helpers with
  fixed `search_path` to avoid RLS recursion and search-path hijacking.
- Triggers prevent non-admins from changing roles or verification fields.
- Server Actions re-check roles via `src/lib/auth/guards.ts` before repository calls.
- Private support-request fields are stripped in public DTOs (`toPublicRequest`).

## Transport & headers
- `next.config.ts` sets `X-Content-Type-Options`, `Referrer-Policy`, `X-Frame-Options`, and
  `Permissions-Policy`. Cookies use `HttpOnly`, `SameSite=Lax`, and `Secure` in production.
- Deploy behind HTTPS (Vercel provides TLS by default).

## Input handling & abuse prevention
- All Server Actions and API routes validate with Zod; no raw SQL interpolation from user input.
- Rate limiting (`src/lib/rate-limit.ts`) applies to `/api/contact` (5/hour/IP) and
  `/api/requests` (20/hour/user). For multi-instance production, replace with a shared store.
- No secrets are exposed with `NEXT_PUBLIC_`. `SUPABASE_SERVICE_ROLE_KEY` is server-only.

## Auditability
Administrative actions (role changes, verification, status changes, report publishing) write to
`audit_logs`, visible to admins in `/admin`.

## Financial controls
Donations and payments are disabled. Do not add payment keys, currency fields, or checkout flows
until legal registration, financial controls, and audit processes are approved.

## Reporting a vulnerability
Contact `contact@inai.org.in` with reproduction steps. Do not exploit community data.
