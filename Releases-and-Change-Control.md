# Releases and Change Control

## Pull-request workflow

- Keep changes small, traceable, and scoped.
- Describe the issue, implementation, tests, risks, and rollback.
- Inspect all changed files and generated artifacts.
- Require the checks applicable to the affected paths and risk level.
- Resolve review feedback before merging.
- Record the final merge commit and deployment revision separately.

## Delegated maintenance

The repository README records a bounded owner-delegated maintenance milestone merged in [PR #742](https://github.com/GLORIFIER7/GLORIFIER/pull/742) on 2026-11-08. Routine low-risk maintenance may proceed only within the scope of the applicable delegation and required checks. This does not authorize bypassing branch protection or taking high-impact, financial, security, credential, destructive, or production-release actions without the required explicit approval.

Do not merge a PR merely because it exists, because a bot recommends it, or because one workflow is green. Confirm the required checks and review state for the exact head SHA.

## Approval boundaries

A passing check is evidence about that check only. It does not automatically authorize a merge, release, production deployment, secret change, financial commitment, or irreversible operation.

## Release record

Include the release identifier, commit SHA, environment, approving human or applicable delegation, checks performed, deployment timestamp, smoke-test results, known limitations, and rollback reference.

## Rollback

Prefer a known-good revision and reversible configuration changes. After rollback, verify the live service and record the observed state. Avoid destructive database rollback unless its data-loss implications have been reviewed and approved.

## Documentation change control

Keep documentation aligned with observed reality. Label aspirational architecture as target state, date time-sensitive status notes, link to inspectable evidence, and remove stale claims when evidence changes.

[Return to Wiki Home](https://github.com/GLORIFIER7/GLORIFIER/wiki)