---
name: worker-queue-design
description: Designs BullMQ/Kafka/queue workers: retries, DLQ, concurrency, idempotency. Use for background jobs and event consumers.
---

# Worker Queue Design

## Instructions
1. Define job payload, ownership, and success criteria.
2. Set concurrency, rate limits, and timeout.
3. Retries with backoff; DLQ/poison handling.
4. Idempotent handlers; dedupe keys where needed.
5. Graceful shutdown (stop leasing, finish in-flight).

## Constraints
- At-least-once delivery assumed.

## Verification
- Duplicate and poison-message behavior defined
- Shutdown behavior defined

## Expected output
Queue topology → handler contract → ops settings.
