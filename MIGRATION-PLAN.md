# Legacy website migration inventory

The supplied `NAIPENDA(3).html` was inspected as the legacy source. It contains references to:
- prayer_requests
- join_applications
- partnership_requests
- ads
- articles
- books
- gallery
- events
- media
- team_members
- ministries_images
- Supabase Storage bucket `zimrah-media`
- English/Kiswahili language logic
- Zimrah Secretary chatbot
- five-click logo admin entry

This React package is a new foundation. It does not delete, rename, overwrite, or migrate any legacy Supabase table. Before importing legacy records, inspect the actual Supabase schema, columns, constraints, storage policies and row-level security. The current public site uses namespaced `zn_` tables for a safe parallel start.

The previous HTML also contains client-side admin credential patterns. They must not be copied into production. This package instead uses a Supabase Edge Function to verify the password server-side and then establishes a Supabase Auth session.

## Modules in this delivery
- Public homepage and ten division routes
- Dynamic news feed from `zn_posts`
- Public contact form saving to `zn_contact_messages`
- Admin CRUD foundation for posts, books, events, media, divisions and contact messages
- SQL starter schema and role-aware admin policies
- Edge Function login endpoint

## Not yet completed
- Importing old records and uploaded media
- Full bilingual editing and language switcher
- Image/video upload UI and storage bucket policy
- Prayer, membership, partnership and advertising management
- Team/leadership management
- AI chatbot grounded on approved site content
- Revision history, audit log, granular admin roles and export
- Final live testing with the user's Supabase project

These require a schema audit and the user's own Supabase project configuration. Do not describe the package as fully production-ready until those are completed and tested.
