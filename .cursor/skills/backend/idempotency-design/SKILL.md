---
name: idempotency-design
description: Designs idempotent APIs and workers for at-least-once delivery. Use for payments, webhooks, retries, or queue consumers.
---

# Idempotency Design

## Instructions
1. Define the idempotency key scope (client key, natural business key).
2. Persist outcome before external side effects when possible.
3. Make handlers safe under duplicate delivery.
4. Document replay behavior and TTL of keys.

## Constraints
- Assume at-least-once; do not claim exactly-once without a real mechanism.

## Verification
- Duplicate request/message produces one business effect
- Conflict behavior defined

## Expected output
Key strategy → storage → handler flow → failure cases.
