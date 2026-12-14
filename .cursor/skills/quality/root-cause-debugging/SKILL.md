---
name: root-cause-debugging
description: Systematic debugging from reproduction to smallest fix. Use when investigating bugs or failing tests.
disable-model-invocation: true
---

# Root Cause Debugging

## Instructions
1. Reproduce (or state why not).
2. Gather logs/stack/failing test.
3. Form 1–2 hypotheses; test them.
4. Fix root cause; avoid shotgun changes.
5. Add regression coverage when practical; re-run checks.

## Constraints
- No speculative refactors while debugging.

## Verification
- Root cause stated
- Fix verified

## Expected output
Repro → cause → fix → verification.
