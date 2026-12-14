---
name: prompt-engineering
description: Writes clear system/user prompts with constraints, formats, and failure modes. Use when designing prompts or agent instructions.
---

# Prompt Engineering

## Instructions
1. State role, goal, constraints, and output format explicitly.
2. Prefer examples only when they improve reliability.
3. Separate policy (must) from style (nice).
4. Define what to do on uncertainty (ask / abstain / tool).
5. Version prompts; change one variable at a time when evaluating.

## Constraints
- Prompts are not a security boundary.

## Verification
- Output format stable on 2–3 sample inputs
- Failure behavior defined

## Expected output
Prompt draft + eval samples.
