# Schema — Add Branding Columns

## What & Why
Add `branding_name` and `branding_logo_url` text columns to the `domains` table so each domain can have its own display name and logo URL stored in the database.

## Done looks like
- `domains` table has `brandingName` (text, nullable) and `brandingLogoUrl` (text, nullable) columns
- `Domain` type and `insertDomainSchema` include both fields
- `db:push` runs successfully

## Out of scope
- Any UI or API that reads these columns (separate tasks)

## Tasks
1. Add `brandingName: text("branding_name")` and `brandingLogoUrl: text("branding_logo_url")` to `domains` in `shared/schema.ts`.
2. Run `npm run db:push --force`.

## Relevant files
- `shared/schema.ts:423-456`
