# Core Domains Architecture

## 1) Core principle

The platform is built around these three truths:

1. Humans are best for judgment and hard labeling.
2. Deterministic logic should be moved to machines.
3. Every domain must be observable, replayable, and contracted.

Talent operations become a set of reusable services with shared control surfaces:

- Candidates is the identity and truth graph.
- Jobs is the offer and demand surface.
- Matching is the score and ranking engine.
- Interviews are staged evidence-generating workflows.
- Contracts and payments are state machines with legal/audit controls.
- Compliance is policy-as-code and workflow gatekeeping.
- Annotations/evals are the quality accelerator for both recruiting and model-data.
- Ops tooling is the reliability layer keeping humans and automation productive.
- Dashboards are the feedback interface for customers and internal operators.

## 2) Domain modules and service boundaries

| Domain | Responsibility | Primary invariants |
|---|---|---|
| candidates | ingest, profile store, identity links, sourcing signals | one canonical candidate per tenant namespace |
| jobs | job lifecycle, requirements DSL, policy gating | no duplicate active postings for same tenant/team/title key |
| interviews | scheduling, interview artifacts, scorecards, outcomes | every completed interview has artifacts + outcome evidence |
| matching | candidate-job matching, fairness constraints, rerankers | every match is explainable with top-k features |
| contracts | agreement templates, versions, e-signature state, SLA terms | contracts cannot transition without required signatures |
| payments | plans, invoices, usage-led charges, payouts, taxes | payment state is immutable with reversible correction events |
| compliance | approvals, consent, GDPR, SOC2 audit feeds, KYC/AML hooks | compliance failures are never silent |
| annotations_evals | label tasks, rubric tasks, adjudication, quality gates | every annotation has provenance and agreement metrics |
| dashboards | customer telemetry, recruiter workspace, executive reporting | dashboard state reflects same canonical metrics as backend |
| operations | runbooks, incident tracking, SLO alerts, quotas, queue health | all actions are auditable and reversible |

## 3) Shared architecture primitives

- shared auth via ecosystem OAuth and bearer token model
- single project-scoped resource naming
- OpenAPI + MCP contract first
- event queue for async processing
- immutable audit log for every state transition
- deterministic IDs and idempotent write APIs

## 4) Proposed service decomposition

### 4.1 Edge API

- `core-api` exposes all public resources.
- API validates, routes, and emits events.
- MCP uses the same operation model as API.

### 4.2 Label/quality sub-system

- `annotation-orchestrator` owns task assignment and adjudication queues.
- `annotation-judge` computes gold overlap and calibration signals.
- `quality-service` calculates IAA, reviewer drift, reviewer fatigue flags.

### 4.3 Matching sub-system

- `matching-worker` executes deterministic rules.
- `learning-ranker` executes offline and online rerank models.
- `fairness-service` enforces protected-class constraints and fairness budgets.

### 4.4 Contract and payment sub-system

- `contract-service` owns legal state and signature lifecycle.
- `billing-service` handles usage, invoices, entitlement checks.
- `payments-service` handles payout rails and reconciliation.

### 4.5 Compliance and ops sub-system

- `compliance-engine` evaluates all sensitive actions before commit.
- `ops-service` owns manual overrides, queue health, and incident state.

## 5) Data architecture

### 5.1 Operational DB

- Postgres for core relational state:
  - tenant, job, candidate, contract, interview, payment.
- Redis for hot queues and low-latency locks.
- Postgres extensions for JSON and audit.

### 5.2 Analytical and evidence layer

- object storage for large artifacts:
  - resumes, interview recordings, transcript chunks, rubric attachments
- columnar store for metrics:
  - matching lift, pipeline conversion, annotation ROI
- vector index for profile/job semantic retrieval (optional).

### 5.3 Event bus

- event schema per domain.
- all high-value actions are events:
  - candidate_created, job_published, match_completed, contract_signed,
    payment_captured, annotation_done.

## 6) UX posture (us-friendly first)

- one-screen workflows for recruiters and labelers
- instant next-item prefetch for annotation tasks
- mobile-first labeling screens with one action + optional rationale
- recruiter workflows with guided job steps and copy-safe validation
- transparent quality loop: users can see if they are on pace and where errors happen

## 7) First integrations to ecosystem

- shared authentication from ecosystem auth server
- optional OTLP ingestion of agent workflow traces as annotation context
- webhook adapters to ecosystem jobs if needed
- shared dashboard components from the broader ecosystem frontend stack
