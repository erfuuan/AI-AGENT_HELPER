---
name: database-design
description: Designs relational/document schemas with constraints, indexes justification, and migration safety. Use for schema or data model work.
---

# Database Design

## Instructions
1. Capture entities, relationships, and invariants.
2. Encode invariants with constraints/uniques/FKs where possible.
3. Justify indexes from query patterns only.
4. Plan migrations (expand/contract for breaking changes).
5. Note concurrency hotspots (balances, counters, unique claims).

## Constraints
- No floating-point money.
- Destructive migrations need explicit approval.

## Verification
- Invariants enforced in DB
- Query paths identified

## Expected output
Schema + constraints + index rationale + migration notes.
