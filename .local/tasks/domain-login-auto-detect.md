# Frontend — Login Page Domain Auto-Detection

## What & Why
When a user visits a domain-specific URL (e.g. `bosch.ledgerlm.ai`), the login page should automatically detect the domain, fetch its config from `GET /api/public/domain-config`, and show the correct auth method (OTP or Microsoft SSO) without the user needing to manually enter their domain. This removes friction for end-users on dedicated deployments.

## Done looks like
- On page load, login page calls `GET /api/public/domain-config` using the current hostname
- If the response identifies a known domain, the auth method (OTP or SSO) is pre-selected and the domain field is pre-filled / hidden
- If the host is not a known domain (e.g. `ledgerlm.ai` itself), login works exactly as before
- No breaking change to the existing login flow

## Out of scope
- Per-domain branding / logo (separate task)
- Backend host detection (separate task — this task depends on that one)

## Tasks
1. **Domain config fetch** — On mount, fetch `/api/public/domain-config`; store result in component state.
2. **Auto-fill auth method** — If a domain config is returned, pre-select the auth method and hide the domain selector dropdown.
3. **Fallback** — If no config returned (unknown host), keep existing login behaviour unchanged.

## Relevant files
- `client/src/pages/VerifyOTP.tsx`
- `client/src/pages/Welcome.tsx`
