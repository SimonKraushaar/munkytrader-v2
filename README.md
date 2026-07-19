# MunkyTrader v2

A re-write of MunkyTrader, an automated scripting trading and scalping platform. The original build was a single-user prototype (TradingView webhooks → NodeJS script execution → IG.com trading API); v2 productizes it as a multi-tenant, sandboxed, subscription SaaS.

**Status**: design phase — no application code yet. This repo currently holds the planning/design documents that will drive implementation.

## Documentation

| Doc | What it covers |
|---|---|
| [docs/user/PRD.md](docs/user/PRD.md) | Product requirements: goals, personas, scope/phasing, non-functional requirements, regulatory posture, monetization, risks |
| [docs/user/security-design.md](docs/user/security-design.md) | Threat model, script sandboxing (V8 isolates), auth, secrets management, multi-tenant isolation, incident response |
| [docs/user/architecture.md](docs/user/architecture.md) | System architecture: service boundaries, data model, request flows, broker adapter pattern, deployment topology |
| [docs/user/scripting-api-spec.md](docs/user/scripting-api-spec.md) | Bridge API exposed to user scripts inside the sandbox — built incrementally alongside implementation |
| [docs/user/execution-quotas.md](docs/user/execution-quotas.md) | Per-tenant execution quotas — reconciles rate limiting, platform stability, and subscription tier boundaries into one mechanism |
| [docs/user/braindump.md](docs/user/braindump.md) | Original unstructured project notes, kept for reference |

Start with the PRD, then security-design.md and architecture.md — both build directly on decisions made there.

## Key decisions so far

- **Backend**: C# / .NET Core for MVP, split into independent services (API/BFF, Webhook Ingestion, Execution Engine, Broker Adapter Service)
- **Scripting sandbox**: TypeScript scripts run in V8 isolates via ClearScript; no filesystem/network/process access, no npm imports at MVP
- **Frontend**: React / TypeScript, responsive web (native mobile deferred)
- **Data**: CosmosDB, one database per tenant
- **Identity**: Azure AD B2C / Entra External ID, 2FA required from MVP
- **Hosting**: Azure Container Apps, Terraform-provisioned, Docker locally
- **Broker (MVP)**: IG.com via an adapter pattern designed to support additional brokers later

## Scope for MVP

In: multi-tenancy + sandboxing, TradingView webhook trigger, scripting engine/IDE, single broker adapter (IG.com), responsive web front end.

Deferred to later phases: native mobile app, additional broker/data-provider adapters, script scheduler, trading journal, strategy marketplace.

See [PRD.md § Scope & Phasing](docs/user/PRD.md#scope--phasing) for the full breakdown and rationale.
