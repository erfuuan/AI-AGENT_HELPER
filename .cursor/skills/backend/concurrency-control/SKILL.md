---
name: concurrency-control
description: Applies optimistic/pessimistic locking, versioning, and atomic updates. Use for contested rows or inventory/balance updates.
---

# Concurrency Control

## Instructions
1. Measure contention and correctness requirements.
2. Choose optimistic versioning vs `SELECT FOR UPDATE` vs atomic SQL.
3. Define conflict responses to clients.
4. Consider fencing for distributed workers.

## Constraints
- Consistent lock order to avoid deadlocks.

## Verification
- Conflict path tested or reasoned
- No lost updates on the critical invariant

## Expected output
Strategy + SQL/ORM sketch + conflict UX.
