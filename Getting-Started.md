# Getting Started

## For contributors

1. Open the [GLORIFIER repository](https://github.com/GLORIFIER7/GLORIFIER).
2. Read the root README, [contribution guide](https://github.com/GLORIFIER7/GLORIFIER/blob/main/CONTRIBUTING.md), and applicable security policy before changing code.
3. Create a focused branch and make the smallest testable change.
4. Install the locked dependencies and run the checks relevant to the changed area.
5. Inspect the complete diff, including generated files and workflow changes.
6. Open a pull request describing the problem, implementation, test evidence, risks, and rollback notes.
7. Wait for required checks and review. Do not bypass branch protection or treat a green build as production-release authorization.

## Local application setup

The repository README records Node.js 24.12.0 or newer and npm as the application runtime requirements.

```bash
npm ci
npm run build
```

Useful scripts documented by the repository include:

| Command | Purpose |
|---|---|
| npm run dev | Start the development server |
| npm run build | Build the frontend and compiled server bundle |
| npm run lint | Run the TypeScript no-emit check |
| npm run test:architecture | Run the architecture-core test |
| npm run test:geas-all | Run configured GEAS reconciliation, enterprise-controls, and scientist tests |
| npm run validate:geas-architecture | Validate GEAS architecture requirements |
| npm run scan:geas-architecture | Run the GEAS architecture scan |

Some specialized scripts require environment variables, credentials, external services, or additional setup. Check package.json and the relevant service documentation before running them.

## For operators

- Confirm the environment, deployment revision, and scope under review.
- Check provider and database configuration without printing secret values.
- Run health and authentication-boundary probes.
- Record timestamps, endpoint paths, HTTP status codes, and redacted results.
- Escalate missing evidence rather than reporting successful verification.
- Separate code-level test results from live deployment and external-provider results.

## NEURAL service

NEURAL is maintained in this monorepo at [services/neural/](https://github.com/GLORIFIER7/GLORIFIER/tree/main/services/neural). Follow its [service README](https://github.com/GLORIFIER7/GLORIFIER/blob/main/services/neural/README.md) for Python-specific setup; do not assume that the Node.js root setup installs or validates the NEURAL environment.

## Mobile-first security note

When operating from Android or another mobile device, use GitHub's authenticated web interface for review and authorization. Never paste private keys, recovery phrases, API tokens, database credentials, or other secrets into chat, issues, pull requests, commits, or Wiki pages.

[Return to Wiki Home](https://github.com/GLORIFIER7/GLORIFIER/wiki)