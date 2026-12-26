# Deployment (Vercel + Supabase)

## 1. Supabase setup
1. Create a Supabase project (region closest to Tamil Nadu, e.g. Singapore `ap-southeast-1`).
2. Apply `supabase/migrations/20260101000000_init.sql` via `supabase db push` or the SQL editor.
3. Enable email auth in Authentication → Providers. Configure Site URL andRedirect URLs for your domain.
4. Copy Project URL, anon key, and service role key.

## 2. Vercel setup
1. Import the repository into Vercel (Framework Preset: Next.js, Node 22+).
2. Set environment variables:
   ```
   NEXT_PUBLIC_SUPABASE_URL
   NEXT_PUBLIC_SUPABASE_ANON_KEY
   SUPABASE_SERVICE_ROLE_KEY
   SESSION_SECRET              # long random value (used as fallback secret)
   NEXT_PUBLIC_APP_URL=https://your-domain.example
   NEXT_PUBLIC_PILOT_DISTRICT=Tiruvannamalai
   NEXT_PUBLIC_DONATIONS_ENABLED=false
   ```
3. Add `https://your-domain.example/auth/callback` to Supabase Auth redirect URLs.
4. Deploy. Vercel builds with `npm run build`.

## 3. Post-deploy verification
- `GET /api/health` → `{ "status": "ok", "mode": "supabase", "donationsEnabled": false }`
- Register a resident account, submit a support request, confirm it appears in `/admin/requests`.
- Register an organization account, submit profile, verify it in `/admin/organizations`, then
  propose and approve an initiative, submit a progress report, and verify it.
- Confirm `/` and `/transparency` render in both English and Tamil.

## 4. Operations
- Back up the Supabase database on a scheduled basis and test restores.
- Monitor `/admin` audit log and runtime error logs in Vercel.
- Keep `NEXT_PUBLIC_DONATIONS_ENABLED=false` until legal and financial reviews are complete.
- Replace the in-memory rate limiter with a shared store before scaling to multiple instances.
