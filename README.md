# Core Domains — Talent System

This repo designs and documents the ecosystem-grade talent platform:
candidates, jobs, interviews, matching, contracts, payments, compliance, ops
tooling, annotations/evals, and client dashboards.

The system is contract-first and is built so data work can be done by people and
machines with the same reliability bar.

## Positioning

Current talent stacks are brittle SaaS point solutions. This platform is:

- deterministic on the API and data contracts
- automation-first on matching, routing, and compliance checks
- human-optimized for labeling/evaluation workflows
- reusable as a service product, not just an internal dashboard

The result is a better version of:

- job board operations
- recruiting automation
- internal quality review
- eval/annotation workforce for model data pipelines

## What this repo contains

- [ARCHITECTURE.md](/Users/jadenfix/core-domains/ARCHITECTURE.md) — full domain
  architecture and component boundaries
- [ROADMAP.md](/Users/jadenfix/core-domains/ROADMAP.md) — execution plan to v1
- [API.md](/Users/jadenfix/core-domains/API.md) — service and MCP contract
- [BUSINESS_PLAN.md](/Users/jadenfix/core-domains/BUSINESS_PLAN.md) — how this is
  profitable and operationally efficient
- [ops/README.md](/Users/jadenfix/core-domains/ops/README.md) — operations tooling
- [api/openapi.yaml](/Users/jadenfix/core-domains/api/openapi.yaml) — authoritative API skeleton

## Why this starts as a separate repo

Talent is a product system with a different governance, revenue model, and
product UX from `data-engine`. It still reuses shared ecosystem primitives:

- authentication and OAuth scope from `ecosystem`
- client token shape and MCP conventions from `human-data`/`data-engine`
- shared OTLP / trace endpoints for label evidence
- contract checks and client generators from the same pipeline style
