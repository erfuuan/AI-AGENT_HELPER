---
name: explain-code
description: Explains implementation and trade-offs in interview-friendly language. Use when the user asks to explain code or prepare to present a solution.
disable-model-invocation: true
---

# Explain Code

## Instructions
1. State what the code does in one sentence.
2. Walk through control/data flow at module → function level.
3. Highlight invariants, error handling, and concurrency assumptions.
4. Call out trade-offs and what you would change in production.
5. Anticipate follow-up questions (scaling, failures, security).

## Constraints
- Concise; no line-by-line noise unless asked.
- Prefer Persian only if the user requested it.

## Verification
- Explanation matches the actual code
- Trade-offs are concrete

## Expected output
Overview → walkthrough → trade-offs → likely follow-ups.
