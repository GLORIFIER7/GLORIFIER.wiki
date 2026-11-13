# Evidence and Verification

## Status labels

- **FULLY VERIFIED:** every defined check for the exact stated scope passed using current evidence.
- **VERIFIED:** the specific claim has direct supporting evidence.
- **PARTIALLY VERIFIED:** evidence supports part of the claim, but material checks remain.
- **NOT VERIFIED:** evidence is absent, stale, or insufficient.
- **DEGRADED:** a live observation shows that the requirement is not met.
- **NOT OBSERVABLE:** current access cannot establish the state.

## Evidence record

For each material claim, capture:

- the claim and its exact scope;
- source URL, workflow run, commit SHA, deployment revision, or probe;
- observation timestamp and environment;
- expected result and observed result;
- test method and result;
- limitations, failures, skipped checks, and next action.

## Verification rules

1. Prefer direct, current evidence over inference or design intent.
2. Distinguish static analysis, unit tests, integration tests, end-to-end tests, and live production probes.
3. State skipped checks and missing observability explicitly.
4. Do not infer production health from CI success.
5. Do not claim a provider is connected because credentials or environment variables exist; perform an authorized live check.
6. Do not claim database synchronization without comparing defined datasets or reconciliation evidence.
7. Do not claim a blockchain transaction, mint, ownership, or balance without checking the relevant chain and exact address.
8. Re-check the exact commit and environment before describing a result as current.

## Evidence hierarchy

- **Source evidence:** code, configuration, schemas, and reviewed documentation show what is defined or implemented.
- **Test evidence:** named checks show what passed or failed for a specific revision.
- **Runtime evidence:** authenticated health checks and service probes show what responded at the observation time.
- **External evidence:** provider APIs, chain explorers, transaction receipts, or reconciliation records support claims outside the repository.

These evidence types answer different questions and must not be substituted for one another.

## Reporting

Use precise wording: report what was tested, what was observed, when it was observed, and what remains unknown. A missing signal is NOT VERIFIED or NOT OBSERVABLE—not success.

[Return to Wiki Home](https://github.com/GLORIFIER7/GLORIFIER/wiki)