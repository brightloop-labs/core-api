# Runbook: Draining a worker before maintenance

_Last reviewed: 2026-12-02_

## When to use this
Use this runbook when the situation in the title applies to a service owned by this repository.

## Steps
1. Stop new job intake with the pause flag.
2. Wait for in-flight jobs to finish, up to 15 minutes.
3. Scale the deployment to zero.
4. Resume after maintenance and watch the queue depth.

## Escalation
If the steps do not resolve it, page the on-call engineer.
