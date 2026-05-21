# Super Admin UI — Branding Name & Logo URL Fields

## What & Why
Add "Display Name" and "Logo URL" inputs to the domain create/edit forms in Super Admin so admins can configure per-domain branding through the UI.

## Done looks like
- Domain create and edit forms have a "Display Name" text input and a "Logo URL" text input
- Both values are saved to `branding_name` and `branding_logo_url` via existing domain create/update API calls

## Out of scope
- Image upload (URL-based input only)
- Frontend rendering of branding on login/header (separate tasks)

## Tasks
1. Add `brandingName` and `brandingLogoUrl` to the form schema in `SuperAdmin.tsx`.
2. Render the two new `<Input>` fields in both the create and edit sections.
3. Confirm `server/routes.ts` passes both fields through to storage; add them if missing.

## Relevant files
- `client/src/pages/SuperAdmin.tsx`
- `server/routes.ts`
