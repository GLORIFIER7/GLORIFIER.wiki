# Architecture

## Design goal

GLORIFIER is a provider-neutral orchestration and governance layer intended to coordinate models, agents, tools, data, and compute through an explicit control plane. It does not replace intelligence providers, and the existence of an adapter or provider entry does not prove that a live connection is working.

## Logical architecture

- **Human owner:** retains the highest authority for consequential decisions, approvals, and delegation boundaries.
- **GEAS / governance control plane:** defines identity, policy, permissions, authorization, approval requirements, and evidence expectations.
- **AI orchestration and specialist agents:** plan, coordinate, and perform bounded tasks using eligible providers and tools.
- **Execution services:** host application and API behavior. The NEURAL service is maintained separately within this monorepo and has its own Python dependencies, tests, Docker build context, and deployable Cloudflare Worker.
- **External providers and tools:** models, data sources, integrations, and blockchain networks. Each requires its own credentials, permissions, quotas, and health checks.
- **Evidence and reconciliation:** record task outcomes, independent checks, and discrepancies. An unobserved external outcome remains unverified.

## Runtime and deployment boundaries

The preferred API/runtime direction is Cloudflare Workers. The repository's current README describes the migration as **incomplete**:

- The Worker handles `GET /api/identity` natively in `src/worker.ts`.
- Other backend-dependent API and authentication routes are not yet Worker-native. They fail closed with HTTP `503` unless a separately reviewed HTTPS backend origin and exact-host allowlist are configured.
- A successful Worker build or workflow does not prove a production deployment or a complete route migration.
- Node.js `24.12.0` or newer is the application runtime requirement recorded in the repository.

NEURAL is a separate execution service under `services/neural/`. Its existence and build assets do not, by themselves, prove that a deployed NEURAL endpoint is healthy or connected to the control plane.

## Data responsibilities

The repository documentation describes Supabase as the intended destination for basic operational data, while Neon may remain temporarily or for explicitly assigned workloads. Two configured data stores do not imply replication, synchronization, or a single authoritative source. Define ownership and reconciliation per dataset before migration or cutover.

## Architectural requirements

1. Authenticate callers and authorize every protected operation server-side.
2. Keep provider credentials in managed secrets; never expose them to browser clients.
3. Apply timeouts, bounded retries, quotas, and safe error handling.
4. Log correlation IDs and outcomes without logging secrets or sensitive payloads.
5. Keep consequential production, financial, credential, security, and irreversible actions inside their required approval gates.
6. Document provider fallback behavior and distinguish fallback success from primary-provider success.
7. Label target architecture separately from implemented and live-verified behavior.

## Source references

- [Current repository README](https://github.com/GLORIFIER7/GLORIFIER/blob/main/README.md)
- [NEURAL integration contract](https://github.com/GLORIFIER7/GLORIFIER/blob/main/docs/architecture/neural-engine-integration.md)
- [Cloudflare Workers-only migration plan](https://github.com/GLORIFIER7/GLORIFIER/blob/main/docs/architecture/cloudflare-workers-only-migration.md)
- [Architecture documentation directory](https://github.com/GLORIFIER7/GLORIFIER/tree/main/docs/architecture)

[Return to Wiki Home](https://github.com/GLORIFIER7/GLORIFIER/wiki)