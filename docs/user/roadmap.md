# MunkyTrader v2 — Build Roadmap

| | |
|---|---|
| **Status** | Draft |
| **Owner** | Simon Kraushaar |
| **Last updated** | 2026-07-19 |
| **Related** | [PRD.md](PRD.md) · [architecture.md](architecture.md) · [security-design.md](security-design.md) |

> This doc defines the **build sequence** — the order MVP capability gets assembled in, and why. It's the durable record of the plan; execution tracking (task-level progress) belongs in GitHub Issues/Milestones, one per phase below, not duplicated here. If a phase's scope changes, update this doc — don't let the GitHub issues become the only source of truth for *why* the order is what it is.

## Approach: walking skeleton

Rather than building any one layer (backend, frontend, infra) deep before connecting it to the others, we get the thinnest possible slice working end-to-end first — a request that goes browser → backend → response, deployed via real infra and a real pipeline — then thicken each layer incrementally. This surfaces integration problems (auth, networking, deployment) early, when they're cheap to fix, rather than after months of building each layer in isolation.

Each phase below has **entry criteria** (what must be true to start) and **exit criteria** (what must be true to call it done and move on). A phase isn't "done" on a timeline — it's done when its exit criteria are met.

## Table of Contents

1. [Phase 0 — Walking Skeleton](#phase-0--walking-skeleton)
2. [Phase 1 — Terraform Base](#phase-1--terraform-base)
3. [Phase 2 — CI/CD Pipeline](#phase-2--cicd-pipeline)
4. [Phase 3 — Entra B2C Login](#phase-3--entra-b2c-login)
5. [Phase 4 — Webhook Ingestion (real)](#phase-4--webhook-ingestion-real)
6. [Phase 5 — Execution Engine (sandboxed, no quotas yet)](#phase-5--execution-engine-sandboxed-no-quotas-yet)
7. [Phase 6 — Broker Adapter Service (IG.com)](#phase-6--broker-adapter-service-igcom)
8. [Phase 7 — Multi-Tenant Hardening](#phase-7--multi-tenant-hardening)
9. [Phase 8 — Front-End Console (Matrix + IDE)](#phase-8--front-end-console-matrix--ide)
10. [Phase 9 — Trusted-Tester Rollout](#phase-9--trusted-tester-rollout)
11. [Tracking This in GitHub](#tracking-this-in-github)
12. [Open Questions](#open-questions)

---

## Phase 0 — Walking Skeleton

**Goal**: prove the backend and frontend are functional with one another, with nothing else in the way.

- **Entry criteria**: none — this is the starting point.
- **Scope**: a minimal C#/.NET API with a single health-check-style endpoint; a minimal React/TS frontend that calls it and renders the response. Runs locally only (no Azure, no CI/CD, no auth) — Docker Compose is fine for local orchestration if useful, but not required yet.
- **Exit criteria**: frontend and backend run locally and demonstrably talk to each other (a button click or page load triggers a real network call with a real response rendered on screen).
- **Explicitly not in this phase**: any of the four services from [architecture.md § Service Boundaries](architecture.md#service-boundaries) — this is a throwaway-shaped skeleton to prove the wiring, not the first real service.

## Phase 1 — Terraform Base

**Goal**: the smallest real Azure footprint, provisioned as code.

- **Entry criteria**: Phase 0 complete.
- **Scope**: Terraform module(s) provisioning a resource group and a single Azure Container App running the Phase 0 skeleton. No CosmosDB, Key Vault, or B2C yet — just enough infra to deploy *something* and confirm the Terraform → Azure path works.
- **Exit criteria**: `terraform apply` stands up the skeleton in Azure from a clean state; `terraform destroy` tears it down cleanly. Matches the Terraform/Azure Container Apps decisions in [PRD § Infrastructure & Deployment](PRD.md#infrastructure--deployment).

## Phase 2 — CI/CD Pipeline

**Goal**: pushing to `main` deploys automatically, with tests as a gate.

- **Entry criteria**: Phase 1 complete.
- **Scope**: GitHub Actions workflow — build, run whatever tests exist (even minimal ones), `terraform plan`/`apply` against the Phase 1 infra, deploy the built container.
- **Exit criteria**: a trivial code change pushed to `main` results in an automatic deploy visible in Azure, with no manual steps. This becomes the pipeline every later phase rides on — worth getting genuinely solid here rather than patching it repeatedly later.

## Phase 3 — Entra B2C Login

**Goal**: real authentication, end-to-end, replacing no-auth access.

- **Entry criteria**: Phase 2 complete (so auth ships through the same pipeline as everything else, not a one-off manual deploy).
- **Scope**: Azure AD B2C / Entra External ID tenant configured per [security-design.md § Authentication & Session Security](security-design.md#authentication--session-security), 2FA enforced, login flow wired into both frontend and backend (protected endpoint).
- **Exit criteria**: a user can sign up, enroll in 2FA, log in, and reach a protected page/endpoint that rejects unauthenticated requests. This is a hard gate before Phase 4 — no real webhook/execution work should carry real credentials without auth already in place.

## Phase 4 — Webhook Ingestion (real)

**Goal**: the first real service from the architecture doc, replacing the Phase 0 skeleton's single endpoint.

- **Entry criteria**: Phase 3 complete.
- **Scope**: stand up the Webhook Ingestion service per [architecture.md § Service Boundaries](architecture.md#service-boundaries) — per-tenant webhook URLs/tokens, validation, and a stub downstream call (doesn't need to reach a real Execution Engine yet, just prove ingestion + auth + per-tenant routing).
- **Exit criteria**: a TradingView-shaped webhook payload sent to a tenant-specific URL is authenticated, validated, and logged — with a clear per-tenant boundary enforced.

## Phase 5 — Execution Engine (sandboxed, no quotas yet)

**Goal**: scripts actually run, inside the real sandbox, for the first time.

- **Entry criteria**: Phase 4 complete.
- **Scope**: V8 isolates via ClearScript per [security-design.md § Script Sandboxing Architecture](security-design.md#script-sandboxing-architecture), with a minimal bridge API (start [scripting-api-spec.md](scripting-api-spec.md) here — this phase is where that doc stops being boilerplate). No broker calls yet, no quotas yet — a script can run and call a stubbed/logged bridge function.
- **Exit criteria**: a webhook from Phase 4 triggers a script execution inside an isolate, and a sandbox-escape smoke test (e.g. a script that tries to read the filesystem) fails as expected.

## Phase 6 — Broker Adapter Service (IG.com)

**Goal**: close the loop — a script can place a real trade via a user's own broker account.

- **Entry criteria**: Phase 5 complete.
- **Scope**: Broker Adapter Service per [architecture.md § Broker Adapter Pattern](architecture.md#broker-adapter-pattern), Key Vault-backed credential storage per [security-design.md § Secrets Management](security-design.md#secrets-management), and the bridge API's trading functions wired to actually call IG.com rather than being stubbed.
- **Exit criteria**: an end-to-end trade placed via a real (demo/sandbox IG.com) account, triggered by a real webhook, executed inside the sandbox, with an ExecutionLog/TradeHistory record written. This is the first point the full [architecture.md § Request Flows](architecture.md#request-flows) primary flow is real.

## Phase 7 — Multi-Tenant Hardening

**Goal**: safe to onboard more than one real user.

- **Entry criteria**: Phase 6 complete, working for a single tenant (likely you).
- **Scope**: per-tenant CosmosDB databases (not a shared dev DB), execution quotas per [execution-quotas.md](execution-quotas.md) (this is where that doc stops being boilerplate too), the kill switch from [security-design.md § Incident Response](security-design.md#incident-response).
- **Exit criteria**: a second tenant can be onboarded without touching the first tenant's data or execution budget; the kill switch demonstrably halts execution for a tenant (and globally) on demand.

## Phase 8 — Front-End Console (Matrix + IDE)

**Goal**: the actual product surface, not just API calls.

- **Entry criteria**: Phase 7 complete.
- **Scope**: the Matrix button grid, script editor/IDE with debugging per [PRD § Front End](PRD.md#front-end) and the legacy feature parity noted in [Legacy Feature Inventory](PRD.md#legacy-feature-inventory) items 4 and 9.
- **Exit criteria**: a user can write/edit a script, bind it to a Matrix button, and trigger it manually from the UI — not just via webhook.

## Phase 9 — Trusted-Tester Rollout

**Goal**: real usage by the small trusted circle defined in [PRD § Goals & Success Metrics](PRD.md#goals--success-metrics).

- **Entry criteria**: Phase 8 complete.
- **Scope**: onboarding flow, monitoring/alerting live per [security-design.md § Audit Logging & Monitoring](security-design.md#audit-logging--monitoring), enough documentation for a tester to self-serve without you walking them through it manually.
- **Exit criteria**: at least one trusted tester, not you, has connected a real broker account and run a script unassisted.

---

## Tracking This in GitHub

Each phase above should map to one **GitHub Milestone**. Concrete tasks within a phase become **Issues** assigned to that milestone, closed as work completes. Keep issue titles action-oriented and scoped to something closeable in a sitting or two — if an issue is really "build the whole Execution Engine," it should be split.

This doc doesn't get regenerated from GitHub issues, and GitHub issues shouldn't try to duplicate the entry/exit criteria prose above — link back to the relevant phase section here instead of restating it.

## Open Questions

- Whether Phase 0's skeleton code gets thrown away or evolves into Phase 4's real Webhook Ingestion service — currently assumed throwaway, worth confirming once Phase 0 is underway and the shape of the real service is clearer.
- Whether any phase needs splitting further once work starts (e.g. Phase 6 bundles adapter service + Key Vault wiring + bridge API completion, which may be too much for one milestone).
