# Zimrah Network — React website package

This package is a substantial React + TypeScript foundation for the Zimrah Network website, designed to be uploaded to GitHub and deployed on Netlify using a phone or computer.

## Included
- Responsive navy/gold homepage and navigation
- Ten division pages
- Dynamic published news feed
- Public contact form connected to Supabase
- Admin dashboard foundation with CRUD for news, books, events, media, divisions and contact messages
- Five-click brand shortcut to `/admin`
- Password-only admin form verified through a Supabase Edge Function
- Namespaced Supabase schema and role-based RLS policies
- Netlify SPA redirect and deployment configuration
- Legacy migration inventory based on `NAIPENDA(3).html`

## Run locally
Install Node.js, extract ZIP, then:
```bash
npm install
cp .env.example .env
npm run dev
```
On Windows, create `.env` manually by copying `.env.example`.

## Supabase configuration
1. Back up and inspect the existing Supabase project first. Do not delete old tables.
2. Review and apply `supabase/schema.sql` in SQL Editor. It creates `zn_` tables alongside old tables.
3. Create a Supabase Auth user for the administrator.
4. Insert that Auth user's UUID into `public.zn_admin_users` with role `owner`.
5. Deploy `supabase/functions/zimrah-admin-login` using the Supabase CLI.
6. Set Edge Function secrets `ADMIN_EMAIL` and `ADMIN_PASSWORD`. The admin Auth user's password must match `ADMIN_PASSWORD`.
7. Add project URL and public anon key to `.env` and Netlify environment variables.

The Edge Function keeps the admin email server-side. Do not put a service-role key in frontend code or GitHub. The original password discussed earlier should be changed to a strong private password before launch.

## Netlify
Build command: `npm run build`
Publish directory: `dist`
Add environment variables:
- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY`

Then connect the custom domain `zimrahnetwork.co.tz` in Netlify and follow its DNS instructions.

## Important scope and honest status
This is a more complete application foundation, but it is not yet a fully migrated, production-tested CMS. The legacy HTML contains existing features/tables including prayer requests, membership applications, partnership requests, ads, articles, books, gallery, events, media, team members, ministry images, bilingual content and chatbot. Those old records and workflows must be mapped to the real existing Supabase schema and tested before they are claimed as migrated.

The current Admin UI manages the new `zn_` tables. File uploads, prayer requests, membership/partnership/advertisement modules, leadership, bilingual editing UI, audit logs, chatbot knowledge retrieval and data migration are subsequent modules. Do not reset the existing database.
