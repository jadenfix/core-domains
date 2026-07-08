# Agents Guide

## Scope
- This repository owns core talent domain services: candidates, jobs, interviews, matching, contracts, payments, compliance, ops tooling, and annotations/evals.
- Agents should prioritize operational simplicity, deterministic workflows, and SDK-friendly APIs.

## Ground rules
- Prefer explicit data models over implicit behavior.
- Prefer stable resource names and idempotent state transitions.
- Design for automation-first operations and high observability.
- Keep domain boundaries clear and interfaces narrow.

## Working style
- Keep edits minimal and reviewable.
- Avoid broad refactors unless they unblock a core dependency.
- Do not modify unrelated files.
- Run no heavy validation unless explicitly requested.

## Repository map
- `README.md`: product framing and quick start.
- `ARCHITECTURE.md`: domain architecture and lifecycle model.
- `api/openapi.yaml` (when added): SDK contract source.

## Commit expectations
- Keep each commit focused on a single design objective.
- Include rationale for any cross-domain coupling choices.
- Preserve compatibility with ecosystem authentication assumptions.
