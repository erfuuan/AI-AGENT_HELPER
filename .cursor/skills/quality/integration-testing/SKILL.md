---
name: integration-testing
description: Designs integration tests with real DB/queue boundaries and minimal mocks. Use for API/db/worker integration coverage.
---

# Integration Testing

## Instructions
1. Identify the real boundary under test (DB, queue, HTTP).
2. Prefer testcontainers/Compose fixtures when available.
3. Mock only unstable external third parties.
4. Clean up data or use transactions/isolation.
5. Assert observable outcomes, not internals.

## Constraints
- Keep tests deterministic and bounded in time.

## Verification
- Setup/teardown safe
- Assertions match acceptance criteria

## Expected output
Test plan + example tests + how to run.
