# MunkyTrader v2 — Security & Sandboxing Design

| | |
|---|---|
| **Status** | Draft |
| **Owner** | Simon Kraushaar |
| **Last updated** | 2026-07-19 |
| **Related** | [PRD-reviewed.md](PRD-reviewed.md) |

> Referenced as a forthcoming document in the PRD's [Security](PRD-reviewed.md#security) and [Sandboxing](PRD-reviewed.md#sandboxing) sections, and called out as the top item in [Risks](PRD-reviewed.md#risks) — sandbox escape is the highest-impact failure mode in this product, since scripts run with access to trading APIs and real funds. This doc exists to resolve that risk in writing before any tester (trusted or otherwise) connects a real broker account.

## Table of Contents

1. [Purpose & Scope](#purpose--scope)
2. [Threat Model](#threat-model)
3. [Script Sandboxing Architecture](#script-sandboxing-architecture)
4. [Authentication & Session Security](#authentication--session-security)
5. [Multi-Tenant Isolation](#multi-tenant-isolation)
6. [Secrets Management](#secrets-management)
7. [Data Protection](#data-protection)
8. [Audit Logging & Monitoring](#audit-logging--monitoring)
9. [Incident Response](#incident-response)
10. [Compliance Touchpoints](#compliance-touchpoints)
11. [Open Questions](#open-questions)

---

## Purpose & Scope

This document defines how MunkyTrader v2 protects users' funds, credentials, and data given the platform's core function: executing user-authored scripts that place live trades via a user's own broker account.

**In scope**: script execution sandboxing, authentication/session security, per-tenant isolation, secrets handling for broker API keys, data protection, audit logging, and incident response — for the MVP architecture defined in [Scope & Phasing](PRD-reviewed.md#scope--phasing) (C#/.NET backend, single broker adapter, no per-tenant container isolation, trusted-tester rollout).

**Out of scope for this pass**: security design for features deferred past MVP (scheduler, journal, additional broker adapters, native mobile) — revisit this doc when those are scoped.

**Non-negotiable constraint carried from the PRD**: scripts must have no access to the filesystem or system resources, and must execute only within their own user's space, using only the trading API subset and any approved generic APIs — per [Sandboxing](PRD-reviewed.md#sandboxing) and [Tech Stack](PRD-reviewed.md#tech-stack).

## Threat Model

**Adversaries in scope** — all four are treated as real, in priority order for MVP given a trusted-tester rollout with shared (non-isolated) infrastructure:

1. **A malicious or careless tenant** — a user's own script, intentionally or via a bug, attempts to escape its sandbox, read another tenant's data, or abuse shared infrastructure. Highest priority: MVP has no per-tenant container isolation (see [Sandboxing](PRD-reviewed.md#sandboxing)), so this is the scenario the sandbox design in this doc most directly has to defend against.
2. **Compromised broker credentials** — an attacker (external or a malicious co-tenant) obtains a user's stored broker API key/secret and places unauthorized trades. Second priority, since it's the most direct path to real financial harm even though the platform itself never custodies funds.
3. **A compromised script dependency (supply chain)** — a malicious package pulled into a user's script at runtime, given scripts are TS/Node-based and package installation is plausible functionality. Relevant even at MVP if scripts can `import`/`require` third-party packages — needs an explicit decision (see [Script Sandboxing Architecture](#script-sandboxing-architecture)) on whether that's even allowed.
4. **An external attacker with no account** — probing the public webhook/API surface without valid credentials. Standard web-app hardening (input validation, auth, rate limiting) covers most of this; lower relative priority than the tenant-isolation problem specifically because it's a more conventional, better-understood risk category.

**Assets at risk** — all in scope, no single one deprioritized:

- **User funds (indirectly)** — via broker API keys; the platform doesn't custody funds but a compromised script or leaked credential can still place unauthorized trades through the user's own broker account.
- **Cross-tenant data isolation** — one user's scripts, settings, or trading data leaking to another user.
- **Platform availability** — a malicious or buggy script consuming shared resources and degrading service for other tenants (noisy-neighbor/DoS), which also threatens the 99.9% uptime target in [Goals & Success Metrics](PRD-reviewed.md#goals--success-metrics).

**Out of scope for MVP threat model**: nation-state-level adversaries, physical security of Azure datacenters (inherited from Azure's own compliance posture), and attacks requiring privileged Azure subscription access (assumed to be controlled separately via standard cloud account hygiene).

## Script Sandboxing Architecture

**Mechanism: V8 isolates via ClearScript.** Consistent with the PRD's [Tech Stack](PRD-reviewed.md#tech-stack) note that ClearScript was already being considered for embedding TS/JS execution in the C#/.NET backend. Each script execution runs inside a V8 isolate embedded in the .NET host process, with no direct access to the .NET runtime, filesystem, or network — only a deliberately narrow bridge API is exposed to the isolate (trading functions, and any approved generic utility functions).

This is *isolation without per-tenant containers* — the isolate boundary is what stands between a malicious/buggy script and the host process and other tenants' data, since there's no OS/container-level wall for MVP (per [Sandboxing](PRD-reviewed.md#sandboxing)). This makes the isolate's bridge API surface the single most security-critical piece of code in the platform: everything reachable from inside the isolate must be assumed to be exposed directly to a potentially hostile script.

**Package imports: not allowed for MVP.** Scripts can only use the platform's exposed trading/utility API — no arbitrary `import`/`require` of third-party npm packages. This closes off the supply-chain adversary from the threat model entirely for MVP, at the cost of script authors not having access to convenience libraries.

**Phase 3+: allowlisted packages.** A curated, platform-vetted set of packages (e.g. date/math utilities) may be made available later, deferred well past MVP — explicitly not before the isolate bridge API itself has been hardened and reviewed, since allowlisting only helps if the isolation boundary underneath it is already solid.

**[OPEN QUESTION]**: exact bridge API surface (which trading functions, what params, what's read-only vs. state-mutating) needs its own detailed spec — likely belongs in the scripting API document referenced in the PRD's [Scripting](PRD-reviewed.md#scripting) section, but the *security review* of that surface belongs here once it exists.

## Authentication & Session Security

**Identity provider: Azure AD B2C / Entra External ID.** Offloads password storage, TOTP/2FA, and session management to Azure's managed identity service rather than building custom auth — fits the Azure-native hosting decision in [Infrastructure & Deployment](PRD-reviewed.md#infrastructure--deployment) and means MunkyTrader doesn't own password-hashing or session-token security directly.

**2FA required from MVP, not deferred.** Unlike the original PRD's "consider 2FA," this is a hard requirement even for the trusted-tester rollout — justified by scripts controlling real trades and real (if indirect) financial exposure per broker-credential compromise being a top-priority threat in the [Threat Model](#threat-model). Every account, including testers, must enroll in TOTP-based 2FA before connecting a broker account.

**Session timeouts**: inherited from the identity provider's configurable session/token lifetime — needs a concrete value set (not yet decided, see [Open Questions](#open-questions)) rather than left at Azure's default.

**IP whitelisting** carried over from the legacy single-user build (per [Legacy Feature Inventory](PRD-reviewed.md#legacy-feature-inventory) item 10) is deprioritized under the managed-identity approach — worth an explicit decision on whether it's still wanted as a defense-in-depth layer per-tenant, or superseded entirely by 2FA + managed sessions. **[OPEN QUESTION]**

## Multi-Tenant Isolation

**Data layer: separate database/container per tenant**, on top of the CosmosDB (or adapter-swapped equivalent) choice in [Tech Stack](PRD-reviewed.md#tech-stack). Chosen over a shared-collection-with-partition-key model specifically so that a query-layer bug in one tenant's request path cannot leak another tenant's data at the DB level — the isolation boundary doesn't depend on every query correctly scoping by tenant ID. Trades some operational simplicity and cost efficiency at scale for a materially stronger guarantee, which matches the priority-1 ranking of tenant isolation in the [Threat Model](#threat-model).

**Compute layer: per-tenant execution quotas at the isolate scheduler.** The component that dispatches script executions into V8 isolates (see [Script Sandboxing Architecture](#script-sandboxing-architecture)) enforces per-tenant CPU-time and execution-count limits, preventing one tenant's scripts from starving others on shared compute. This is the same mechanism that should implement the [rate limiting NFR](PRD-reviewed.md#non-functional-requirements) and the executions-per-hour [monetization](PRD-reviewed.md#monetization) tier boundary — all three concerns (security/noisy-neighbor, platform stability, and pricing) converge on one scheduler component, which should be designed as a single piece rather than three separate mechanisms bolted together.

**[OPEN QUESTION]**: exact quota numbers (CPU-ms per execution, executions/hour per tier) aren't set yet — same open item as the rate-limiting NFR in the PRD.

## Secrets Management

**Storage: Azure Key Vault, one secret/scope per tenant.** Chosen over app-managed encryption-at-rest in CosmosDB because Key Vault provides access policies, rotation support, and audit logging natively, rather than MunkyTrader owning key-management code directly — consistent with the managed-service-first posture already set in [Authentication & Session Security](#authentication--session-security).

**Scripts never see the raw broker credential.** The V8 isolate's bridge API (see [Script Sandboxing Architecture](#script-sandboxing-architecture)) exposes trading *functions* — place order, close position, query positions, etc. — which the .NET host process executes server-side using the credential pulled from Key Vault. The credential itself is never passed into the isolate. This is a direct mitigation for the "compromised broker credentials" threat and the "sandbox escape" threat from the [Threat Model](#threat-model): even a full sandbox escape inside the isolate doesn't hand the attacker a usable broker key, since the key was never reachable from inside the isolate in the first place.

**[OPEN QUESTION]**: rotation policy and revocation flow (what happens when a user disconnects a broker or a key is suspected compromised) not yet defined.

## Data Protection

Scope carried from the PRD's [Regulatory & Compliance](PRD-reviewed.md#regulatory--compliance) section: UK GDPR applies to user data, trading journals, and logs.

- **Encryption in transit**: TLS for all client↔backend and backend↔broker traffic (standard, not a design decision unique to this project).
- **Encryption at rest**: CosmosDB's native encryption-at-rest for tenant databases (per [Multi-Tenant Isolation](#multi-tenant-isolation)'s per-tenant-database model), plus Key Vault's own encryption for secrets (per [Secrets Management](#secrets-management)).
- **Data minimization**: the platform should only ever hold what it needs to execute scripts and place trades — broker credentials, script code, execution logs, and trade history. It does not need to hold payment details directly if a third-party billing provider is used (see the still-open [Monetization](PRD-reviewed.md#monetization) billing-provider question) — worth deciding that provider with this constraint in mind, so PCI scope stays out of MunkyTrader's own systems.
- **Data subject rights** (access, deletion, export under UK GDPR): not yet designed. **[OPEN QUESTION]**

## Audit Logging & Monitoring

Builds on the legacy "logging console" feature (item 11 in the [Legacy Feature Inventory](PRD-reviewed.md#legacy-feature-inventory)) and the Azure-native monitoring decision in the PRD's [Non-Functional Requirements](PRD-reviewed.md#non-functional-requirements) (Application Insights / Azure Monitor).

- **Security-relevant events to audit-log** (append-only, tamper-evident where feasible): authentication events (login, 2FA enrollment/failures), broker credential access/rotation, every trade-affecting script execution with its outcome, and any sandbox boundary violations caught by the isolate runtime.
- **Retention**: tied to the still-open data-protection/GDPR question above — audit logs need their own retention policy, not just "keep forever" by default.
- **Alerting**: sandbox violations and repeated auth failures should page/notify rather than sit passively in logs, given they're leading indicators for the top two threats in the [Threat Model](#threat-model). **[OPEN QUESTION]** on concrete alerting thresholds.

## Audit Logging & Monitoring

**[NEW — needs input]**

## Incident Response

**Lightweight runbook, not a full enterprise IR program** — appropriate for MVP's trusted-tester scale, but real enough to act on given real broker credentials are in play:

1. **Detect** — via the alerting on sandbox violations / auth anomalies from [Audit Logging & Monitoring](#audit-logging--monitoring).
2. **Kill switch** — halt affected execution immediately (see below).
3. **Notify** — affected tenant(s) at minimum; all users if the incident is platform-wide (e.g. a sandbox-escape vulnerability rather than a single tenant's bug).
4. **Postmortem** — written record of what happened and the fix, even at small scale, so the [Risks](PRD-reviewed.md#risks) register in the PRD stays honest over time.

**Kill switch: designed in as a core capability, both per-tenant and global.** Given sandbox escape and broker-credential leaks are the top two threats in the [Threat Model](#threat-model), the platform needs a first-class emergency-stop capability:

- **Per-tenant kill switch**: immediately halts a single tenant's script execution and blocks further broker calls using their credentials — usable by the tenant themselves or an admin.
- **Global kill switch**: halts *all* script execution and broker calls platform-wide — reserved for a suspected platform-level vulnerability (e.g. an isolate-escape bug affecting the bridge API itself, not just one tenant's script).

Both should be reachable without depending on the normal request path that might itself be compromised or degraded during the incident — e.g. a separate admin control plane rather than routing the kill switch through the same API surface being attacked. **[OPEN QUESTION]** on the exact implementation.

## Compliance Touchpoints

This document doesn't resolve compliance status — that's owned by [Regulatory & Compliance](PRD-reviewed.md#regulatory--compliance) in the PRD — but the following design choices here are directly relevant to that still-open FCA/GDPR review, and should be surfaced to whoever does the legal check:

- Non-custodial architecture (funds never touch MunkyTrader — see [Secrets Management](#secrets-management), scripts execute broker calls server-side but the credential and funds remain the user's own broker relationship)
- 2FA-enforced access and audit logging of all trade-affecting actions (relevant to any "adequate systems and controls" expectation for automated trading tools)
- Per-tenant database isolation and Key Vault-backed secrets (relevant to UK GDPR data-protection obligations)
- The still-undesigned data-subject-rights flow (access/deletion/export) is a gap that should be flagged explicitly to the reviewer, not glossed over

## Open Questions

- **Bridge API surface** — exact trading functions exposed from the .NET host into the V8 isolate; belongs in the scripting API doc but needs security review here once drafted. See [Script Sandboxing Architecture](#script-sandboxing-architecture).
- **Session timeout value** — concrete duration for the managed-identity session/token lifetime, not yet set. See [Authentication & Session Security](#authentication--session-security).
- **IP whitelisting** — keep as defense-in-depth alongside 2FA, or drop now that a managed identity provider is in place? See [Authentication & Session Security](#authentication--session-security).
- **Execution quota numbers** — CPU-ms per execution and executions/hour per tier; shared open item with the PRD's rate-limiting NFR. See [Multi-Tenant Isolation](#multi-tenant-isolation).
- **Key rotation/revocation flow** — what happens on broker disconnect or suspected key compromise. See [Secrets Management](#secrets-management).
- **Data subject rights implementation** — access/deletion/export flow for UK GDPR compliance. See [Data Protection](#data-protection).
- **Audit log retention policy** and **alerting thresholds** for sandbox violations / auth failures. See [Audit Logging & Monitoring](#audit-logging--monitoring).
- **Kill switch implementation detail** — specifically how it stays reachable if the normal request path is degraded or compromised. See [Incident Response](#incident-response).
