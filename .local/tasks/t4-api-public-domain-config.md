# API — GET /api/public/domain-config Endpoint

## What & Why
Add a single unauthenticated `GET /api/public/domain-config` endpoint that returns safe public fields from `req.detectedDomain` (name, authMethod, aiProvider). The frontend login page calls this on page load to know which auth flow to show.

## Done looks like
- `GET /api/public/domain-config` returns `{ name, authMethod, aiProvider }` when the host matches a known domain
- Returns `{ name: null }` when the host is unknown — no 404, no auth required
- Sensitive fields (API keys, SSO secrets) are never included in the response

## Out of scope
- Branding fields (added in a separate task after branding columns exist)
- Frontend changes (separate task)

## Tasks
1. Add `GET /api/public/domain-config` route in `server/routes.ts` that reads `req.detectedDomain` and returns the safe subset of fields.

## Relevant files
- `server/routes.ts`
