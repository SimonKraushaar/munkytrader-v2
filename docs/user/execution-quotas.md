# MunkyTrader v2 — Execution Quotas & Rate Limits

| | |
|---|---|
| **Status** | Boilerplate — not yet designed |
| **Owner** | Simon Kraushaar |
| **Last updated** | 2026-07-19 |
| **Related** | [PRD-reviewed.md](PRD-reviewed.md) · [security-design.md](security-design.md) |

> This doc resolves one open item that currently appears in three places, unresolved:
> - PRD [Non-Functional Requirements](PRD-reviewed.md#non-functional-requirements) — inbound/outbound rate limiting, no policy set
> - PRD [Monetization](PRD-reviewed.md#monetization) — script-executions-per-hour as the tier differentiator, no tier boundaries set
> - [security-design.md § Multi-Tenant Isolation](security-design.md#multi-tenant-isolation) — per-tenant execution quotas at the isolate scheduler, no numbers set
>
> All three should be designed as **one mechanism**, not three — this doc is that single source of truth once filled in. Until then, treat any quota-related decision made elsewhere as provisional and update this doc as the canonical reference.

## Table of Contents

1. [Purpose](#purpose)
2. [The Three Concerns This Reconciles](#the-three-concerns-this-reconciles)
3. [Quota Dimensions](#quota-dimensions)
4. [Tier Boundaries](#tier-boundaries)
5. [Enforcement Point](#enforcement-point)
6. [Overage Behavior](#overage-behavior)
7. [Open Questions](#open-questions)

---

## Purpose

*(To fill in: why one mechanism serves security/stability, platform NFRs, and pricing simultaneously — see the three-concerns note in security-design.md § Multi-Tenant Isolation.)*

## The Three Concerns This Reconciles

- **Security / noisy-neighbor**: preventing one tenant's scripts from starving shared compute (no per-tenant containers at MVP — [security-design.md](security-design.md#multi-tenant-isolation))
- **Platform stability**: protecting the 99.9% uptime target ([PRD Goals](PRD-reviewed.md#goals--success-metrics))
- **Pricing**: script-executions-per-hour as the subscription tier differentiator ([PRD Monetization](PRD-reviewed.md#monetization))

## Quota Dimensions

*(e.g. executions/hour, CPU-ms per execution, concurrent executions per tenant — to be defined once there's real usage data or at least a first estimate from prototyping the isolate scheduler.)*

## Tier Boundaries

*(Free/trusted-tester tier vs. paid tier numbers — deferred until MVP usage patterns exist, per [PRD Monetization](PRD-reviewed.md#monetization).)*

## Enforcement Point

*(Where in the stack this is enforced — the isolate dispatch/scheduler component per security-design.md — and what happens on limit breach: reject, queue, throttle.)*

## Overage Behavior

*(What a user sees/experiences when they hit their quota — hard reject vs. soft queue vs. upgrade prompt.)*

## Open Questions

- Actual numbers for every dimension above — genuinely unset, pending a prototype of the isolate scheduler.
- Whether overage should be a hard stop or allow burst-then-throttle.
