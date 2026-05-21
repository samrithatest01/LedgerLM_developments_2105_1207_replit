# Frontend — Show Domain Branding on Login Page

## What & Why
Use the `brandingName` and `brandingLogoUrl` returned by `GET /api/public/domain-config` to render the domain's logo and display name on the login/welcome page instead of the default LedgerLM branding.

## Done looks like
- Login page shows the domain logo (`<img>`) when `brandingLogoUrl` is set; falls back to the LedgerLM default logo otherwise
- Login page shows `brandingName` as the heading when set; falls back to "LedgerLM" otherwise
- Visual change is only present when a known domain is detected

## Out of scope
- App header branding (separate task)

## Tasks
1. Read `brandingName` and `brandingLogoUrl` from the domain-config fetch result already present in the login component.
2. Conditionally render the domain logo and name; keep existing defaults as fallback.

## Relevant files
- `client/src/pages/Welcome.tsx`
- `client/src/pages/VerifyOTP.tsx`
