---
name: rest-api-design
description: Designs REST APIs: resources, status codes, idempotency, pagination, errors. Use when defining or reviewing HTTP APIs.
---

# REST API Design

## Instructions
1. Identify resources and operations.
2. Choose methods/status codes deliberately (esp. 201/204/409/422).
3. Define error shape; document idempotency for writes.
4. Pagination/filtering/sorting conventions.
5. Authn/authz at the boundary.

## Constraints
- Prefer boring REST over custom RPC unless the codebase already does RPC.

## Verification
- Contract examples (request/response)
- Idempotency and auth called out

## Expected output
Endpoint table + error model + examples.
