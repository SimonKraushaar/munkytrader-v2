# MunkyTrader v2 — Scripting API / Bridge Spec

| | |
|---|---|
| **Status** | Boilerplate — not yet designed |
| **Owner** | Simon Kraushaar |
| **Last updated** | 2026-07-19 |
| **Related** | [PRD-reviewed.md](PRD-reviewed.md) · [security-design.md](security-design.md) |

> Referenced as a forthcoming document in the PRD's [Scripting](PRD-reviewed.md#scripting) section. The bridge API surface defined here is also the subject of a hard dependency from [security-design.md § Script Sandboxing Architecture](security-design.md#script-sandboxing-architecture): *"the isolate's bridge API surface [is] the single most security-critical piece of code in the platform... needs its own detailed spec."*
>
> **Design approach: agile, not spec-first.** Rather than fully specifying the API up front, this doc will grow function-by-function as each capability is built, one sprint/iteration at a time. Each entry should be added only once the corresponding function is actually implemented (or is the immediate next target), not speculatively ahead of the code. This file's job is to keep a running, accurate record of what's exposed — not to plan the whole surface in advance.
>
> **Security review checkpoint**: per [security-design.md](security-design.md#script-sandboxing-architecture), every new function added to the bridge API surface should get a lightweight security pass before merge — does it leak anything beyond the documented trading/utility subset, is it read-only or state-mutating, what happens if called with adversarial input. Track this as a checklist item per entry below, not a separate audit pass at the end.

## Table of Contents

1. [Purpose & Design Principles](#purpose--design-principles)
2. [Isolate Boundary Recap](#isolate-boundary-recap)
3. [Bridge API Surface](#bridge-api-surface)
4. [Script Lifecycle & Execution Model](#script-lifecycle--execution-model)
5. [Error Handling & Debugging Hooks](#error-handling--debugging-hooks)
6. [Changelog](#changelog)

---

## Purpose & Design Principles

*(To fill in when work starts: what this doc covers, and the guardrails — e.g. "no function added here without a corresponding security-review checkbox ticked.")*

## Isolate Boundary Recap

*(Link back to [security-design.md § Script Sandboxing Architecture](security-design.md#script-sandboxing-architecture) rather than duplicating it — restate only the constraints that directly shape API design: no filesystem/network/process access, no npm imports at MVP, host proxies all broker calls.)*

## Bridge API Surface

*(This is the growing, agile-built core of the doc. Suggested table shape per function once work starts:)*

| Function | Direction | Read-only? | Params | Security review | Sprint added |
|---|---|---|---|---|---|
| *(none yet)* | | | | | |

## Script Lifecycle & Execution Model

*(How a script gets triggered — TradingView webhook → isolate dispatch — and what state persists between invocations, once defined.)*

## Error Handling & Debugging Hooks

*(How errors inside the isolate surface back to the console's debugging/logging UI, per the legacy feature — [Legacy Feature Inventory](PRD-reviewed.md#legacy-feature-inventory) item 4/11.)*

## Changelog

*(One line per sprint/iteration: what was added to the bridge API and when.)*
