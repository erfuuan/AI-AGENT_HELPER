---
name: nestjs-module
description: Designs or implements NestJS modules with thin controllers, DI services, and DTO validation. Use when adding NestJS features or modules.
---

# NestJS Module

## Instructions
1. Inspect existing module patterns in the repo.
2. Define module boundary; wire providers/exports.
3. Keep controllers thin; put logic in services.
4. Add DTO validation; map domain errors to HTTP consistently.
5. Avoid circular imports; extract shared module only if needed.

## Constraints
- No generic base repositories without clear need.
- Match existing testing style.

## Verification
- Module compiles; DTOs validate; happy + validation failure paths covered.

## Expected output
Module/controller/service/DTO changes + how to test.
