---
name: context-engineering
description: Manages prompt/context budgets: packing, summarization, tool results, memory. Use when context overflows or quality drops.
---

# Context Engineering

## Instructions
1. Measure token budget and reserved output tokens.
2. Prioritize: system, instructions, retrieved evidence, tool results, history.
3. Truncate/summarize with explicit policies; keep citations.
4. Deduplicate noisy tool output.
5. Log what was included when debugging quality.

## Constraints
- Do not hide critical constraints in dropped context.

## Verification
- Budget never exceeded unexpectedly
- Critical instructions retained

## Expected output
Packing policy + examples of what drops first.
