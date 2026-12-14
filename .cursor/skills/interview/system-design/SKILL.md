---
name: system-design
description: Interview-depth system design: requirements, API, data, scale, failure modes, trade-offs. Use for system design rounds.
disable-model-invocation: true
---

# System Design

## Instructions
1. Clarify functional + non-functional requirements and scale assumptions.
2. Propose high-level components and request flow.
3. Define API and data model (keys, consistency needs).
4. Deep-dive 1–2 hard parts (consistency, fan-out, search, agent loop, etc.).
5. Cover failure modes, scaling path, and observability.
6. Summarize trade-offs explicitly.

## Constraints
- Interview depth, not a full SRE runbook.
- Prefer concrete numbers when estimating.

## Verification
- Requirements covered
- Bottlenecks identified
- Consistency/availability trade-offs stated

## Expected output
Requirements → architecture → data/API → deep dive → trade-offs.
