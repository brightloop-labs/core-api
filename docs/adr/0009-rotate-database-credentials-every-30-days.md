# ADR-0009: Rotate database credentials every 30 days

- Status: Proposed
- Date: 2026-12-02
- Repository: core-api

## Context
Static credentials were shared across environments for too long.

## Decision
Credentials are issued by the secrets manager and rotated automatically.

## Consequences
- Smaller blast radius for a leak
- Connection pools must reconnect on rotation
