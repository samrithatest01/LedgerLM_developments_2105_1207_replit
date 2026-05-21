# Super Admin UI — Deployment URL Field

## What & Why
Add a "Deployment URL" input field to the domain create and edit forms in the Super Admin page so admins can set each domain's custom URL (e.g. `bosch.ledgerlm.ai`) through the UI. The value is saved to the `deployment_url` column added in the schema task.

## Done looks like
- Domain create form has a "Deployment URL" text input field
- Domain edit form shows and allows editing of the deployment URL
- Value is sent to `POST /api/domains` and `PATCH /api/domains/:id` and persisted
- Field is optional — leaving it blank means no custom URL is assigned

## Out of scope
- DNS / hosting configuration (manual infrastructure step)
- Frontend login routing (separate task)

## Tasks
1. **Form field** — Add a `deploymentUrl` field to both the create-domain and edit-domain form schemas and UI in `SuperAdmin.tsx`.
2. **API passthrough** — Confirm `POST /api/domains` and `PATCH /api/domains/:id` in `server/routes.ts` already pass `deploymentUrl` through; add it if missing.

## Relevant files
- `client/src/pages/SuperAdmin.tsx`
- `server/routes.ts`
- `shared/schema.ts:1176`
