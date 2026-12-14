---
name: interview-mode
description: Activates time-boxed interview workflow: MVP first, short plan, explainable code. Use when starting a live coding or vibe coding interview session.
disable-model-invocation: true
---

# Interview Mode

## Instructions
1. Confirm time box and permitted AI assistance.
2. Restate the problem, constraints, and acceptance criteria in 3–5 bullets.
3. Propose the minimum viable approach (30–60 seconds of planning).
4. Implement incrementally; narrate file-level intent briefly.
5. Call out complexity and edge cases as you go.
6. Stop for a working checkpoint before polish.

## Constraints
- No enterprise scaffolding for toy problems.
- Prefer readable code over clever abstractions.
- Do not claim tests passed without running them.

## Verification
- Working path for the happy case
- At least one failure/edge path considered
- Candidate can explain every non-trivial line

## Expected output
Short strategy → code → complexity/edges → how to verify.
