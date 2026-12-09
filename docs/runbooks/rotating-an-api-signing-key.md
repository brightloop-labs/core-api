# Runbook: Rotating an API signing key

_Last reviewed: 2026-12-09_

## When to use this
Use this runbook when the situation in the title applies to a service owned by this repository.

## Steps
1. Create the new key in the secrets manager.
2. Deploy with both keys accepted.
3. Switch signing to the new key.
4. Remove the old key after 24 hours.

## Escalation
If the steps do not resolve it, page the on-call engineer.
