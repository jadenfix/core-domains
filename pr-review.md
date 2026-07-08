# PR Review Guide

Review process for core domain changes:

## Critical
- Tenant or payment safety regressions.
- Data labeling integrity mistakes (incorrect assignment/attribution).
- Missing authorization checks on cross-tenant endpoints.
- Any non-deterministic matching/selection flow without explicit constraints.

## High
- Incomplete domain boundary controls.
- Unclear ownership of state transitions.
- Missing retry/idempotency strategy for side-effectful operations.
- Absence of durable status model for long-running workflows.

## Medium
- Missing pagination consistency and canonical sorting.
- API docs not aligned with schema changes.
- Poor key/index assumptions for candidate/job matching performance.

## Low
- Naming/style and doc wording improvements.
- Minor structural cleanup.

## Reviewer checklist
- Are APIs deterministic and easy to consume by clients?
- Are contracts explicit enough for SDK generation?
- Are auth and audit requirements preserved for all mutating operations?
- Is there a clear retry, dead-letter, and reprocessing story for long operations?
- Is the data-labeling path explicit (who labels, what gets labeled, traceability)?
