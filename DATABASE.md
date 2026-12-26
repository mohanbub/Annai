# Database

Schema source of truth: `supabase/migrations/20260101000000_init.sql`.

## Tables
| Table | Purpose |
| --- | --- |
| `profiles` | 1:1 with `auth.users`; role, district, language, contact details |
| `organizations` | NGO profiles, focus areas, verification status/notes |
| `support_requests` | Resident support needs, category, urgency, privacy level, status |
| `volunteer_applications` | One application per user, interests, availability, review status |
| `initiatives` | Organization proposals reviewed before public discovery |
| `initiative_updates` | Progress reports requiring admin verification before publication |
| `impact_reports` | Published period summaries with JSON metrics |
| `contact_messages` | Public contact form submissions (admin-only reading) |
| `audit_logs` | Append-only administrative action trail |

## Applying migrations
```bash
supabase start
supabase db reset            # applies migrations locally
# or for a hosted project:
supabase db push --project-ref <ref>
```

## Creating the first administrator
1. Register a user in the app or Supabase Auth.
2. Promote that user in SQL (replace the email):
```sql
update public.profiles set role = 'admin'
where email = 'admin@example.org';
```
3. Other roles can then be managed in `/admin/users`.

## RLS summary
- `profiles`: own row or admin.
- `organizations`: verified rows public; owner/admin may view all; admin controls verification.
- `support_requests`: own, assigned volunteer, admin, or `public` + `open/in_review/matched`.
- `initiatives`: `approved`/`completed` public; organization owner and admin see own/all.
- `initiative_updates`: `verified` on public initiatives, plus owner/admin.
- `impact_reports`: `published` public; admin full access.
- `contact_messages`: insert by anyone; read/update admin only.
- `audit_logs`: insert/read admin only.

## Local development store
When Supabase env vars are absent, INAI uses `.data/store.json` with deterministic seed data
(Tiruvannamalai pilot) so the entire application is functional without external services.
Delete `.data/` to reset local data.
