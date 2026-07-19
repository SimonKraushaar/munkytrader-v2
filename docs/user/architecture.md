# MunkyTrader v2 — Technical / System Architecture

| | |
|---|---|
| **Status** | Draft |
| **Owner** | Simon Kraushaar |
| **Last updated** | 2026-07-19 |
| **Related** | [PRD-reviewed.md](PRD-reviewed.md) · [security-design.md](security-design.md) · [scripting-api-spec.md](scripting-api-spec.md) · [execution-quotas.md](execution-quotas.md) |

> Translates the PRD's "what" into "how": service boundaries, data model, request flows, and deployment topology for the MVP defined in [Scope & Phasing](PRD-reviewed.md#scope--phasing). Security-specific design (sandboxing, auth, secrets) lives in [security-design.md](security-design.md) and is referenced, not repeated, here.

## Table of Contents

1. [Purpose & Scope](#purpose--scope)
2. [System Context](#system-context)
3. [Service Boundaries](#service-boundaries)
4. [Core Data Model](#core-data-model)
5. [Request Flows](#request-flows)
6. [Broker Adapter Pattern](#broker-adapter-pattern)
7. [Deployment Topology](#deployment-topology)
8. [Technology Choices Summary](#technology-choices-summary)
9. [Open Questions](#open-questions)

---

## Purpose & Scope

This document defines the technical architecture for MunkyTrader v2's MVP: a multi-tenant, sandboxed script-execution platform that places live trades via a user's own broker account, triggered by TradingView webhooks. Scope matches [PRD Scope & Phasing](PRD-reviewed.md#scope--phasing) — multi-tenancy + sandboxing, single broker adapter (IG.com), web front end, C#/.NET backend. Native mobile, additional brokers/data providers, scheduler, and journal are out of scope here, deferred to Phase 2+.

Security-critical design (sandboxing mechanism, auth, secrets, tenant data isolation) is owned by [security-design.md](security-design.md) and referenced rather than restated. This doc focuses on the broader system shape: how requests flow end-to-end, what services exist, and how they're deployed.

## System Context

**Actors**: the script author (primary persona, see [PRD Personas](PRD-reviewed.md#target-users--personas)), TradingView (webhook source), the user's broker (IG.com for MVP), and Azure AD B2C (identity provider).

**External systems**:
- **TradingView** — sends webhook events that trigger script execution. Outside MunkyTrader's control; the platform must validate/authenticate inbound webhooks per-tenant.
- **IG.com** — the single broker adapter for MVP ([Broker Providers](PRD-reviewed.md#broker-providers)); MunkyTrader calls its trading API server-side, never exposing credentials to scripts (per [security-design.md § Secrets Management](security-design.md#secrets-management)).
- **Azure AD B2C / Entra External ID** — identity and session management (per [security-design.md § Authentication](security-design.md#authentication--session-security)).
- **Azure Key Vault** — broker credential storage.
- **CosmosDB** — per-tenant databases for scripts, settings, trade history.

## Service Boundaries

**Separate deployable services from day one, not a monolith.** Chosen over a modular monolith specifically to isolate the execution engine — the most security-sensitive component per [security-design.md](security-design.md#script-sandboxing-architecture) — as its own deployable/scalable unit rather than co-locating it with general API code. This trades MVP build speed for a cleaner security and scaling boundary from the start.

**Proposed services for MVP:**

| Service | Responsibility |
|---|---|
| **API / BFF** | Auth (delegates to Azure AD B2C), tenant management, script CRUD, Matrix config, front-end-facing REST/GraphQL surface. |
| **Webhook Ingestion** | Receives and validates TradingView webhooks per-tenant, translates them into execution requests, hands off to the Execution Engine. |
| **Execution Engine** | Hosts the V8/ClearScript isolates (per [security-design.md](security-design.md#script-sandboxing-architecture)), enforces per-tenant quotas (per [execution-quotas.md](execution-quotas.md)), exposes the bridge API defined in [scripting-api-spec.md](scripting-api-spec.md). Scales independently as its own Azure Container App, since it's both the security boundary and the quota-enforcement point.
| **Broker Adapter Service** | Wraps the IG.com integration behind the adapter pattern ([Broker Providers](PRD-reviewed.md#broker-providers)); the only component that ever holds/uses a live broker credential (pulled from Key Vault per request, never persisted in-process longer than needed). |

**Inter-service boundary note**: Webhook Ingestion → Execution Engine → Broker Adapter Service is the critical path for [Goals & Success Metrics](PRD-reviewed.md#goals--success-metrics)'s sub-second latency target — worth keeping this path as lean as possible (no synchronous calls back to the API/BFF service) as the service boundaries get implemented.

## Core Data Model

Per [security-design.md § Multi-Tenant Isolation](security-design.md#multi-tenant-isolation), each tenant gets its own CosmosDB database — the entities below live within that per-tenant database, not in a shared collection.

**Proposed entities (MVP):**

| Entity | Notes |
|---|---|
| **Tenant** | Maps to an Azure AD B2C identity; holds subscription tier (ties into [execution-quotas.md](execution-quotas.md)), account status. |
| **Script** | User-authored TS source, metadata (name, created/modified), current enabled/disabled state. |
| **ExecutionLog** | One record per script execution: trigger source, timestamp, outcome, duration — feeds both the debugging console ([Legacy Feature Inventory](PRD-reviewed.md#legacy-feature-inventory) item 4/11) and the audit logging requirement in [security-design.md](security-design.md#audit-logging--monitoring). |
| **MatrixConfig** | Button grid layout, per-button script binding and params, visual state rules ([PRD Front End](PRD-reviewed.md#front-end)). |
| **BrokerCredentialRef** | A *reference* to the Key Vault secret (e.g. secret name/URI), never the credential itself — the actual key lives only in Key Vault per [security-design.md § Secrets Management](security-design.md#secrets-management). |
| **TradeHistory** | Record of trades placed via the Broker Adapter Service — minimal for MVP since the full trading journal (legacy item 14) is deferred to Phase 2+, but *some* record is needed for the audit trail regardless. |

**[OPEN QUESTION]**: exact schema/fields per entity — deferred until the Scripting API/Bridge Spec ([scripting-api-spec.md](scripting-api-spec.md)) has enough shape to know what an ExecutionLog actually needs to capture.

## Request Flows

**1. TradingView webhook → trade execution (primary flow, sub-second latency target):**

1. TradingView sends a webhook to Webhook Ingestion, scoped to a tenant (via a per-tenant webhook URL/token).
2. Webhook Ingestion validates the request and hands off an execution request to the Execution Engine — no synchronous round-trip to the API/BFF service, per the [Service Boundaries](#service-boundaries) latency note.
3. Execution Engine checks the tenant's quota ([execution-quotas.md](execution-quotas.md)); if within budget, dispatches the script into a V8 isolate.
4. The script calls bridge API functions (e.g. "place order") defined in [scripting-api-spec.md](scripting-api-spec.md); these calls are proxied by the host process to the Broker Adapter Service — the isolate itself never talks to the broker or holds a credential.
5. Broker Adapter Service pulls the credential from Key Vault, calls IG.com, returns the result up the chain.
6. Execution Engine writes an ExecutionLog entry (and TradeHistory entry if a trade was placed) to the tenant's CosmosDB database.

**2. Matrix button click (user-initiated, from the front end):**

1. User clicks a Matrix button in the console; API/BFF receives the request (authenticated via Azure AD B2C session).
2. API/BFF resolves the button's bound script/params from MatrixConfig, hands off to the Execution Engine — same execution path as step 3 onward above.

**3. Kill switch (per [security-design.md § Incident Response](security-design.md#incident-response)):**

Reaches the Execution Engine and Broker Adapter Service directly via a separate admin control path, not through the API/BFF's normal request path — consistent with the security-design.md note that the kill switch shouldn't depend on infrastructure that might itself be compromised or degraded during an incident. **[OPEN QUESTION]** on the exact transport (e.g. a dedicated admin endpoint vs. an out-of-band signal).

## Broker Adapter Pattern

Per [Broker Providers](PRD-reviewed.md#broker-providers), the adapter pattern is designed against IG.com for MVP but must generalize to a second broker in Phase 2 without an interface rewrite — flagged as a real risk in the [PRD Risks](PRD-reviewed.md#risks) section: *"would this interface survive a broker with a meaningfully different API shape?"*

**Interface scope: broader than order-management alone — includes streaming/subscriptions for live price data.** Chosen over a narrower order-centric interface (place/modify/cancel order, positions, balance) specifically to anticipate brokers that push market data over websockets rather than REST polling, accepting more upfront interface design now to avoid a breaking interface change when the second broker is added.

**Proposed interface shape (subject to revision once IG.com's actual API is mapped in detail):**
- `PlaceOrder` / `ModifyOrder` / `CancelOrder`
- `GetPositions` / `GetAccountBalance`
- `SubscribeToPriceStream(instrument)` — for brokers/feeds that push live prices, with a fallback polling implementation for adapters that don't support streaming natively
- Credential lifecycle hooks (connect/validate/disconnect) that the API/BFF service uses when a user links their broker account

**[OPEN QUESTION]**: whether the streaming interface should be validated against a second data source even before a second *broker* is built, since [Data Providers](PRD-reviewed.md#data-providers) already anticipates FIX/Kafka as a separate future integration — worth checking the adapter interface doesn't implicitly assume "broker = data source", since those may be decoupled.

## Deployment Topology

Per [PRD Infrastructure & Deployment](PRD-reviewed.md#infrastructure--deployment): Docker locally, Azure Container Apps for UAT/production, Terraform-provisioned, deployed via GitHub (with a view to Azure DevOps later).

Given the [Service Boundaries](#service-boundaries) decision, each of the four services (API/BFF, Webhook Ingestion, Execution Engine, Broker Adapter Service) is its own Container App, independently deployable and scalable — the Execution Engine in particular should have its own scaling policy tied to per-tenant execution volume, since it's both the latency-critical path and the quota-enforcement point.

**Supporting Azure services**: Azure AD B2C (identity), Key Vault (secrets), CosmosDB (per-tenant databases), Application Insights / Azure Monitor (observability, per [security-design.md § Audit Logging](security-design.md#audit-logging--monitoring)).

**[OPEN QUESTION]**: exact Terraform module boundaries (one module per service vs. one per environment) — deferred until the services above have concrete Dockerfiles to provision against.

## Technology Choices Summary

Consolidated view of decisions already made across the PRD and security doc, for quick reference:

| Layer | Choice | Source |
|---|---|---|
| Backend language | C# / .NET Core | [PRD Scope & Phasing](PRD-reviewed.md#scope--phasing) |
| Scripting runtime | V8 isolates via ClearScript | [security-design.md](security-design.md#script-sandboxing-architecture) |
| Frontend | React / TypeScript, responsive web | [PRD Tech Stack](PRD-reviewed.md#tech-stack) |
| Database | CosmosDB, per-tenant databases | [security-design.md](security-design.md#multi-tenant-isolation) |
| Identity | Azure AD B2C / Entra External ID | [security-design.md](security-design.md#authentication--session-security) |
| Secrets | Azure Key Vault | [security-design.md](security-design.md#secrets-management) |
| Hosting | Azure Container Apps (prod/UAT), Docker (local) | [PRD Infrastructure & Deployment](PRD-reviewed.md#infrastructure--deployment) |
| IaC | Terraform | [PRD Infrastructure & Deployment](PRD-reviewed.md#infrastructure--deployment) |
| Observability | Application Insights / Azure Monitor | [PRD NFRs](PRD-reviewed.md#non-functional-requirements) |
| Broker (MVP) | IG.com, via adapter pattern | [PRD Broker Providers](PRD-reviewed.md#broker-providers) |

## Open Questions

- **ExecutionLog / TradeHistory schema** — deferred until the bridge API in [scripting-api-spec.md](scripting-api-spec.md) has enough shape to know what needs capturing. See [Core Data Model](#core-data-model).
- **Kill switch transport** — dedicated admin endpoint vs. out-of-band signal, bypassing the normal API/BFF path. See [Request Flows](#request-flows).
- **Broker-vs-data-source decoupling** — whether the adapter interface should assume broker and data feed are the same integration, given FIX/Kafka is a separate future data provider. See [Broker Adapter Pattern](#broker-adapter-pattern).
- **Terraform module boundaries** — deferred until services have concrete Dockerfiles. See [Deployment Topology](#deployment-topology).
- **Inter-service communication protocol** — not yet decided (REST, gRPC, or a message queue between Webhook Ingestion → Execution Engine → Broker Adapter Service) — matters for the sub-second latency target on the critical path noted in [Service Boundaries](#service-boundaries).
