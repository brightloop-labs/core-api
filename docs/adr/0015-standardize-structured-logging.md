# ADR-0015: Standardize structured logging

- Status: Proposed
- Date: 2026-12-11
- Repository: core-api

## Context
Free-text logs made incident searches slow and inconsistent.

## Decision
All services emit JSON logs with request id, tenant and latency fields.

## Consequences
- Faster searches during incidents
- Existing dashboards need updating
