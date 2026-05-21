# Per-Domain Branding (Logo & Display Name)

## What & Why
Allow each domain to show its own company display name and logo on the login page and app header. Add `brandingName` and `brandingLogoUrl` columns to the `domains` table and expose them via the public domain-config endpoint and the Super Admin edit form.

## Done looks like
- `domains` table has `branding_name` (text) and `branding_logo_url` (text) columns
- Super Admin domain edit form has "Display Name" and "Logo URL" fields
- Login page shows the domain's display name and logo if configured (falls back to "LedgerLM" / default logo otherwise)
- App header respects the domain branding when user is logged in

## Out of scope
- Custom colour themes / CSS per domain
- Image upload (URL-based only for now)

## Tasks
1. **Schema** — Add `brandingName` and `brandingLogoUrl` columns to `domains` table; run `db:push`.
2. **Public endpoint** — Include `brandingName` and `brandingLogoUrl` in the response of `GET /api/public/domain-config`.
3. **Super Admin UI** — Add "Display Name" and "Logo URL" inputs to the domain create/edit form.
4. **Login page** — Display the branding name and logo fetched from domain-config.
5. **App header** — Show branding name and logo for the active domain session.

## Relevant files
- `shared/schema.ts:423-456`
- `client/src/pages/SuperAdmin.tsx`
- `client/src/pages/Welcome.tsx`
- `client/src/pages/VerifyOTP.tsx`
