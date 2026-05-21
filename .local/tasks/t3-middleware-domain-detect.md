# Middleware — Domain Detection from Host Header

## What & Why
Create a single Express middleware file that reads the HTTP `Host` header, strips the port, calls `getDomainByDeploymentUrl()`, and attaches the result as `req.detectedDomain` on every request.

## Done looks like
- `server/middleware/domainDetect.ts` exists and exports a named Express middleware
- Middleware is registered in `server/index.ts` or `server/routes.ts` before all routes
- `req.detectedDomain` is typed (extend `express.Request`) and contains the `Domain` object or `null`

## Out of scope
- The public API endpoint that exposes domain config (separate task)

## Tasks
1. Create `server/middleware/domainDetect.ts` with the host-parsing and `getDomainByDeploymentUrl` lookup.
2. Extend Express `Request` type to include `detectedDomain: Domain | null`.
3. Register the middleware globally in the server entry point.

## Relevant files
- `server/storage.ts`
- `server/routes.ts`
