# Data and Integrations

## Data-store responsibilities

The repository documentation describes Supabase as the intended destination for basic operational databases. Neon may remain temporarily or for explicitly assigned workloads. The coexistence of two database services does not imply replication, synchronization, or parity.

Define the authoritative source for each dataset and record the responsible service before any migration or cutover. Treat the revenue/ledger authority and application operational data as separately governed datasets unless an explicit architecture record says otherwise.

## Migration controls

1. Inventory tables, schemas, indexes, constraints, roles, scheduled jobs, and consumers.
2. Define the authoritative source and owner for each dataset.
3. Back up data and test restore procedures before migration.
4. Apply versioned, reviewed schema migrations.
5. Validate row counts, key constraints, sampled records, and application behavior.
6. Establish a documented cutover and rollback plan.
7. Reconcile post-cutover writes and monitor failures before retiring the old path.

## External integrations

For every provider, model, tool, or chain integration, document:

- purpose and owning service;
- required permissions and authorization boundary;
- secret location (never the secret value);
- quota, budget, and rate limits;
- timeout, retry, and fallback policy;
- data sent and received;
- live health probe and last verified observation;
- limitations and recovery procedure.

An adapter, provider registry entry, configuration variable, installed app, workflow, or successful mock test does not by itself prove a live integration.

## Interoperability

A2A, MCP, API, and provider handoffs must be evaluated against the exact protocol/version and implemented capability. Record transport, authentication, identity, authorization, schema compatibility, error behavior, and test evidence separately. Do not claim full conformance from a partial contract test.

## Privacy and data minimization

Keep credentials, recovery phrases, signer secrets, and unnecessary personal data out of source control and documentation. Publish only the minimum operational evidence needed to support a claim. Redact tokens and sensitive payloads from logs and screenshots.

[Return to Wiki Home](https://github.com/GLORIFIER7/GLORIFIER/wiki)