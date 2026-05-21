# Storage — getDomainByDeploymentUrl Method

## What & Why
Add a single storage method `getDomainByDeploymentUrl(url: string)` to `IStorage` and `DatabaseStorage` so the host-detection middleware can look up a domain by its custom URL.

## Done looks like
- `IStorage` interface declares `getDomainByDeploymentUrl(url: string): Promise<Domain | undefined>`
- `DatabaseStorage` implements it with a Drizzle `eq(domains.deploymentUrl, url)` query
- No other files are touched

## Out of scope
- Middleware or route changes (separate tasks)

## Tasks
1. Add the method signature to `IStorage` in `server/storage.ts`.
2. Implement the method in `DatabaseStorage` using an `eq` filter on `domains.deploymentUrl`.

## Relevant files
- `server/storage.ts:120-145`
- `shared/schema.ts:423-456`
