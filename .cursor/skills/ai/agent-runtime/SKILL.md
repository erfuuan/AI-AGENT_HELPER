---
name: agent-runtime
description: Designs agent loops: plan/act, budgets, state, checkpoints. Use when building AI agents or orchestration runtimes.
---

# Agent Runtime

## Instructions
1. Define goal, tools, and deterministic completion criteria.
2. Loop: model proposes → validate → authorize → execute → observe.
3. Enforce max iterations and tool budgets.
4. Persist state/checkpoints for durable work.
5. Detect repeated failing actions and stop safely.

## Constraints
- Single-agent before multi-agent.
- Side effects should be idempotent when possible.

## Verification
- Crash between effect and checkpoint is handled
- Loop cannot run unbounded

## Expected output
Runtime diagram → state schema → failure policy.
