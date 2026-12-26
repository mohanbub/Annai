# INAI — Connecting People. Creating Impact.

INAI is a community support and social-impact technology platform for Tamil Nadu, piloting in
**Tiruvannamalai**. It connects people who need support with neighbours, volunteers, verified NGOs,
donors, and community organizations — with verified initiatives and transparent progress reporting.

## Features
- **Public website**: Home, About, Explore Initiatives (filter/search), How It Works, Volunteer,
  Verified Organizations, Transparency, Contact — in **English and Tamil**.
- **Accounts & dashboards**: Secure registration/login, role-based dashboards, editable profiles.
- **Support requests**: Education, community, emergency, accessibility, and basic-needs requests
  with urgency, district, and three privacy levels. Public listings strip sensitive fields.
- **Volunteer network**: Application with interests, availability, and skills; admin review.
- **Organization portal**: Profile creation, verification workflow, initiative proposals, progress reports.
- **Admin dashboard**: User/role management, request triage, organization verification, initiative
  approval, volunteer review, impact reports, and audit logs.
- **Transparency**: Public approved initiatives, admin-verified progress updates, published impact reports.
- **Financial readiness**: Donation/payment collection intentionally disabled pending legal & financial review.

## Get started
```bash
npm install
cp .env.example .env.local
npm run dev
```

Without Supabase credentials, INAI runs in **local mode** using a file-backed JSON store in
`.data/store.json` with scrypt password hashing and HMAC-signed session cookies. Seed accounts:

| Role | Email | Password |
| --- | --- | --- |
| Admin | `admin@local.inai` | `Admin@12345` |
| Organization | `org@local.inai` | `Org@12345` |
| Volunteer | `volunteer@local.inai` | `Volunteer@12345` |
| Resident | `resident@local.inai` | `Resident@12345` |

To use hosted Supabase, set `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, and
`SUPABASE_SERVICE_ROLE_KEY`, then apply `supabase/migrations/` (see `DATABASE.md`).

## Quality checks
```bash
npm run typecheck
npm run lint
npm test
npm run build
```

See `ARCHITECTURE.md`, `SECURITY.md`, `DATABASE.md`, and `DEPLOYMENT.md` for details.
