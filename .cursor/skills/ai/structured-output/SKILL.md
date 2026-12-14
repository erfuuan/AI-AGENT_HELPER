---
name: structured-output
description: Produces and validates structured LLM outputs (JSON schema / Zod). Use when the model must return typed data.
---

# Structured Output

## Instructions
1. Define the schema (Zod/JSON Schema) as source of truth.
2. Prefer provider structured-output features when available.
3. Validate every response; separate structural vs business validation.
4. Define repair/retry policy with a hard limit.
5. Never trust free-text claims over validated fields.

## Constraints
- Fail closed on invalid output for critical paths.

## Verification
- Invalid payloads rejected
- Happy-path parses

## Expected output
Schema + parse/validate flow + retry policy.
