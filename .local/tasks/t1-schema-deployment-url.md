# Schema — Add deployment_url Column

## What & Why
Add a single `deployment_url` text column to the `domains` table so each domain can store its custom hostname (e.g. `bosch.ledgerlm.ai`).

## Done looks like
- `domains` table has `deployment_url` (text, nullable) column in `shared/schema.ts`
- `Domain` type and `insertDomainSchema` include the field
- `db:push` runs successfully with no data loss

## Out of scope
- Any logic that reads or uses this column (separate tasks)

## Tasks
1. Add `deploymentUrl: text("deployment_url")` to the `domains` pgTable in `shared/schema.ts`.
2. Run `npm run db:push --force` to sync the column to the live database.

## Relevant files
- `shared/schema.ts:423-456`
