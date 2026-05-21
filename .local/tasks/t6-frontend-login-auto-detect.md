# Frontend — Login Auto-Detection from Domain Config

## What & Why
On page load the login page calls `GET /api/public/domain-config` using the current browser hostname. If a known domain is returned, the auth method (OTP or Microsoft SSO) is automatically pre-selected and the domain field is pre-filled or hidden — removing friction for users on dedicated deployments.

## Done looks like
- Login page fetches `/api/public/domain-config` on mount (no auth required)
- If `authMethod === 'microsoft_sso'`, the SSO login button is shown by default
- If `authMethod === 'otp'`, the OTP email input is shown by default
- If no domain is detected, existing login behaviour is unchanged

## Out of scope
- Domain branding / logo display (separate task)

## Tasks
1. On mount, fetch `/api/public/domain-config`; store `detectedDomain` in component state.
2. Conditionally render the correct auth UI based on `detectedDomain.authMethod`.
3. Preserve fallback behaviour when no domain is detected.

## Relevant files
- `client/src/pages/Welcome.tsx`
- `client/src/pages/VerifyOTP.tsx`
