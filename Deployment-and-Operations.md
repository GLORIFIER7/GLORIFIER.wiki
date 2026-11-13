# Deployment and Operations

## Preferred direction and current boundary

Cloudflare Workers is the preferred API/runtime target. Any remaining Vercel, Railway, or other hosting reference must be classified as active, transitional, test-only, or obsolete using repository and live evidence—not assumptions.

The current repository README states that the Cloudflare Workers-only migration is **incomplete**:

- The Worker handles GET /api/identity natively in src/worker.ts.
- Other backend-dependent API and authentication routes are not yet Worker-native.
- Those routes fail closed with HTTP 503 unless a separately reviewed HTTPS backend origin and exact-host allowlist are configured.
- A successful Worker build or workflow does not prove that a production deployment is live or that all critical routes have migrated.

Do not describe the target architecture as the current production state until the deployment revision and critical API, authentication, and data flows have been checked.

## Release checklist

- [ ] Confirm the target environment and intended commit SHA.
- [ ] Review the code and configuration diff.
- [ ] Confirm applicable CI, security, and dependency checks pass.
- [ ] Confirm required environment variables exist without revealing their values.
- [ ] Verify authentication and authorization boundaries.
- [ ] Run health checks and representative API smoke tests.
- [ ] Confirm database connectivity and migration compatibility.
- [ ] Document rollback steps and the responsible operator.
- [ ] Obtain explicit human authorization before production deployment.

## Production verification

Capture the deployment revision and observation timestamp, then probe the deployed URL and critical routes. Record expected and observed status codes, redacted response details, and any failed or skipped checks.

A successful build, green workflow, or deployment command does not by itself prove that the intended revision is serving production traffic.

## Failure response

Classify failures by scope: application, authentication, provider, database, network, or deployment. Prefer reversible containment and rollback over speculative changes. Preserve logs and correlation IDs while removing secrets and sensitive payloads.

Never claim 24/7 uptime without continuous, auditable monitoring data.

## Related operational references

- [Cloudflare Workers-only migration plan](https://github.com/GLORIFIER7/GLORIFIER/blob/main/docs/architecture/cloudflare-workers-only-migration.md)
- [NEURAL service operations](https://github.com/GLORIFIER7/GLORIFIER/tree/main/services/neural)
- [Full-stack verification gates](https://github.com/GLORIFIER7/GLORIFIER/blob/main/docs/full-stack-verification-gates.md)

[Return to Wiki Home](https://github.com/GLORIFIER7/GLORIFIER/wiki)