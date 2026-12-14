---
name: race-condition-analysis
description: Finds and fixes race conditions: lost updates, check-then-act, TOCTOU. Use when concurrency bugs or shared mutable state appear.
---

# Race Condition Analysis

## Instructions
1. Identify shared state and concurrent actors.
2. Classify: lost update, check-then-act, double-submit, cache stampede, etc.
3. Choose fix: atomic update, transaction + lock/version, idempotency key, queue serialization.
4. Add a concurrency test or reasoned interleaving proof.

## Constraints
- Prefer DB/queue primitives over ad-hoc in-memory locks for multi-instance apps.

## Verification
- Interleaving that used to fail now safe
- Lock ordering / deadlock risk considered

## Expected output
Failure interleaving → fix → test/reasoning.
