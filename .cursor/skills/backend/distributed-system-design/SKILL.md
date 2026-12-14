---
name: distributed-system-design
description: Designs distributed flows: outbox, retries, sagas/orchestration, timeouts. Use for multi-service or async workflows.
---

# Distributed System Design

## Instructions
1. Draw the write path and failure points.
2. Choose sync vs async boundaries.
3. Apply outbox/inbox, idempotent consumers, timeouts, backoff.
4. Define observability (correlation ids, metrics).
5. State consistency model per read path.

## Constraints
- Prefer simple orchestration before distributed sagas.
- Interview depth unless asked for production runbooks.

## Verification
- Partial failure story is coherent
- Retry storm mitigations present

## Expected output
Flow diagram (textual OK) → patterns → trade-offs.
