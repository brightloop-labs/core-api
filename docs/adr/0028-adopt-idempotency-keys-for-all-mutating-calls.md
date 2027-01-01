# ADR-0028: Adopt idempotency keys for all mutating calls

- Status: Accepted
- Date: 2027-01-01
- Repository: core-api

## Context
Clients retry on timeouts, which produced duplicate records.

## Decision
Mutating endpoints accept an Idempotency-Key header and store the response for 24 hours.

## Consequences
- Safe retries for every client
- Extra storage for cached responses
