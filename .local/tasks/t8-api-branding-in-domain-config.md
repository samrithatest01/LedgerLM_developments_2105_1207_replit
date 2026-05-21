# API — Add Branding Fields to /api/public/domain-config

## What & Why
Extend the existing `GET /api/public/domain-config` response to include `brandingName` and `brandingLogoUrl` so the frontend can render domain-specific branding without additional API calls.

## Done looks like
- `GET /api/public/domain-config` response now includes `brandingName` and `brandingLogoUrl` (both nullable)
- No other endpoint is changed

## Out of scope
- Frontend rendering of the branding fields (separate tasks)

## Tasks
1. Update the `GET /api/public/domain-config` handler in `server/routes.ts` to include `brandingName` and `brandingLogoUrl` from `req.detectedDomain`.

## Relevant files
- `server/routes.ts`
