# Domain Schema — Deployment URL Column

## What & Why
Add a `deploymentUrl` column to the `domains` table so each domain can have its own custom deployment URL (e.g. `bosch.ledgerlm.ai`, `nemko.ledgerlm.ai`). This is the foundation all other per-domain deployment tasks build on.

## Done looks like
- `domains` table has a `deployment_url` text column (nullable)
- `insertDomainSchema` and `Domain` type include the new field
- Schema is pushed to the database without data loss

## Out of scope
- UI changes
- Backend host-detection logic (separate task)

## Tasks
1. **Add column to schema** — Add `deploymentUrl: text("deployment_url")` to the `domains` pgTable in `shared/schema.ts`.
2. **Push schema** — Run `npm run db:push --force` to sync the column to the live database.

## Relevant files
- `shared/schema.ts:423-456`
