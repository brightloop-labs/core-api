# Runbook: Rolling back a failed deployment

_Last reviewed: 2026-12-11_

## When to use this
Use this runbook when the situation in the title applies to a service owned by this repository.

## Steps
1. Pause the rollout in the deployment tool.
2. Check error rates on the service dashboard.
3. Roll back to the previous revision.
4. Confirm the health check is green.
5. Post an update in the incident channel.

## Escalation
If the steps do not resolve it, page the on-call engineer.
