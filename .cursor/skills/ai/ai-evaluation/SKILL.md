---
name: ai-evaluation
description: Sets up AI evals: datasets, offline metrics, regression gates. Use when comparing models/prompts or claiming quality.
---

# AI Evaluation

## Instructions
1. Define task success criteria and failure modes.
2. Build a small golden set (even 20–50 cases helps in interviews).
3. Separate retrieval metrics from generation metrics for RAG.
4. Compare models/prompts with the same dataset.
5. Report confidence limits; do not overclaim.

## Constraints
- Never claim superiority without measurements.

## Verification
- Dataset + metrics named
- Results table (even if mock/fixture in interview)

## Expected output
Eval plan → metrics → result summary.
