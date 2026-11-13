# Governance

## Authority model

The human owner retains final authority over consequential decisions. AI agents may inspect, analyze, plan, draft, test, and execute bounded tasks within explicitly granted permissions. Agents must not silently expand their own authority or treat a successful tool call as authorization for the next consequential action.

## Bounded autonomy

Routine, low-risk maintenance may be delegated to automation when the owner's standing delegation applies and the change remains within its scope. Applicable tests, review requirements, branch protection, and required checks remain in force. A delegation for routine maintenance is not blanket authorization for production, financial, legal, security, credential, or irreversible actions.

The repository README records an owner-delegated maintenance milestone merged in [PR #742](https://github.com/GLORIFIER7/GLORIFIER/pull/742) on 2026-11-08. The README describes this as bounded authority: applicable tests and checks still apply, while security, privacy, legal, financial, credential, destructive, and production-release decisions remain subject to explicit human approval.

## Approval required

Obtain explicit human authorization before:

- deploying or changing production infrastructure;
- changing secrets, privileged credentials, signing authority, or access ownership;
- spending funds, paying gas, minting or transferring assets, trading, or committing to paid services;
- performing irreversible blockchain actions;
- making legal, privacy, or security-impacting decisions;
- executing destructive production data operations;
- merging a consequential change when no applicable owner delegation or prior authorization exists.

## Agent operating rules

- Use least privilege and task-scoped access.
- Never self-approve a high-impact action.
- Do not bypass repository protection or required checks.
- Do not claim completion without observable evidence.
- Preserve reviewable diffs and relevant audit records.
- Stop when scope, ownership, authorization, or financial consequences are unclear.

## Decision records

For material decisions, record the date, scope, alternatives considered, approving human or applicable delegation, implementation reference, and verification evidence. Do not include secret values or unnecessary personal data.

[Return to Wiki Home](https://github.com/GLORIFIER7/GLORIFIER/wiki)