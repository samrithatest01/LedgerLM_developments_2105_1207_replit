# Frontend — Show Domain Branding in App Header

## What & Why
After login, the app header/sidebar should display the domain's `brandingName` and `brandingLogoUrl` fetched from `GET /api/public/domain-config` (or from the user's session domain) instead of the default LedgerLM name and logo.

## Done looks like
- App header/sidebar logo is replaced with the domain logo when `brandingLogoUrl` is set
- App header/sidebar title is replaced with `brandingName` when set
- Falls back to LedgerLM defaults when no domain branding is configured

## Out of scope
- Custom colour themes per domain

## Tasks
1. In the app layout component (sidebar or header), fetch or read the cached domain-config result.
2. Render the domain logo and name conditionally, with LedgerLM defaults as fallback.

## Relevant files
- `client/src/App.tsx`
