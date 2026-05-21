# Backend — Domain Detection from Host Header

## What & Why
Add Express middleware that reads the HTTP `Host` header on every request, looks up the matching domain in the `domains` table by `deployment_url` or `name`, and attaches `req.detectedDomain` to the request context. This enables all downstream routes to know which tenant they are serving without the user having to specify it.

## Done looks like
- Every API request has `req.detectedDomain` populated (or `null` for unrecognised hosts)
- `GET /api/public/domain-config` returns `{ name, authMethod, aiProvider, brandingName }` for the current host — no auth required
- Existing routes continue to work unchanged

## Out of scope
- Frontend changes (separate task)
- Branding/logo per domain

## Tasks
1. **Middleware** — Create `server/middleware/domainDetect.ts` that queries `getDomainByDeploymentUrl(host)` and sets `req.detectedDomain`.
2. **Storage method** — Add `getDomainByDeploymentUrl(url: string): Promise<Domain | undefined>` to `IStorage` and `DatabaseStorage`.
3. **Public config endpoint** — Add `GET /api/public/domain-config` in `server/routes.ts` that uses `req.detectedDomain` to return safe public fields.

## Relevant files
- `server/storage.ts:120-145`
- `server/routes.ts`
- `shared/schema.ts:423-456`
