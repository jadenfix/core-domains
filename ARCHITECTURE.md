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

## 4) Domain modules, control planes, and routing

Routing is explicit by control plane to keep nuance local while preserving cross-domain consistency.

### 4.1 Control planes

- `control-plane/core` handles mutable business entities and normal CRUD:
  - candidates, jobs, interviews, contracts, payments, dashboards.
- `control-plane/policy` validates policy and compliance before write commit:
  - compliance, matching fairness, annotation access rules, audit triggers.
- `control-plane/quality` handles labeling and adjudication operations:
  - annotations/evals, judge escalation, calibration, disagreement handling.
- `control-plane/ops` handles incident response and manual interventions:
  - queue replays, dead-letter drains, account actions, emergency stops.

### 4.2 Module routing policy

- `core-api` receives the request and maps by resource + action to a module + control plane.
- Module owns lifecycle and state transitions for its resource family.
- Control plane owns pre-check policy and post-commit controls.
- Cross-cutting services consume events only through stable domain contracts.

### 4.3 Routing matrix

| Domain | `core` | `policy` | `quality` | `ops` |
|---|---|---|---|---|
| candidates | Profile lifecycle, identity links | Consent checks, legal exclusions | Labeling quality signals, reviewer tags | Split/merge assistance, remediation |
| jobs | Posting lifecycle, requirements DSL, states | Policy-based gating | Skill taxonomy annotation, rubric feedback | Publishing incidents, SLA alerts |
| matching | Match creation, states, score snapshots | Fairness constraints, forbidden-group filters | Judge overrides, adjudication feedback | Match replay, rollback windows |
| interviews | Workflow execution and outcome state | Compliance hold and mandatory witness constraints | Rubric scoring consistency, evidence-quality tags | Requeueing and escalation for missing evidence |
| contracts | Templates, signature state | Legal/compliance policy gates | Clarity review labels, clause quality metrics | Disputes and rollback audits |
| payments | Billing lifecycle, invoices, entitlements | Risk and fraud policy, KYC checks | Fraud-model and anomaly review labels | Chargeback workflows and incident lockouts |
| compliance | Policy authoring and rule execution | Policy evaluation engine and enforcement | Evidence tagging, exception rationale | Policy hotfixes and audit replay |
| annotations/evals | Label task lifecycle and adjudication state | Access policy and PII redaction checks | Core labeling engines and inter-rater agreement | Queue health and backfill/remediation runs |
| dashboards | Metric and workspace state | Access policy and tenant scope enforcement | Quality signal surfaces for labeling programs | Incident controls and manual freeze states |

### 4.4 Cross-domain dependency routing

- `matching` consumes candidate/job events and writes `match_completed` and `match_rationale` events.
- `interviews` emits `interview_evidence_created` and `interview_outcome_recorded` for matching, contracts, and dashboards.
- `contracts` emits `contract_signed` and entitlement events consumed by payments and dashboards.
- `annotations/evals` emits quality tags to matching, jobs, and interviews.
- `compliance` subscribes to all domains and emits `policy_denied` / `policy_hold` events.
- `ops` has bounded override pathways with `admin_override` events mirrored into immutable audit streams.

## 5) Proposed service decomposition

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

## 6) Data architecture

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

## 7) UX posture (us-friendly first)

- one-screen workflows for recruiters and labelers
- instant next-item prefetch for annotation tasks
- mobile-first labeling screens with one action + optional rationale
- recruiter workflows with guided job steps and copy-safe validation
- transparent quality loop: users can see if they are on pace and where errors happen

## 8) First integrations to ecosystem

- shared authentication from ecosystem auth server
- optional OTLP ingestion of agent workflow traces as annotation context
- webhook adapters to ecosystem jobs if needed
- shared dashboard components from the broader ecosystem frontend stack
