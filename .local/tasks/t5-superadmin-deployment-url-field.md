# Super Admin UI — Deployment URL Input Field

## What & Why
Add a single "Deployment URL" text input to both the create-domain and edit-domain forms in the Super Admin page so admins can set and update each domain's custom hostname through the UI.

## Done looks like
- Domain create form has a "Deployment URL" field (optional, placeholder e.g. `bosch.ledgerlm.ai`)
- Domain edit form shows the current deployment URL and allows editing
- The value is sent in the request body and persisted via `POST /api/domains` and `PATCH /api/domains/:id`

## Out of scope
- Branding fields (separate task)
- DNS configuration instructions

## Tasks
1. Add `deploymentUrl` to the create and edit form schemas and render a `<Input>` field for it in `SuperAdmin.tsx`.
2. Verify `server/routes.ts` passes `deploymentUrl` through to `createDomain` / `updateDomain`; add it if missing.

## Relevant files
- `client/src/pages/SuperAdmin.tsx`
- `server/routes.ts`
