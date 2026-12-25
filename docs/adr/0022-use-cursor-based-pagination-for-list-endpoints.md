# ADR-0022: Use cursor-based pagination for list endpoints

- Status: Proposed
- Date: 2026-12-25
- Repository: core-api

## Context
Offset pagination degrades on large tables and skips rows during concurrent writes.

## Decision
List endpoints return an opaque cursor and a page size capped at 200.

## Consequences
- Stable results under writes
- Clients can no longer jump to an arbitrary page
