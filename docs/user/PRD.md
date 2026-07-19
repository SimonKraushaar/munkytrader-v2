# MunkyTrader v2 — Product Requirements Document

| | |
|---|---|
| **Status** | Draft |
| **Owner** | Simon Kraushaar |
| **Last updated** | 2026-07-19 |

> This is a restructured pass over [PRD.md](PRD.md) for review. Original content is preserved and reorganized; sections marked **[NEW]** in the table of contents didn't exist in the original doc. Genuinely unresolved items are called out inline as **[OPEN QUESTION]** and collected in [Open Questions](#open-questions) at the end.

## Table of Contents

1. [Background](#background)
2. [Legacy Feature Inventory](#legacy-feature-inventory)
3. [Goals & Success Metrics](#goals--success-metrics) **[NEW]**
4. [Target Users / Personas](#target-users--personas) **[NEW]**
5. [Scope & Phasing](#scope--phasing) **[NEW]**
6. [Product Requirements](#product-requirements)
   - [Multi-tenancy (Single User → Multi User)](#multi-tenancy-single-user--multi-user)
   - [Security](#security)
   - [Sandboxing](#sandboxing)
   - [Broker Providers](#broker-providers)
   - [Data Providers](#data-providers)
   - [Front End](#front-end)
   - [Scripting](#scripting)
7. [Non-Functional Requirements](#non-functional-requirements) **[NEW]**
8. [Regulatory & Compliance](#regulatory--compliance) **[NEW]**
9. [Monetization](#monetization) **[NEW]**
10. [Competitive Landscape](#competitive-landscape) **[NEW]**
11. [Infrastructure & Deployment](#infrastructure--deployment)
12. [Tech Stack](#tech-stack)
13. [Personal Learning Goals vs. Product Velocity](#personal-learning-goals-vs-product-velocity) **[NEW — extracted from Tech Stack]**
14. [Risks](#risks) **[NEW]**
15. [Open Questions](#open-questions)

---

## Background

A re-write of the MunkyTrader automated scripting trading and scalping platform. The initial project was a prototype built to understand user requirements, and surfaced a set of flaws and missing features (below) that block productization for a live user base.

## Legacy Feature Inventory

Features present in the original (single-user, prototype) build:

1. TradingView webhook integration to trigger scripts within the system
2. Backend script executor in NodeJS
3. Frontend: React / TypeScript console
4. Scripting engine and IDE built into the console, with simple debugging and logging on the frontend
5. Scripts executed on the backend — always-up, event-driven (TradingView webhooks)
6. Audio / visual alert functionality
7. Integration with the IG.com trading API to manage and place trades via scripts
8. Settings and configuration for a single user only
9. A "Matrix" — a button grid allowing both execution of a given script with params, and visual/enable control of buttons via scripts (e.g. disable/enable trading under specific conditions)
10. Single-user login and whitelisted-IP security
11. Logging console for requests/responses, script executions, etc., with filtering, to identify security or scripting issues
12. Script and user settings stored in insecure backend JSON files
13. Script scheduler
14. Simple trading journal

> **[NEW]** Suggest cross-referencing each requirement section below back to the inventory item(s) it addresses or replaces, so it's traceable which legacy gaps are closed by v2. Left as-is here pending your input.

## Goals & Success Metrics

This is primarily a **portfolio/learning project first**, with commercial traction as a secondary outcome — see [Personal Learning Goals vs. Product Velocity](#personal-learning-goals-vs-product-velocity) for how that trade-off is expected to play out through the tech stack. Success for v1 is defined accordingly:

- **Users**: no growth target. Success is "works reliably for me, plus a handful of trusted testers." Revisit a real user-acquisition target once the MVP has proven itself with that small circle.
- **Uptime**: 99.9% for the always-on script execution path (~43 min/month downtime budget). Chosen over a looser "best-effort" target because real trades depend on it, even at small scale — this implies real monitoring/alerting investment from early on, not just at commercial launch. See [Non-Functional Requirements](#non-functional-requirements).
- **Latency**: sub-second (<1s) from webhook receipt to order placement. Scalping use cases are price-sensitive enough between signal and execution that a looser budget wasn't acceptable.
- **Revenue**: no target set yet — deferred to [Monetization](#monetization).

## Target Users / Personas

**Primary persona — the scripter.** The script author, comfortable writing/modifying TS to build their own trading logic. The console's IDE, debugging, and logging surfaces are designed for this persona first.

**Secondary persona — the strategy consumer.** A mixed-skill user who doesn't write scripts themselves but configures and runs pre-built strategies via UI/params. This implies a future need for some kind of shared/marketplace library of scripts that a non-author can pick up and configure — not scoped in detail yet, but worth keeping the scripting API and settings model consumer-friendly (sane defaults, clear params) even though it's not the MVP focus.

**Supporting use case — the "trading controller".** From the original **Front End** section: *"a simple full-screen tablet view of the Matrix gives the user fast access to placing, closing, and managing trades via single-button clicks."* This is a bonus surface on top of the scripter persona (a scripter builds the Matrix, then may use it hands-off from a tablet) rather than a distinct persona in its own right.

## Scope & Phasing

**MVP backend language: C# (.NET Core).** Chosen over Go/C++ for MVP specifically to prioritize velocity — matches prior experience and gets a working multi-tenant backend shipped fastest. The Go/Rust/C++ ambitions noted in [Tech Stack](#tech-stack) are explicitly deferred past MVP; see [Personal Learning Goals vs. Product Velocity](#personal-learning-goals-vs-product-velocity).

**MVP scope:**
- Multi-tenancy + sandboxing (core requirement — without this it's still just the single-user prototype)
- TradingView webhook integration (existing data source, carried over from the prototype)
- Scripting engine + IDE (carried over, since it's core to the product's identity)
- Web front end (responsive, not native mobile)

**Explicitly deferred to Phase 2+:**
- Additional broker adapters beyond IG.com (the adapter *pattern* should still be designed into MVP so IG.com is adapter #1, not hardcoded — but no second broker implementation is MVP-critical)
- Native mobile app (React Native or Flutter) — MVP is web/responsive only
- Script scheduler
- Trading journal
- Additional data providers (FIX/Kafka, in-house charting/data feed)
- Alternate backend language ports (Go, Rust, C++, Java)
- Strategy-consumer/marketplace features for the secondary persona (see [Target Users / Personas](#target-users--personas))

This narrows MVP considerably relative to the legacy feature inventory — notably, the scheduler and journal (legacy items 13–14) are deferred rather than day-one parity targets. Worth flagging explicitly since they're existing features being *cut* from MVP, not just new features being deferred.

## Product Requirements

### Multi-tenancy (Single User → Multi User)

The solution was not designed to support more than a single user, and was intended to run on a user's own PC or private cloud. The v2 solution will be a subscription-based product allowing multiple users to control and manage their own sandboxed environment within cloud infrastructure.

### Security

The original project only required username/password auth and whitelisted IP addresses. These must remain in place; additional measures to consider include 2FA and session timeouts. A dedicated security document will cover this in more detail as part of the design process.

> **[NEW]** Given this product places live trades with real funds, also consider: audit logging of all trade-affecting actions, rate limiting / anomaly detection on script execution, secrets management for broker API keys per tenant, and incident response process. See also [Regulatory & Compliance](#regulatory--compliance).

### Sandboxing

As detailed under Multi-tenancy, each user must have full ability to access and control their own sandbox, with TradingView connecting directly to their own environment.

### Broker Providers

Support connecting to providers beyond IG.com via an adapter pattern, to simplify scripting and allow new adapters to be implemented easily during the maintenance phase of the product lifecycle.

### Data Providers

Currently only TradingView's webhook API is used to trigger events within scripts. Also consider:
- FIX over Kafka
- Other data providers — **[OPEN QUESTION]** which ones specifically?
- Potentially providing an in-house service — e.g. charting tools built directly into the console, backed by a feed such as [databento](https://databento.com/) or a similar vendor

> **[NEW]** Original text linked "massive.com" as a market-data vendor — that domain doesn't appear to resolve to a relevant data provider. Worth double-checking which vendor was actually meant before this ships anywhere public-facing.

### Front End

Provide both a browser and native web-app experience, with the web app maintaining a more full-featured experience than a PC/laptop-oriented build. Needs to account for:
- A dashboard view
- Fast access to Matrix buttons — one use case is purely as a "trading controller": a simple full-screen tablet view of the Matrix for fast single-click placing/closing/managing of trades

### Scripting

TypeScript initially — see [Tech Stack](#tech-stack). Scripting documentation and API features will be detailed in a separate document.

## Non-Functional Requirements

- **Uptime / SLA**: 99.9% for the always-on script execution path. See [Goals & Success Metrics](#goals--success-metrics).
- **Latency**: sub-second (<1s) from webhook receipt to order placement. See [Goals & Success Metrics](#goals--success-metrics).
- **Disaster recovery / backup**: daily automated backups of the document DB (scripts, settings, trade history) for MVP. No formal RPO/RTO target yet — appropriate for the current small-user scope, but revisit once real users depend on it beyond the trusted-tester circle.
- **Observability**: Azure-native monitoring (Application Insights / Azure Monitor) for MVP, leveraging the chosen Azure Container Apps hosting rather than standing up a separate open-source stack. Note this is a *slight* tension with the stated hyperscaler-agnostic goal for infra (Terraform, adapter patterns) — worth accepting consciously as an MVP-speed trade-off rather than an oversight, and revisiting if/when a genuine multi-cloud need appears.
- **Rate limiting**: not yet scoped — both inbound (script executions per tenant) and outbound (calls to broker APIs, which will have their own limits) need a policy before multi-tenant launch. **[OPEN QUESTION]**

## Regulatory & Compliance

- **Jurisdiction**: UK-based (both operator and expected early users). FCA regulation is the primary lens to check against — specifically around automated/algorithmic trading tools and platforms that execute trades on a user's behalf. **[OPEN QUESTION]**: needs an actual legal check on whether MunkyTrader's model (below) falls under FCA authorization requirements, before public/paid launch.
- **Custody model**: confirmed non-custodial — the platform never holds user funds. Users connect their own broker account (IG.com, etc. via [Broker Providers](#broker-providers)) and MunkyTrader only transmits trade instructions on the user's behalf. This meaningfully lowers the regulatory burden versus a custodial platform, but doesn't necessarily exempt it from FCA scope entirely (e.g. rules around automated trading systems, algo trading conduct, or acting as a technology provider to regulated activity) — still needs confirming with a legal/compliance professional, not assumed from this doc.
- **Data protection**: UK GDPR applies to user data, trading journals, and logs regardless of the custody question above. Not yet scoped in detail — deferred alongside the FCA question.

This section should not be treated as legal sign-off — it records the assumptions this PRD is currently operating under, pending an actual compliance review before any paid/public launch.

## Monetization

Subscription-based, as stated in the original doc. No pricing or billing-provider decisions yet — appropriate given MVP is limited to trusted testers, not a paid launch (see [Scope & Phasing](#scope--phasing)).

**Rough tier shape**: the primary differentiator between tiers is **script executions per hour** — i.e. a rate limit on how often a user's scripts can run/trigger, rather than gating specific features (broker count, Matrix size, etc.) behind paid tiers. This also gives a natural tie-in to the still-open [rate limiting NFR](#non-functional-requirements) — the per-tier execution cap doubles as the platform's inbound rate-limiting policy, worth designing those two together rather than separately.

**[OPEN QUESTION]**: actual tier boundaries (e.g. free tier = X executions/hour, paid = Y/hour), pricing, and billing provider are all still undecided — revisit once MVP usage patterns give real data to price against.

## Competitive Landscape

Closest comparable: **3Commas / Cryptohopper-style bot platforms** — subscription services that connect to broker/exchange APIs and run pre-built or custom trading strategies.

**[OPEN QUESTION]**: full differentiation analysis (what MunkyTrader does that these don't — e.g. the Matrix button-grid UI, full custom-scripting IDE with debugging, TradingView-webhook-native design) is deferred until closer to a commercial positioning decision. Worth revisiting once the MVP is further along and it's clearer which of MunkyTrader's features are genuinely differentiated vs. table-stakes in this category.

## Infrastructure & Deployment

We'll host in a scalable cloud environment on Azure, chosen for enterprise-level performance and deployment infrastructure — also an opportunity to extend personal experience, having previously used GCP and AWS. Terraform will be used initially for deployment, to keep the option of deploying to any hyperscaler open.

Deployment will use Terraform and GitHub initially, with a view to introduce direct deployment via Azure DevOps for the experience.

We'll deploy to a container-based architecture: Docker locally, Azure Container Apps for UAT and production.

## Tech Stack

### Back End

Previous experience: NodeJS and C# (.NET Core). Initial implementation will use one of these, with a view to port to Java, Go, and potentially Rust or C++ later.

Personal preference leans toward C++ or Go for a high-performance backend — C# and Java aren't necessarily the best fit for this workload, but they, along with Python, are currently the most in-demand languages, so implementing in one of them also demonstrates marketable experience.

Deployment and scaling will help offset some latency concerns regardless of language choice. Since the original scripting engine was written in TypeScript, we should consider NodeJS or ClearScript for the scripting runtime, and potentially offer C# scripting as an option too.

**Sandboxing of scripts is critical.** For security reasons, scripts must have no access to the filesystem or system resources, and must execute only within their own user's space. The product targets retail traders initially, so separate tenants/container instances per user won't be implemented in the first instance — which makes it especially important that scripts have no access to anything beyond the trading API subset and any other approved generic APIs.

We'll use a document/NoSQL database — CosmosDB is the Azure-native choice, but we'll use the adapter pattern here too, to allow swapping to MongoDB or another scalable store.

### Front End

React / TypeScript, as the most popular and robust current option, with a fully responsive design. A native mobile app is planned using React Native — with consideration of Dart/Flutter instead, partly for the learning/prototyping experience.

## Personal Learning Goals vs. Product Velocity

The original doc notes, in the Tech Stack section, that beyond the market-ready product, this project is also an opportunity to build skills in specific languages/frameworks (C++, Go, Rust, Flutter) — and that these personal-development choices sometimes diverge from what's most pragmatic for shipping quickly (C#, React Native).

Worth calling this out as its own explicit trade-off rather than leaving it embedded in prose, since it has real product consequences: language/framework choice affects timeline, maintainability, hiring pool, and how easily contributors (if any) can pick up the codebase. Recommend deciding, per phase, which goal takes priority — e.g. "MVP optimizes for shipping speed (C#/Node); post-MVP ports are explicitly a learning exercise, timeboxed and not on the product's critical path."

## Risks

- **Sandbox escape / script security**: scripts execute with access to trading APIs and real funds, with no per-tenant container isolation planned for MVP (see [Sandboxing](#sandboxing)). A sandbox escape is one of the highest-impact risks in this product — worth prioritizing security review of the scripting runtime before onboarding even trusted testers with real broker credentials.
- **Regulatory risk**: FCA applicability is still an open question (see [Regulatory & Compliance](#regulatory--compliance)). Low risk at the trusted-tester stage, but must be resolved before any paid/public launch — treat as a hard gate on commercial launch, not a parallel workstream.
- **Tech-stack churn**: MVP commits to C# for velocity, but the stated personal-learning goal (Go/C++/Rust ports) creates a real temptation to rewrite core backend pieces mid-flight. See [Personal Learning Goals vs. Product Velocity](#personal-learning-goals-vs-product-velocity) — the mitigation is timeboxing any language port work strictly to post-MVP phases.
- **Broker adapter validation**: the adapter pattern is designed around a single broker (IG.com) for MVP. There's a real risk the abstraction doesn't hold up once a second broker is added in Phase 2, since it will only have been validated against one implementation. Worth a lightweight design review of the adapter interface even before a second broker is built, specifically asking "would this interface survive a broker with a meaningfully different API shape?"
- **Rate-limit/monetization coupling**: since script-executions-per-hour is planned to serve double duty as both the rate-limiting NFR and the monetization tier boundary (see [Monetization](#monetization)), a change driven by one concern (e.g. loosening rate limits for reliability) could silently undermine the other (pricing). Worth keeping these two concerns explicitly linked in design docs so they're never changed independently by accident.
- **Scope creep**: the legacy feature inventory is broad, and MVP intentionally cuts scheduler/journal/multi-broker/mobile (see [Scope & Phasing](#scope--phasing)). Main risk is these creeping back into "MVP" under pressure rather than staying disciplined Phase 2+ items.

## Open Questions

Remaining items, collected from inline **[OPEN QUESTION]** markers above. (Uptime/latency targets, MVP backend language, regulatory jurisdiction, and monetization *shape* are now resolved — see the relevant sections. What's still open below is deliberately deferred, not overlooked.)

- **FCA authorization check** — does MunkyTrader's non-custodial, broker-routed model actually fall outside FCA authorization requirements, or does the "automated trading system" angle pull it into scope? Needs an actual legal opinion, not a PRD assumption. See [Regulatory & Compliance](#regulatory--compliance).
- **Rate limiting policy** — concrete inbound (script executions) and outbound (broker API call) limits, tied to the monetization tier design. See [Non-Functional Requirements](#non-functional-requirements) and [Monetization](#monetization).
- **Subscription tier boundaries, pricing, and billing provider** — deferred until MVP usage data exists to price against. See [Monetization](#monetization).
- **Competitive differentiation analysis** — which MunkyTrader features are genuinely differentiated vs. table-stakes relative to 3Commas/Cryptohopper-style platforms. See [Competitive Landscape](#competitive-landscape).
- **Additional data providers** — which providers beyond TradingView webhooks and FIX/Kafka are actually being considered.
- **Market-data vendor link** — the "massive.com" link in [Data Providers](#data-providers) doesn't appear to resolve to a real vendor; confirm which vendor was actually meant before this is shared externally.
- **Backup RPO/RTO** — daily backups are the MVP baseline; formal recovery-point/recovery-time objectives deferred until DB choice and MVP architecture are finalized. See [Non-Functional Requirements](#non-functional-requirements).
